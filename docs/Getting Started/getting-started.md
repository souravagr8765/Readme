---
title: Getting Started with Photo Uploader
excerpt: >-
  SQL-based photo upload workflow powered by Supabase, with hybrid
  deduplication, email alerts, and local backups.
hidden: false
---
Photo Uploader (v5) uploads photos to Google Photos while deduplicating files against a **Supabase (PostgreSQL)** database, sending **email alerts** when storage runs low, and maintaining **local SQLite backups** for disaster recovery.

<Cards>
  <Card title="Architecture" href="#system-architecture" icon="fa-duotone fa-database">Supabase as primary DB with a local SQLite cache</Card>

  <Card title="Workflow" href="#workflow-overview" icon="fa-duotone fa-arrows-spin">6-step upload pipeline from init to backup</Card>

  <Card title="Deduplication" href="#step-3-hybrid-deduplication" icon="fa-duotone fa-copy">Two-phase filename + SHA-256 content hash check</Card>
</Cards>

<br />

---

## System Architecture

Photo Uploader uses a two-tier database strategy:

- **Supabase (Cloud PostgreSQL)** — the primary source of truth. All upload metadata is committed here immediately after each successful upload.
- **Local SQLite Cache (`cache.db`)** — a temporary copy synced from Supabase at the start of every session. Deduplication queries run against this cache to avoid hitting the cloud API for every file.

### Database Schema

Run this SQL in your Supabase project to create the required table and index:

```sql title="Supabase Schema"
CREATE TABLE IF NOT EXISTS media_library (
    id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    file_hash VARCHAR(64) NOT NULL,          -- SHA-256 hash of file contents
    filename VARCHAR(255) NOT NULL,
    file_size_bytes BIGINT,
    upload_date TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    account_email VARCHAR(255),              -- Google account used for upload
    device_source VARCHAR(100),              -- Device that captured the photo
    CONSTRAINT unique_hash UNIQUE(file_hash)
);

-- Speeds up filename-based deduplication lookups
CREATE INDEX idx_filename ON media_library(filename);
```

| Column | Type | Purpose |
| --- | --- | --- |
| `id` | `UUID` | Auto-generated primary key |
| `file_hash` | `VARCHAR(64)` | SHA-256 hash used for content-level deduplication. Has a `UNIQUE` constraint to prevent duplicate entries. |
| `filename` | `VARCHAR(255)` | Original filename, indexed for fast Phase 1 lookups |
| `file_size_bytes` | `BIGINT` | File size in bytes |
| `upload_date` | `TIMESTAMPTZ` | Defaults to `NOW()` at insert time |
| `account_email` | `VARCHAR(255)` | Tracks which Google account received the upload |
| `device_source` | `VARCHAR(100)` | Identifies the source device (phone, camera, etc.) |

---

## Workflow Overview

Each session runs through six sequential steps. If any step fails, the session halts and logs the error.

<Cards>
  <Card kind="tile" title="1. Init & Local Sync" href="#step-1-initialization--local-sync" icon="fa-duotone fa-plug">Connect to Supabase and sync to local cache</Card>

  <Card kind="tile" title="2. Account Checks" href="#step-2-account-checks--switching" icon="fa-duotone fa-user-check">Monitor storage and switch accounts if needed</Card>

  <Card kind="tile" title="3. Deduplication" href="#step-3-hybrid-deduplication" icon="fa-duotone fa-filter">Two-phase filename + hash check against local DB</Card>

  <Card kind="tile" title="4. Upload & Commit" href="#step-4-upload--commit" icon="fa-duotone fa-cloud-arrow-up">Push files to Google Photos and commit metadata</Card>

  <Card kind="tile" title="5. Reporting" href="#step-5-enhanced-reporting" icon="fa-duotone fa-envelope">Save local logs and send email summary</Card>

  <Card kind="tile" title="6. Local Backup" href="#step-6-local-database-backup" icon="fa-duotone fa-shield-halved">Export Supabase data to local SQLite for DR</Card>
