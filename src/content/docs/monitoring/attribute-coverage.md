---
title: Attribute coverage
description: See which directory attributes your live signatures use, which mailboxes are missing them, and how well filled in the rest are.
sidebar:
  order: 2
---

Attribute coverage audits your directory against your live signatures. For each
attribute a signature uses, it shows which mailboxes have no value for it. It
also shows how well filled in the attributes you don't use yet are, so you can
check one before you design around it.

A signature built around `department` looks fine in preview and falls apart in
production if a third of the directory has none.

## What counts as a gap

A gap is an attribute that a mailbox's own signature uses and that is empty for
that mailbox. An empty fax number is not a gap for somebody whose signature
never prints one.

Sigil works out which signatures each mailbox gets from your live
[assignment rules](/targeting/assignment-rules/), the same way it does when
somebody writes a message. It then collects the attributes used by:

- the mailbox's new-message template and its reply template
- the [compliance footer](/targeting/footers/), where the mailbox gets one
- the [satisfaction survey](/monitoring/satisfaction-surveys/) question, where
  the survey is shown

Attributes used in the link of a [QR code](/signatures/designer/) count, and so
does an attribute named only in a condition that shows or hides a section.

Some details affect the figures:

- Only live templates count. Drafts and scheduled versions do not.
- Each mailbox is checked at its primary address. An alias can get a different
  signature, and the page does not cover that.
