# GDPR Manual User Data Deletion Runbook ("Right to be Forgotten")

## Overview & Legal Scope
Under **UK GDPR (Article 17 – Right to Erasure)**, individuals have the right to request the removal of their Personally Identifiable Information (PII) from our systems.

* **Applies to individuals only:** This right applies strictly to natural persons (individual users or course contacts), not companies, commercial partners, or charities.
* **Legitimate retention (Audit Trail):** Under UK GDPR Article 17(3), we have a legitimate operational and compliance requirement to retain non-identifiable system audit logs. Where a user has historical entries in `audit_log`, their personal identifiers (email address) are permanently anonymised rather than breaking relational integrity.
* **Rolling backups & restores:** Existing encrypted backups do **not** require surgical modification, as older snapshots are automatically overwritten under our rolling backup retention policy. **However, if a database is ever restored from a backup, this deletion runbook must be re-run for any prior erasure requests** to ensure previously deleted PII is not reintroduced.

---

## Prerequisites
Before executing this procedure, ensure you have:
1. Verified the deletion request is legitimate and approved by a CYF administrator.
2. Direct database (`psql`) and hosting/container access to **all three environments**:
   * **Production (`prod`)**
   * **Staging (`staging`)**
   * **Development (`dev`)**

---

## Step 1: Purge & Anonymise User PII Across All Databases (`prod`, `staging`, `dev`)

Repeat the following database procedure for **each environment** (`prod`, `staging`, and `dev`):

1. Connect to the target PostgreSQL database via your hosting dashboard or CLI:
   ```bash
   psql "$DATABASE_URL"
   ```
2. Replace `'target@example.com'` with the individual's exact email address in the atomic transaction below and execute it:

```sql
BEGIN;

DO $$ 
DECLARE
    target_email TEXT := 'target@example.com';
BEGIN
    -- Redact PII if the individual was listed as a contact on any courses
    UPDATE courses
    SET
      contact_name = 'Redacted',
      contact_email = NULL
    WHERE LOWER(contact_email) = LOWER(target_email);

    -- Delete all magic-link login tokens associated with the user
    DELETE FROM login_tokens
    WHERE user_id IN (
      SELECT id FROM users WHERE LOWER(email) = LOWER(target_email)
    );

    -- Permanently delete the user row if they have NO audit_log history
    DELETE FROM users
    WHERE LOWER(email) = LOWER(target_email)
      AND id NOT IN (SELECT DISTINCT user_id FROM audit_log);

    -- Anonymise the user row if they DO have audit_log history
    UPDATE users
    SET
      email = 'deleted-' || id || '@redacted.local',
      organisation_id = NULL,
      is_active = FALSE,
      last_login_at = NULL
    WHERE LOWER(email) = LOWER(target_email);

EXCEPTION WHEN OTHERS THEN
    -- Re-raising to automatically aborts the outer BEGIN transaction
    RAISE NOTICE 'Error encountered during GDPR deletion: %', SQLERRM;
    RAISE;
END $$;

COMMIT;
```

3. **Verify zero remaining PII** in the database by running:
   ```sql
   SELECT id, email FROM users WHERE LOWER(email) = LOWER('target@example.com');
   SELECT id, contact_name, contact_email FROM courses WHERE LOWER(contact_email) = LOWER('target@example.com');
   ```
   Both queries must return `0 rows`.

4. **Manually check free-text fields:** Automated queries only target structured email columns. Search free-text fields across relevant tables (e.g., course descriptions, notes) using `ILIKE` for both the individual's **email address** and **full name**, and manually redact any occurrences found.

---

## Step 2: Scrub PII from Application & Hosting Logs

Ensure no references to the individual's email address remain in active application or container logs across `prod`, `staging`, and `dev`

1. Access the hosting environment (e.g., via Coolify dashboard or SSH into the host server)
2. Search persistent application log files for the user's email address:
   ```bash
   grep -rni "target@example.com" /var/log/
   ```
   If any file logs contain the email address, redact those lines or rotate/truncate the stale log files.
3. For ephemeral Docker/Coolify container stdout/stderr logs:
   * Inspect recent container logs to confirm no email PII is exposed:
     ```bash
     docker logs <container_name> 2>&1 | grep -i "target@example.com"
     ```
* If matches appear in active container logs, trigger a **full redeploy** of the application in Coolify (rather than a simple container restart) so the container log stream is properly cleared.

> **Known Limitation (Transient Execution Logs):** While this process scrubs application and container logs, executing manual `psql` commands or encountering database query errors can leave transient PII traces in PostgreSQL error logs or operator shell history. We accept this minor residual risk until application logging is fully refactored to use `user_id` only (tracked in #189).

---

## Step 3: Confirmation & Record Keeping
1. Confirm all three environments (`prod`, `staging`, `dev`) and their logs have been verified clean.
2. Notify the CYF administrative contact that the erasure request is complete so they can formally respond to the individual within the statutory 1-month UK GDPR window (do **not** record the deleted user's email in the confirmation ticket).