
## Overview & Legal Scope
Under **UK GDPR (Article 15 – Right of Access)**, individuals have the right to request confirmation of whether we process their Personally Identifiable Information (PII) and to receive a copy of that data.

* **Applies to individuals only:** A "data subject" under GDPR is a natural person (individual user or course contact), not a company, commercial partner, corporation, or charity.
* **Statutory deadline:** We must respond to a valid SAR within **one calendar month** of receipt (unless a lawful extension applies under UK GDPR).
* **Third-party & system data:** When compiling a response, do **not** include personal data belonging to other individuals or sensitive internal credentials/security tokens.
* **Further guidance:** Refer to official UK guidance via the https://www.gov.uk/data-protection.

---

## Prerequisites
Before executing this procedure, ensure you have:
1. Confirmation from a CYF administrator that the request is legitimate and identity verification has been handled.
2. Access to the relevant environment(s) (typically **Production (`prod`)**, or **Staging (`staging`) / Development (`dev`)** if specifically requested/applicable) with `psql` and hosting/log/email access.
3. A secure workspace/channel agreed with the CYF admin for transferring the compiled data (avoid sending raw PII over unsecured chat or leaving unencrypted dumps on shared machines).

---

## Step 1: Locate PII in Databases

1. Connect to the target PostgreSQL database with command history disabled (`-n`):
   ```bash
   psql -n "$DATABASE_URL"

```
2. Load the requester's email into a shell variable on the host/CLI where needed so it is not left in plain text in command history:
 ```bash   
   read -r EMAIL
   ```
3. Query structured records for the individual across relevant tables (such as USERS and COURSES contact fields—excluding raw authentication/login secrets):
```sql
SELECT id, email, organisation_id, is_active, last_login_at
FROM users
WHERE LOWER(email) = LOWER('target@example.com');

SELECT id, contact_name, contact_email
FROM courses
WHERE LOWER(contact_email) = LOWER('target@example.com');
```
4. Search free-text / related fields: Check any relevant text fields or notes (using ILIKE) for the individual's email address and full name so nothing is missed outside exact email columns.

## Step 2: Check Logs & Emails 

1. Application / container logs: If log data is in scope for the request, access the hosting environment (Coolify/SSH) and search using $EMAIL with -F:

```bash
  grep -rniF "$EMAIL" /var/log/
 ```
For container logs:

 ```bash
   docker logs <container_name> 2>&1 | grep -iF "$EMAIL"
```
Clear the variable when finished:

```bash
   unset EMAIL
```
2. Emails / support correspondence: Check relevant CYF email/inbox/ticketing records held for the request for any correspondence involving the individual, ensuring other people's personal data is excluded or redacted.

## Step 3: Present & Hand Over the Data
1. Format/presentation: Compile the found PII into a clear, readable, structured summary (for example, a clean JSON or Markdown/table report grouped by source—such as Account Profile, Course Contact Records, and Supporting Correspondence/Logs) along with plain-English context on what the data is and why we hold it.
2. Sanitise before sharing: Double-check that no other users' PII, internal system secrets, or sensitive tokens are included.
3. Handover & tracking: Deliver the compiled package to the authorised CYF administrator via an approved secure method so they can respond to the requester within the one-month deadline. Record the request reference, dates, scope checked, and completion status in the tracking log without exposing unnecessary PII in open tickets.