</Cards>

<br />

---

### Step 1: Initialization & Local Sync

1. **Record the session start time** for reporting and log correlation.
2. **Connect to Supabase** using your project URL and service key.
3. **Sync cloud data to local SQLite cache**:
   - Download the full `media_library` table from Supabase.
   - Populate `cache.db` (a local SQLite database) with the results.
   - This gives you the latest global state locally, so deduplication in Step 3 doesn't require network calls per file.
4. **Authenticate with Google** — run OAuth checks to confirm valid credentials for Google Photos uploads.

<Callout icon="💡" theme="info">
  The local sync in substep 3 is the key performance optimization. Without it, every deduplication check would require a round-trip to Supabase.
</Callout>

---

### Step 2: Account Checks & Switching

1. **Check current storage usage** via Rclone or the Google Photos API.
2. **If usage is at or above 90%**:
   1. Send an alert email notifying you that storage is nearly full.
   2. Switch to the next configured Google account.
   3. Restart the session with the new account credentials.

<Callout icon="⚠️" theme="warning">
  Configure at least two Google accounts. If storage hits 90% and no backup account is available, the session will fail.
</Callout>

---

### Step 3: Hybrid Deduplication

This is the core optimization — a two-phase check that runs entirely against the **local SQLite cache**, making it fast and offline-capable.

For each file in your configured `SOURCE_DIRECTORIES`:

**Phase 1 — Filename Check (fast)**
```sql
SELECT 1 FROM media_library WHERE filename = ?;
```
- If a matching filename exists → **SKIP** the file.
- If no match → proceed to Phase 2.

**Phase 2 — Content Hash Check (thorough)**
```sql
SELECT 1 FROM media_library WHERE file_hash = ?;
```
- Calculate the file's **SHA-256 hash**.
- Query the cache for that hash.
- If found → **SKIP** (the file was uploaded before under a different name).
- If not found → **QUEUE FOR UPLOAD**.

<Callout icon="💡" theme="info">
  Phase 1 catches exact reuploads instantly. Phase 2 catches renamed duplicates by comparing content. Together, they prevent wasted uploads without relying on network calls.
</Callout>

---

### Step 4: Upload & Commit

For each file in the upload queue:

1. **Upload the file** to Google Photos via the API.
2. **Commit metadata to Supabase** immediately after a successful upload — this inserts a row into `media_library` with the file's hash, filename, size, account, and device source.
3. **Update the local SQLite cache** with the same record. This prevents re-uploading the file if it appears again later in the same session.
4. **Track session statistics** — count of uploads, total bytes transferred, errors encountered.

<Callout icon="⚠️" theme="warning">
  Metadata is committed to Supabase **immediately** after each upload, not batched at the end. This ensures that if the session crashes mid-way, already-uploaded files won't be re-uploaded on the next run.
</Callout>

---

### Step 5: Enhanced Reporting

Reporting runs **only if uploads occurred** during the session.

1. **Save a local log file** to `UploadHistory/{DATE}_report.txt` containing:
   - Session start/end time
   - Number of files uploaded
   - Total bytes transferred
   - Errors or skipped files
2. **Send an email report** with the same summary.

---

### Step 6: Local Database Backup

This step **always runs** at the end of every session, regardless of whether uploads occurred.

1. **Fetch all records** from Supabase:
   ```sql
   SELECT * FROM media_library;
   ```
2. **Write to local SQLite backup** at `Data/Backups/backup_library.db`.

This backup serves as disaster recovery — if your Supabase instance becomes unavailable, you can restore the full media library index from this file.

---

## Key File Locations

| Path | Purpose |
| --- | --- |
| `cache.db` | Local SQLite cache synced from Supabase at session start |
| `Data/Backups/backup_library.db` | Full database backup for disaster recovery |
| `UploadHistory/{DATE}_report.txt` | Per-session upload report logs |