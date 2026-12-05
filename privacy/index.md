---
layout: page
title: Privacy notice
permalink: /privacy/
---
{% raw %}
# Lodestar Data Services - Privacy Notice

Effective date: 5 December 2026

This notice explains what information the provider of Lodestar Data Services receives, why, and what
your rights are. It covers the Lodestar Data Services and Lodestar Privacy Snowflake Native Apps ("the
apps"), their Snowflake Marketplace listings, support by e-mail, and this website
(www.lodestardataservices.com).

**Who we are.** Lodestar Data Services ("we", "us") is a business name registered in Ireland (Companies
Registration Office, business name number 798862) by Mark Rodgers, who provides the apps and is the controller
of the personal data this notice describes. Address: 58 Sion Hill Park, Drumcondra, Dublin 9, D09 WE88,
Ireland. Contact: support@lodestardataservices.com.

## 1. Your data stays in your Snowflake account

Lodestar is a Snowflake Native App: it is installed and runs inside your own Snowflake account. What you
keep in it - code sets, codes, descriptions and attributes, mappings, hierarchies, your managed tables,
change requests, reasons and ticket references, comments, the audit trail, pasted rows and uploaded
files, and the names of the users who make changes - is stored and processed in your account. We have
no access to it. Snowflake processes it under your agreement with Snowflake.

If you turn on AI mapping suggestions, or use the app's Cortex Agent or MCP server, your codes,
descriptions and questions are processed by Snowflake Cortex within Snowflake under your agreement with
Snowflake. We receive none of it: the app does not request traces or agent telemetry.

If you turn on email notifications, the app keeps the Snowflake user names and verified email addresses of
the people who open its Steward and Admin consoles, in your account, and asks Snowflake to send them the
notification emails; Snowflake's own email service delivers them under your agreement with Snowflake.
Turning notifications off deletes the addresses. We receive none of them.

If an Admin schedules column checks, the app reads the chosen columns of your tables on a schedule, in your
account, and keeps each result there. Their emails, which can list values from those columns, go only to
the people above, through Snowflake. The app's logs say only how many checks ran, failed or found new
problems - never the values, tables or people involved.

**Lodestar Privacy** also runs only inside your account. To carry out an erasure request it keeps the
identifiers your officers enter for the person concerned (for example an email address or customer
number) in your account while the request is open, and deletes them when it closes; afterwards it keeps
only salted hashes of them, so that legal holds and repeat requests can still be matched. It reads the
tables you register to count and erase that person's rows, and keeps the evidence (case references, dates,
table names, row counts, query ids and the names of the users involved) in your account. Its emails, sent
by Snowflake as above, name case references and statuses, never the person. We receive none of this: you
are the controller of the personal data in your requests and tables, and we do not process it on your
behalf.

## 2. What we receive

**Error and warning logs (required while the app is installed).** Snowflake's event sharing sends the
app's error and warning log messages to our Snowflake account, so we can find and fix faults. Snowflake
adds to each event your organisation name, account name, account locator, Snowflake region, and the
app and listing version. The messages themselves carry only fixed text we wrote, counts, the app's own
random ids, the name of the app procedure, the type of an error and Snowflake's numeric error code (for
example "submit_changes failed: ProgrammingError 002003 (02000)"). They never carry an error's text -
Snowflake's error messages can quote a value - nor your codes, row keys, values, tables, columns, case
references, comments, email addresses or the names of your users. When the number of editors goes over
your plan, a warning gives the number of editors (never their names). This applies from Lodestar Data
Services 1.2.0 and Lodestar Privacy 1.1.0; earlier versions could include the value that was refused or
Snowflake's error message.

Lodestar Privacy shares its error and warning logs in the same way, with the same limits: they never
contain the identifiers of the people in requests or holds, values from your tables, table or column
names, case references, email addresses or your users' names, and its tests check that an error's text
reaches no log.

**Usage logs (optional, off unless you turn them on).** If you enable the optional usage-log sharing for
an app, we also receive, per procedure call, the time taken and the number of SQL statements; for Lodestar
Data Services, per review, the number of changes approved, rejected, failed and skipped; for Lodestar
Privacy, per run, the number of requests, tables and rows erased, failed and held.

**Marketplace information.** When you view, request, try or buy the listing, Snowflake makes information
available to us as the listing provider, such as your organisation, account and region, the name,
e-mail address and company of a person who requests access, and, for paid plans, your plan and its
billing and payment status. Snowflake handles payment; we never receive card or bank details.

**Support.** If you e-mail us, we receive what you send: your name, e-mail address and the content of
your message.

**This website.** It is hosted on GitHub Pages. We do not use cookies or analytics on it; GitHub
processes visitors' information under the GitHub Privacy Statement.

We do not receive anything else from your account, we do not sell information, and we do not use it
for advertising.

## 3. Why we use it (legal bases)

- To find, diagnose and fix faults, keep the app secure and improve it - our legitimate interest in
  operating a reliable product (error and warning logs, optional usage logs).
- To provide the trial or plan you chose, handle access requests and bill through Snowflake - to
  perform our contract with you, and our legitimate interest in running the listing (Marketplace
  information).
- To answer your questions - our legitimate interest in supporting customers, or to perform our
  contract with you (support e-mails).
- To meet legal obligations such as keeping accounting records.

## 4. Who we share it with

Only with the service providers we need to run the product - Snowflake (which delivers the events and
hosts our account), GitHub (this website) and our domain and e-mail providers - and where the law
requires it. We do not otherwise disclose it.

## 5. Where it is processed

Our Snowflake account is in Microsoft Azure West Europe (the Netherlands). Error and warning logs from
installs in other regions are routed there by Snowflake, so events from outside the European Economic
Area are transferred into it. Our other service providers may process information outside the EEA under
safeguards such as the European Commission's standard contractual clauses.

## 6. How long we keep it

- Error, warning and usage logs: 12 months, then deleted by a daily clean-up job.
- Marketplace information: for as long as you have the listing, and afterwards as needed for billing
  records and legal obligations.
- Support e-mails: for as long as needed to resolve your request and reasonably afterwards for
  follow-up, unless the law requires longer.

## 7. Your choices and rights

- Optional usage-log sharing can be turned off at any time in your account (the app's event sharing
  settings). Error and warning logs are shared for as long as the app is installed; uninstalling the app
  stops all sharing.
- Under the GDPR you can ask us for access to, correction or deletion of personal data we hold about
  you, ask us to restrict or stop using it, object to our use based on legitimate interests, and ask for
  a copy in a portable form. E-mail support@lodestardataservices.com; we reply within one month.
- You can complain to the Irish Data Protection Commission (www.dataprotection.ie) or the data protection
  authority where you live or work.

## 8. Changes

We will update this notice when what we receive or how we use it changes, and change the effective date
above. Material changes are also noted in the app's release notes.

{% endraw %}