- The [sender fields](/signatures/placeholders/#sender) count against people
  only. On a shared mailbox they are filled in from whoever pressed Send, so the
  shared mailbox's own empty attribute is not a gap.

## What it covers

Every attribute that maps to a [placeholder](/signatures/placeholders/): the
identity fields, the phone numbers, job title and department, company name,
employee ID and employee type, the address components, the manager fields, and
all fifteen extension attributes.

Three kinds of placeholder are left out, because none has a populated or missing
state in the directory to score. The derived helpers `anyPhone`, `anyAddress`,
`hasPhoto`, `onBehalfOf`, `isGroup` and `notGroup` are computed rather than
stored. `contactCardUrl` is
[supplied by Sigil](/signatures/contact-card/) rather than read from the
directory. And [profile fields](/admin/profile-fields/), the
`{{custom.…}}` placeholders your colleagues fill in themselves, were never in
Entra at all. Auditing any of them would report a permanent gap in something that
was never this mailbox's attribute to hold.

How many people have filled in each profile field is reported on the Profile
fields page instead, where the number means what it says.

The manager fields cover all four placeholders, not just the manager's name. A
manager's job title, email address and phone number are each scored separately,
so a template that prints a manager's contact details can be checked properly
before it is published.

Manager details are a navigation property in Microsoft Graph rather than a plain
attribute, so the audit asks for them explicitly. That makes it slower on a large
directory than the seat count or the adoption report, neither of which reads
manager at all.

The extension attributes are the ones most worth checking. They have no enforced
meaning, so whether they are populated at all is entirely up to how your
organisation uses them.

## How to use it

Three situations call for it.

Before designing a template, to find out which attributes you can rely on. Look
under Not used by any signature for the ones you haven't used yet.

Before writing an [assignment rule](/targeting/assignment-rules/) that matches on
an attribute, because a rule matching on `officeLocation` only reaches the people
who have one.

When a signature is missing a field for some people, to find out who else has the
same gap.

### Running the audit

The audit walks every mailbox in the directory, so it runs when you ask rather
than when the page opens. You need the Admin, Editor, Viewer or Compliance
role, a custom role given Monitoring, or a partner role inside a managed client.

1. Open Attribute coverage in the portal sidebar, under Directory.
2. Choose Run audit. The button reads Running while the directory is walked.
3. Choose which mailboxes to look at: People, Shared and unlicensed, or All. The
   page opens on People, or on All if there are no people to show. The choice
   changes the figures and both tabs.

People are enabled accounts with a licence, the same test
[billing](/admin/billing/) uses for a seat. Every other account is under Shared
and unlicensed.

A message confirms how many mailboxes were audited and, where any were left out,
how many external accounts were excluded. The line under the page title shows how
many mailboxes were checked, how many are excluded in Cost management, and when
the audit ran.

The result stays in that browser tab while you use other pages in the portal.
Reloading the page clears it.

### Reading the figures

| Figure | What it means |
| --- | --- |
| Used attributes with gaps | How many of the attributes your signatures use are empty for at least one mailbox |
| Mailboxes with gaps | How many mailboxes are missing at least one attribute their own signature uses |
| Biggest gap | The used attribute missing for the most mailboxes |

### Finding who is missing an attribute

1. Run the audit and stay on the By attribute tab.
2. Look under Used in your signatures. The biggest gaps come first. Each row
   shows the share filled in, the count behind it, the number missing, and the
   templates, footers or survey that use the attribute. The count is out of the
   mailboxes whose signature uses that attribute, not the whole directory.
3. Select a row marked missing to list the mailboxes with no value.
4. To take the list away, choose Export (CSV). The file holds the mailboxes for
   the filter you chose and is named after the attribute, such as
   missing-department.csv.

Use Search attributes to find one by its name in Sigil or by its attribute name,
such as `officeLocation`.

### Checking an attribute you don't use yet

1. On the By attribute tab, open Not used by any signature at the bottom of the
   list.
2. Find the attribute. They are grouped as they are in the template editor.

These rows count every mailbox in the filter. A gap here does not affect
anyone's signature today.

### Finding what one mailbox is missing

1. Run the audit and choose the By mailbox tab.
2. Enter part of the address in Search mailboxes, or read down the list. The
   mailboxes with the most gaps come first.
3. Read the labels beside the address. Each is an attribute that mailbox's own
   signature uses and that is empty.

A mailbox with no gaps is not listed. If you can't find somebody, check that the
filter matches their mailbox type.

### If Sigil can't read a group

An assignment rule can match on an Entra group. If Sigil can't read one of those
groups during the audit, it can't tell which signature each mailbox gets. The
page then shows a warning and counts every mailbox against every attribute your
signatures use, so the gaps can look bigger than they are. Run the audit again
later. If the warning stays, check the groups named in your
[assignment rules](/targeting/assignment-rules/).

## What to do about a gap

Two options, and they are not exclusive.

Populate the directory. This is the better fix where the data should exist
anyway. It improves the address book at the same time, and it is often less work
than it looks, since much of it is bulk-editable.

Design around it. Wrap the affected part of the template in a
[conditional section](/signatures/placeholders/#conditional-sections) so it
disappears cleanly for people without the value, rather than leaving a stray
separator or an empty label.

The derived helpers `anyPhone` and `anyAddress` are built for this. Attaching a
whole contact row to `{{#anyPhone}}` lets the entire row disappear rather than
each field inside it.

## Extension attributes and on-premises sync

Extension attributes are writable for cloud-only users but read-only for users
synced from on-premises Active Directory. If your users are synced, populating
them means changing AD and letting the change flow through, rather than editing
in Entra.

## Who is counted

Every account in your directory, shared and resource mailboxes included. The
audit does not check for a mailbox or a licence, so an unlicensed account or a
disabled leaver still in the directory is counted too.

Two groups are left out.

Accounts invited in from outside. They have no mailbox here, never compose
through the add-in, and their attributes are set by their own organisation, so
counting them would inflate every missing figure on the report. That covers
guests and B2B invitees who were later converted to member accounts, because how
an account was created is what Sigil tests rather than what type it is now.

Mailboxes you have [excluded from Sigil](/admin/cost-management/). They will
never be sent a signature, so an empty job title on a warehouse account is not a
data quality problem to fix. Counting them would make the coverage score worse
the more diligently you used cost management. In inclusion mode the same rule
works the other way round: only the mailboxes on your list are counted, and
everyone else is left out.

Both are left out deliberately. The line under the page title gives the number
excluded in Cost management, and the message shown when an audit finishes gives
the number of external accounts. If the number of mailboxes looks lower than you
expected, check those two figures first.

## Why the count differs from your seat count

Attribute coverage counts shared mailboxes, because a shared mailbox still needs
a signature.

[Billing](/admin/billing/) does not, because shared and resource mailboxes are
unlicensed and therefore free.

The two numbers answer different questions and are expected to differ.

## Having the gaps come to you

The [health digest](/monitoring/health-digest/) reports gaps by email, but it
counts them differently. It checks only the attributes your default new-message
and reply templates use, counts them across all your mailboxes, and mentions an
attribute only when it is missing on at least 10% of them. It also currently
reports the manager fields as missing for everybody. The figures on this page
are the right ones for those.

This page follows your assignment rules, so its figures can differ from the
digest's. Use the digest as the prompt and this page to find out who is affected.

## Who can run it

Admins, Editors, Viewers and the Compliance role, which all hold monitoring, and
any custom role given it. Partner Owner, Admin and Technician staff can run it
inside a managed client. The Marketing and Billing roles do not reach it. See
[users and roles](/admin/users-and-roles/).
