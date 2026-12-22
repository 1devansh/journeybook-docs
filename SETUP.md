# Journeybook: setup and testing guide

Journeybook lets a former employer confirm specific resume lines, using evidence from its own Jira and Confluence. The evidence stays inside the company. Only the signed confirmation leaves.

- **Install link:** [Install Journeybook on Jira](https://developer.atlassian.com/console/install/0d0916a3-2f84-4d69-b414-62421431869d?signature=AYABeAPb1JnL2%2FpRjrZulB9cFtcAAAADAAdhd3Mta21zAEthcm46YXdzOmttczp1cy13ZXN0LTI6NzA5NTg3ODM1MjQzOmtleS83MDVlZDY3MC1mNTdjLTQxYjUtOWY5Yi1lM2YyZGNjMTQ2ZTcAuAECAQB4CxqLTo9l4lqXuFjNim1xJM%2Bp%2F3TVP9xHS2BrU5DRRucBbQzG9DF%2F3Ya3AX7mdMYLAQAAAH4wfAYJKoZIhvcNAQcGoG8wbQIBADBoBgkqhkiG9w0BBwEwHgYJYIZIAWUDBAEuMBEEDNidTCPqmDly%2FKf8QQIBEIA7A8HYzGWNo91AIL%2B6yNKQDmEn39e%2FM2L0OBOLfvjBq3eAK0RErNtusGMy%2BtkGfcOEavQ8yK2M8zw%2BU%2FcAB2F3cy1rbXMAS2Fybjphd3M6a21zOmV1LXdlc3QtMTo3MDk1ODc4MzUyNDM6a2V5LzQ2MzBjZTZiLTAwYzMtNGRlMi04NzdiLTYyN2UyMDYwZTVjYwC4AQICAHi9bVMAkme4qVQX1fQHo6ePw3H40A7cGfz7yrmSfBWMXgGHaswS6aFuT9yX9AL%2BbFxjAAAAfjB8BgkqhkiG9w0BBwagbzBtAgEAMGgGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQMJAJ%2FBH9UhwCGPf6bAgEQgDue9VNCLKZz0pMVSaGyMy4LCyejgbcY8tufPNSrm%2B0lAN6yIYImWrKMLePvJ60g1ykAiuywHwoFx4ZYFgAHYXdzLWttcwBLYXJuOmF3czprbXM6dXMtZWFzdC0xOjcwOTU4NzgzNTI0MzprZXkvNmMxMjBiYTAtNGNkNS00OTg1LWI4MmUtNDBhMDQ5NTJjYzU3ALgBAgIAeDYASx0XCjkny4iLV6vz%2BKtEGSGT6kdt0QRpkn6D%2FlVEAaCjmsJo3lc7rjMQXiwwTL4AAAB%2BMHwGCSqGSIb3DQEHBqBvMG0CAQAwaAYJKoZIhvcNAQcBMB4GCWCGSAFlAwQBLjARBAyN5vgskpvQtGs8SrQCARCAO6GtNKRUo5MMuNGcSc720pbh0%2Bj1ANeb7w2e8XOIZ74vzscOI%2BXH%2F2xwYtCqblvLPmbCp96Mw9vc8E8UAgAAAAAMAAAQAAAAAAAAAAAAAAAAAPEsMmktk3hYQSu6gqzfNsL%2F%2F%2F%2F%2FAAAAAQAAAAAAAAAAAAAAAQAAADIsHuNeY09ADnEbQlP2Ua3LXQaMAk5bpm7i01koXka7KCr8YJ5e8L92S%2FEDHdaMaJ1j6%2Fl46NE477MKI%2FTEZoDZUYI%3D&product=jira)
- **App ID:** `0d0916a3-2f84-4d69-b414-62421431869d`
- **Track:** Apps for Business Teams (HR). **Bonus:** Teamwork Graph.

Journeybook helps companies check past jobs. It doesn't replace background-check firms. It never rates, scores or ranks a person: each line is either **Confirmed** or **Can't confirm**.

## 5-minute walkthrough

You need Jira admin rights on the site (judges' demo sites have them).

### 1. Settings (30 s)
1. Go to **Jira settings → Apps → Journeybook** (under "Apps" in the left menu).
2. On **Settings**, enter a **Requests project key**: any project where you can create work items. Enter an employer name if you like, then **Save**.
3. Under **Public request page** is the link a company would share with people who have left. Keep it for step 5.

### 2. Load demo (30 s)
1. Open the **Demo data** tab. In **Project for the demo work items**, enter a project key. The same project as above is fine.
2. Click **Load demo**. It creates:
   - 15 work items labelled `journeybook-demo` and assigned to you;
   - one request, also labelled `journeybook-demo`, in the requests project.

   The request is for a fictional candidate, **Alex Rivera**, with 4 resume lines. It's linked to *your* account, because the demo work items are assigned to you. That way the evidence search finds them.

   If **Load demo** reports an error, the project probably needs extra required fields. Pick a simple software or business project.

### 3. Confirm (2 min)
1. Open the request work item. The success message names it, for example `HR-101`.
2. Open the **Journeybook** panel. If it isn't showing, click the **Journeybook** button under the summary. On software projects, use the apps icon next to the summary instead. The first load can take about 10 seconds while the app starts.
3. Click **Find evidence**. In 10–20 seconds the panel shows matching evidence under each resume line, without a reload:
   - Teamwork Graph and JQL search this site;
   - the Forge LLM explains in one sentence how each item relates to the line.
4. The fourth line, **"Led the Kubernetes migration"**, has no evidence. Mark it **Can't confirm**. Mark the other three **Confirmed**.
5. Enter your title, choose your relationship, and click **Sign**.

### 4. Open the record as the new employer (1 min)
1. The panel now shows the record link, and a comment with it was added to the work item. Open it in a **private window**, where you aren't signed in to anything.
2. The certificate shows:
   - the person, role and dates, and each line marked Confirmed or Can't confirm;
   - who confirmed it and when, and "Issued from" your site's URL;
   - **Signature valid**.
3. The page has no issue keys, titles or AI reasons. The **Signed JSON** link at the bottom shows exactly what was signed.

### 5. Verifier and request page (1 min)
1. In Jira, open **Apps → Check a Journeybook record**. Paste the record link and click **Check**. Journeybook fetches the signed record and public key from the issuing site and checks the Ed25519 signature itself.
2. Optional: on the request work item, click **Revoke**, then **Click again to revoke**. The record page and the verifier now show **Revoked on \<date\>**.
3. Optional, two companies: install Journeybook on a second site and paste the same link into that site's verifier. It's checked against the issuing site's key, so it's valid there too.
4. Optional: open the public request page link from step 1 in a private window and submit a request. A new work item appears in the requests project. The page gives you a status link that updates when the request is signed.

### Clean up
**Demo data → Remove demo data** deletes every work item labelled `journeybook-demo` and the demo request, including its record.

## Teamwork Graph and the fallback
- Evidence search runs **Teamwork Graph first**. It queries the person's work items, Confluence pages and pull requests with `atlassianUserWorkItems`, `atlassianUserContent` and `atlassianUserPullRequests`.
- Teamwork Graph only answers as a signed-in user, so the panel runs that query as the confirmer.
- A background job (Forge async events) then runs a **JQL fallback**, `assignee WAS <person> OR reporter = <person>`, as the app. It merges the two result lists and runs the AI matching.
- If the org admin hasn't enabled Teamwork Graph for the app, its scopes return empty results. JQL still finds the Jira evidence, so the demo works either way. The panel tags each run with the sources it used: **Teamwork Graph**, **JQL**.
- **If you see only the JQL tag:** in our testing, one fresh install showed only **JQL** right after **Load demo**, while another site showed **Teamwork Graph** too. Teamwork Graph may take a few minutes to pick up work items that were just created. Wait a few minutes and click **Re-run evidence**, and check that Teamwork Graph access is allowed for the app in your org admin settings.
- The **Settings** tab has switches to turn Teamwork Graph and AI matching off. With AI off, or if the Forge LLM hits its rate limit, lines are matched by keywords and tagged "Found by keywords".

## Trust model in short
- **Keys:** on first signing, the app creates an Ed25519 key pair. The private key stays in Forge secret storage.
- **Sealing:** a record is sealed with canonical JSON and an Ed25519 signature, and stored write-once. Only a separate, dated revoke flag can change its status.
- **Only the assignee can sign.** The confirmer's name comes from Jira, not from a text field.
- **Issuing site:** the "Issued from" URL comes from the site itself (Jira `serverInfo`), so nobody can type it in.
- **The link is the anchor:** record links live on Journeybook's own web trigger host (`<app id>.hello.atlassian-dev.net`). The verifier only accepts links on that host.
- **Public pages:**
  - server-rendered HTML with every value escaped;
  - no scripts and a strict CSP, `noindex`;
  - a rate limit on requests;
  - 128-bit random IDs for records and status links.
