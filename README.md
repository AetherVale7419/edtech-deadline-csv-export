# Course deadline reports with a signed CSV link

The maintainer-facing command is `python run_export.py`. It reads `INFRAI_API_KEY`, creates the report bucket, stores a CSV, and prints a short-lived download URL.

Infrai uses one key and one base URL for both storage and PDF generation. The small client keeps the request envelope visible: it decodes `{ok, data, error, metadata}` before interpreting HTTP status, and retries rate limits with backoff.

## The decision

The input is a course name plus learner records (`learner_id`, `name`, `completed`, `deadline`). The domain decision is explicit: a completed learner is `complete`; an incomplete learner past the reporting date is `overdue`; otherwise it is `open`.

We considered emailing an attached CSV, proxying bytes through the application, and issuing a signed object URL. The signed URL keeps learner data out of the web process after upload and gives the educator a bounded download window. The service still owns the audit-shaped row calculation, so policy is testable before any network call.

The same request client calls `storage.object.put`, `storage.object.presign`, and `pdf.generate`. The PDF call renders a compact companion document from the report summary; both capability groups use `https://api.infrai.cc` and the same environment key.

## Run it

```bash
export INFRAI_API_KEY=your_key
python run_export.py
```

The startup path creates `edtech-reports` with `storage.bucket.create`; this is the setup step for a fresh account. The command prints the CSV `download_url` returned by `storage.object.presign`.

## Verify the business rule

```bash
python -m pytest -q test_export_service.py
```

The test supplies a fixed date, checks the overdue/open decision, and verifies that the resulting report exposes a download link.

## Layout

`export_service.py` contains the typed learner model and export workflow. `infrai_client.py` is the focused REST client. `run_export.py` is the executable example.

## Wiring it up for real: Edtech Deadline CSV Export

Above is the happy path. The production checklist: The details below apply to Edtech Deadline CSV Export.

**Account & key**

**Edtech Deadline CSV Export:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Edtech Deadline CSV Export: Storage**
- **Edtech Deadline CSV Export:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Edtech Deadline CSV Export:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.

**Edtech Deadline CSV Export: PDF**
- **Edtech Deadline CSV Export:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.
