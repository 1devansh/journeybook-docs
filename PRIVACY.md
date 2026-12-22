# Journeybook privacy policy

Last updated 22 December 2026

Journeybook is an Atlassian Forge app for Jira. It lets a company confirm a former employee's resume lines and issue a signed record of that confirmation. This policy explains what the app stores, where, and who can see it.

## Who is responsible for the data

The company that installs Journeybook on its Atlassian site decides how the app is used and is responsible for the data it holds. The developer of Journeybook (contact below) builds the app but has **no access** to any site's data: the app runs entirely on Atlassian's Forge platform and stores everything in that site's Forge app storage.

## What Journeybook stores

- **Requests** from people who used the public request page, or that HR created: name, the email address they used at the company, role, start and end month, optional manager name, and up to six resume lines.
- **Workflow data:** the Jira work item for the request, the Atlassian account the request was linked to, its status history, and the confirmer's answers.
- **Evidence used inside the company:** keys, titles, links, dates and statuses of the person's Jira work items, Confluence pages and pull requests on that site, and one-sentence AI explanations. This is shown only to people working on the request in Jira and never leaves the site.
- **Signed records:** the person's name, role, dates, each resume line with "Confirmed" or "Can't confirm", the confirmer's name, title and relationship, the signing date, the site address and the employer name chosen in settings. A revocation date is stored if a record is revoked.
- **Technical data:** app settings, the site's signing keys (the private key is held in Forge secret storage) and timestamps used to rate-limit the public request page. No IP addresses are stored.

## What is public

A signed record is visible to anyone who has its link, together with the site's public key and a status link for the person who made the request. Record pages show only the signed-record fields listed above. They never show work item keys, titles, page names, code, AI explanations, email addresses or account IDs. Pages are marked so search engines do not index them.

## AI processing

To suggest which evidence relates to each resume line, Journeybook sends the resume lines and short evidence titles to Atlassian's Forge LLM service (Claude Haiku). This processing happens within Atlassian's platform. The AI output only describes connections; it never rates or scores anyone, and a person always makes the decision.

## What Journeybook does not do

- It does not send data to any server outside Atlassian. Its only outbound request is the verifier page fetching a Journeybook record link from Journeybook's own Atlassian-hosted address.
- It does not send email, use cookies, track visitors or run analytics.
- It does not sell or share data, and the developer does not receive it.
- App logs record errors and status codes only, never request contents.

## Retention and deletion

Data stays in the site's Forge storage until the company removes it. Signed records are kept so their links keep working, unless revoked or deleted. Demo data can be removed from the app's admin page. When the app is uninstalled, Atlassian handles the app's stored data under its Forge data-retention rules.

## Your rights

If you made a request or appear in a record, contact the company that issued it: it controls the data and can correct, revoke or delete it. You can also reach the developer through [GitHub Issues](https://github.com/1devansh/journeybook-docs/issues). They can help you reach the right company but cannot see or change any site's data.

## Changes

Changes to this policy will be published on this page with a new date.

## Contact

[GitHub Issues](https://github.com/1devansh/journeybook-docs/issues)
