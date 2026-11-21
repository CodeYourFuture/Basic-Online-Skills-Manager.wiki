## Overview & Legal Scope
Under **UK GDPR (Article 15 – Right of Access)**, individuals have the right to request confirmation of whether we process their Personally Identifiable Information (PII) and to receive a copy of that data, alongside mandatory transparency information about how we use it.

* **Applies to individuals only:** A "data subject" under GDPR is a natural person (individual user or course contact), not a company, commercial partner, corporation, or charity.
* **Statutory deadline:** We must respond to a valid SAR within **one calendar month** of receipt (unless a lawful extension applies under UK GDPR).
* **Third-party & system data:** When compiling a response, do **not** include personal data belonging to other individuals or internal security credentials (such as `token_hash` values or session secrets).
* **Further guidance:** Refer to official UK guidance from the [ICO Guide to Subject Access](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/subject-access-requests/a-guide-to-subject-access/) and [GOV.UK Data Protection](https://www.gov.uk/data-protection).

---

## Prerequisites
Before executing this procedure, ensure you have:
1. Confirmation from a CYF administrator that the request is legitimate and identity verification has been handled.
2. Access to **Production (`prod`)** with `psql` and hosting/log/email access. *(Development and staging environments do not hold real user PII under our data policy.)*
3. A secure workspace/channel agreed with the CYF admin for compiling and transferring the data (never send raw PII over unsecured chat or leave unencrypted exports on shared machines).

---

## Step 1: Locate PII in the Production Database

1. Load the requester's email (and full name, only if provided) into temporary shell variables on your host/CLI so they are not saved in plain text in shell history, then connect to Production PostgreSQL with `psql` history disabled (`-n`):


```bash
read -r EMAIL
# Only run the next line if the requester's full name is known (do NOT press Enter with an empty value):
read -r FULL_NAME
psql -n "$DATABASE_URL" -v email="$EMAIL" -v full_name="$FULL_NAME"
```
2. Query structured user, authentication, activity, and course records inside psql:
```sql
-- Account profile 
SELECT u.id, u.email, o.organisation_name, u.is_active, u.created_at, u.last_login_at
FROM users u
LEFT JOIN organisations o ON u.organisation_id = o.id
WHERE LOWER(u.email) = LOWER(:'email');

-- Login history (excluding raw token_hash)
SELECT lt.id, lt.created_at, lt.expires_at, lt.used_at
FROM login_tokens lt
JOIN users u ON lt.user_id = u.id
WHERE LOWER(u.email) = LOWER(:'email')
ORDER BY lt.created_at DESC;

-- Actions performed by the user (audit log)
SELECT al.id, al.action, al.entity_type, al.entity_id, al.created_at
FROM audit_log al
JOIN users u ON al.user_id = u.id
WHERE LOWER(u.email) = LOWER(:'email')
ORDER BY al.created_at DESC;

-- Actions performed on the user's account 
SELECT al.id, al.action, al.entity_type, al.entity_id, al.created_at
FROM audit_log al
JOIN users u ON al.entity_id = u.id
WHERE LOWER(u.email) = LOWER(:'email')
  AND al.entity_type = 'user'
ORDER BY al.created_at DESC;

-- Course contact records
SELECT id, course_name, city, status, contact_name, contact_email, created_at
FROM courses
WHERE LOWER(contact_email) = LOWER(:'email');
```

3. Search free-text columns in courses: Check contact_name, client_group_description, expenses_notes, note, venue_address, tech_level, goal, and lunch_arrangement using $EMAIL. Skip the second query completely if FULL_NAME was not provided (an empty string '' would match '%%' across all rows):

```sql
-- Search by email address across all free-text course fields
SELECT id, course_name, venue_address, contact_name, client_group_description,
       tech_level, goal, lunch_arrangement, expenses_notes, note
FROM courses
WHERE venue_address ILIKE '%' || :'email' || '%'
   OR contact_name ILIKE '%' || :'email' || '%'
   OR client_group_description ILIKE '%' || :'email' || '%'
   OR tech_level ILIKE '%' || :'email' || '%'
   OR goal ILIKE '%' || :'email' || '%'
   OR lunch_arrangement ILIKE '%' || :'email' || '%'
   OR expenses_notes ILIKE '%' || :'email' || '%'
   OR note ILIKE '%' || :'email' || '%';

-- Search by full name across all free-text course fields (SKIP this query if FULL_NAME is empty)
SELECT id, course_name, venue_address, contact_name, client_group_description,
       tech_level, goal, lunch_arrangement, expenses_notes, note
FROM courses
WHERE TRIM(:'full_name') <> ''
  AND (
       venue_address ILIKE '%' || :'full_name' || '%'
    OR contact_name ILIKE '%' || :'full_name' || '%'
    OR client_group_description ILIKE '%' || :'full_name' || '%'
    OR tech_level ILIKE '%' || :'full_name' || '%'
    OR goal ILIKE '%' || :'full_name' || '%'
    OR lunch_arrangement ILIKE '%' || :'full_name' || '%'
    OR expenses_notes ILIKE '%' || :'full_name' || '%'
    OR note ILIKE '%' || :'full_name' || '%'
  );
```
4. Exit psql (\q) once all queries have been exported/recorded, keeping $EMAIL and $FULL_NAME set in your shell for Step 2.

---

## Step 2: Check Logs & Emails 

1. Application / container logs (standard check): Because the application logs email addresses, always search the hosting environment (Coolify/SSH) using $EMAIL with -F:

```bash
grep -rniF "$EMAIL" /var/log/
```
For container logs:

```bash
docker logs <container_name> 2>&1 | grep -iF "$EMAIL"
```
Clear the variable when finished:

```bash
unset EMAIL FULL_NAME
```
2. Emails / support correspondence: Check relevant CYF email/inbox/ticketing records held for the request for any correspondence involving the individual, ensuring other people's personal data is excluded or redacted.

---

## Step 3: Present & Hand Over the Data
1. Format & mandatory GDPR disclosures:

Compile the found PII into a clear, readable report—leading with a Markdown table or PDF (or JSON if specifically requested)—grouped by source (Account Profile including Organisation Name, Login History, Activity History, Account Lifecycle Events, Course Contact Records, and Logs/Correspondence).

Include our Privacy Notice alongside the export so the response satisfies Article 15 transparency requirements: why we hold their data, who we share it with, how long we retain it, their UK GDPR rights, and how to lodge a complaint with the ICO.

2. If no data is found: If zero records or log/email matches are found, still provide a formal confirmation to the CYF admin so they can inform the requester that we do not hold personal data about them (alongside our Privacy Notice and ICO complaint details).

3. Sanitise before sharing: Double-check that no other individuals' PII (including staff user_ids on account audit entries), token_hash values, or internal system secrets are included.

4. Handover, cleanup & tracking:
Deliver the compiled package to the authorised CYF administrator via an approved secure method so they can respond within the one-month deadline.
Delete working copies: Once the CYF admin confirms receipt, permanently delete any temporary export files from your local machine and secure workspace.
Record the request reference, dates, scope checked, and completion status in the tracking log without exposing unnecessary PII in open tickets.