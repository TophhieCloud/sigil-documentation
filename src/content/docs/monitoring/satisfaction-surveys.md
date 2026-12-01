---
title: Satisfaction surveys
description: Put a one-click rating strip under chosen signatures, and see how each person is rated on the Feedback page.
sidebar:
  order: 3.6
---

Customer satisfaction surveys is an add-on that puts a short rating strip under
a signature: a question such as "How did I do?", a row of faces or stars, and a
label at each end. A recipient picks one, confirms it, and the rating is
recorded against the mailbox that sent the message. You read the results on the
Feedback page, per person and per template.

It suits signatures where the person matters more than the campaign: a service
desk, an account manager, a sales team. The strip is off on every signature
until you turn it on, so buying the add-on changes nothing your recipients see
until you choose where it goes.

## Getting the add-on

The add-on is priced per organisation per month, not per mailbox. The Billing
view shows the current price on the Add-ons card. See
[add-ons](/admin/billing/#add-ons) for how add-ons are billed.

### Trying it free for 7 days

A direct customer can try it for 7 days before paying. The trial needs no card,
nothing is charged for it, and each organisation gets one trial of the add-on.
Partner-managed clients and a partner's own organisation can't start a trial.

You need the Admin or Billing role.

1. Open Billing in the portal sidebar.
2. On the Your subscription tab, find Customer satisfaction surveys on the
   Add-ons card.
3. Choose Try free for 7 days.
4. Choose Start free trial in the confirmation.

A message confirms the trial and names the day it ends. While it runs, the card
shows a Free trial badge with two buttons: Keep it, which names the monthly
price, and End trial.

Your billing contacts get an email two days before the trial ends, and another
when it has ended. When the trial ends, the strip comes off your signatures on
the next render. Your survey settings and any ratings already recorded are kept,
so buying it later carries on where the trial stopped. If you choose Keep it
during the trial, billing starts that day rather than when the trial would have
ended.

### Buying it

You need the Admin or Billing role, and your
[billing details](/admin/billing-profile/) must be complete.

1. Open Billing in the portal sidebar.
2. On the Your subscription tab, find Customer satisfaction surveys on the
   Add-ons card.
3. Choose the Add button, which names the monthly price.

A "Customer satisfaction surveys added." message confirms it and the card shows
an Included badge. There is no confirmation step when adding; the charge is
prorated for the part of the month you use.

If a partner manages your organisation, you can't add it yourself. Ask your
provider, who enables it from their Clients view. See
[enabling an add-on for a client](/partners/clients/#enabling-an-add-on-for-a-client).

### Removing it

1. Open Billing in the portal sidebar.
2. On the Add-ons card, under Customer satisfaction surveys, choose Remove
   add-on.
3. Choose Remove in the confirmation.

The strip comes off your signatures on the next render. Your settings, template
switches and survey rules are kept, and ratings already recorded stay readable
on the Feedback page until they expire. Links in mail you have already sent stop
recording ratings and open a page saying the link isn't available.

## Choosing your survey settings

The settings decide what the strip asks and how it looks. They apply to every
signature that carries it. You need the Admin role, or a role with the settings
capability. You can save them before you hold the add-on, and they apply once
you add it.

1. Open Feedback, under Monitoring in the portal sidebar.
2. Choose Survey settings.
3. Change the fields you want, then choose Save settings.

| Setting | What it does | Default |
| --- | --- | --- |
| Question | Shown above the strip. Placeholders work, so "How did {{firstName}} do?" names the sender. Up to 200 characters | How did I do? |
| Scale | Five faces, Five stars or Three faces. Links already sent keep the scale they showed | Five faces |
| Low end label, High end label | The words under each end of the strip. Up to 200 characters each | Not great, Great |
| Faces | Text symbols, which need no images, or Small pictures hosted by Sigil. Pictures look the same in every mail client, but a client that blocks remote images shows blanks until the recipient allows them | Text symbols |
| Low rating alert | The score at or below which an alert is sent: 1, 2 or below, 3 or below, or 4 or below, out of 5 | 2 or below |
| Send low rating alerts to | One address for alerts. It must be your own address or a mailbox in your organisation's directory. Leave it empty for no alerts | Empty |
| Thank-you line | Shown to the recipient after they send a rating. Up to 200 characters | Thanks, that helps us improve. |
| Offer a comment box after the rating | Lets the recipient add a comment of up to 1,000 characters. A comment is kept exactly as written | Off |

A "Survey settings saved." message confirms the change. New messages pick it up
from then on.

On the page the recipient sees after clicking, a question that contains a
placeholder is shown as "How did we do?", because that page doesn't know who
sent the message.

## Putting the strip on a signature

Two things decide whether someone's signature carries the strip: the template's
own switch, and any survey rules you add on top.

### Turning it on for a template

The switch is off on every template to begin with. You need the Admin or Editor
role.

1. Open Templates in the portal sidebar.
2. Open the menu on the template's row.
3. Choose Turn the satisfaction survey on.

A Survey chip appears on the row. Choose Turn the satisfaction survey off from
the same menu to take it away. If your organisation doesn't hold the add-on
yet, the switch is saved and the strip appears once you add it. Duplicating a
template copies the switch.

### Where it sits in the signature

By default the strip goes after the signature and any
[banner](/targeting/banners/), and above the
[compliance footer](/targeting/footers/), which always comes last.

To put it somewhere else in a designer template, drag the Rating strip block
from the Blocks rail to where you want it. The block only places the strip: it
doesn't turn it on. On a signature where the strip isn't showing, the block
leaves nothing behind. See [the designer](/signatures/designer/).

### Survey rules

Survey rules let you show or hide the strip for groups of people, whichever
template they are served. They are on the Rules page, on a Survey rules tab that
appears once your organisation holds the add-on. You need the Admin role, or a
role with the rules capability.

1. Open Rules in the portal sidebar.
2. Choose the Survey rules tab.
3. Add a rule, give it a name, and choose what it matches on: a directory
   attribute such as Department or Office, or membership of an Entra group.
   Nested groups count.
4. Enter the matching values, separated by commas. Any one of them matching is
   enough.
5. Under When it matches, choose Show the survey or Hide the survey.
6. Save the rule. Drag rules by their handle to change the order.

Rules are checked top to bottom and the first match wins. Anyone no rule
matches gets what their template's switch says. Changes are saved as you make
them and reach users within ten minutes. You can have up to 100 survey rules,
and Test a user on the Rules page shows the survey decision for one mailbox.

The person being rated can't turn their own strip off. Which signatures carry
it is your organisation's decision.

A rating is recorded against the person's primary mailbox address, even when
they send from an alias.

### In previews and test emails

The strip shows in previews and [test emails](/admin/test-email/), but its
links open a page that says it's a preview. Nothing is recorded.

## What the recipient sees

Clicking a face or star opens a short page. It shows the question and the scale
with the chosen point already selected, and the recipient can change it before
sending. If comments are on, there is a box for one. Nothing is saved until the
recipient chooses Send rating. Then a thank-you page shows your thank-you line,
and refreshing it doesn't rate twice.

The page tells the recipient that their rating is recorded against the person
who emailed them, and isn't linked to them, their email address or the message.
It carries no script, and no logo or organisation name.

A few things keep the figures honest:

- A click on its own never counts. Mail security scanners follow links, so only
  a sent rating is recorded.
- Ratings that look automated are stored but left out of every figure and every
  alert. The Feedback chart says how many were filtered out.
- A rating page left open for over half an hour may need sending again. The
  recipient's choice and comment are kept when it asks.
- Very fast repeat ratings from the same strip are dropped, though the
  recipient still sees the thank-you page.

The links don't expire by date. They stop recording if your organisation no
longer holds the add-on or its subscription stops, and then open a page saying
the link isn't available and nothing was recorded. If your organisation has a
[branded link domain](/monitoring/branded-link-domain/), the strip's links use
it.

## The Feedback page

Feedback is under Monitoring in the portal sidebar. Anyone with the analytics
capability can open it, which includes the Admin, Marketing and Viewer roles.

The page shows ratings for 7 days, 30 days, 90 days or 12 months, and can be
narrowed to one template. It has:

- **Tiles** for responses, the average score out of 5, the share rated 4 or 5,
  and responses per 1,000 signatures applied.
- **Responses over time**, a daily chart.
- **By person**, with each mailbox's responses, average, share rated 4 or 5 and
  a 30-day sparkline. Choose a row to open that person's own page, which has a
  link you can share.
- **How ratings split** across the five points.
- **By template**.
- **Comments**, newest first, 20 at a time. Choose Show older comments for more.

Every scale is shown out of 5, so a three-face rating counts as 1, 3 or 5.

If your organisation doesn't hold the add-on, a banner says so and the page
shows any ratings still kept.

### Exporting ratings

Choose Export CSV to download the responses in the window and template you are
viewing. Each row has the time, mailbox, template, scale, score, the score out
of 5, whether it looked automated, and the comment. The export is recorded in
your [change log](/monitoring/change-log/).

## Alerts and the digest

If you set an alert address, it gets an email whenever a rating comes in at or
below your low rating alert line. The email names the mailbox, the score and any
comment, and links to the last 7 days on the Feedback page. Ratings that look
automated never send one.

While you hold the add-on, the [health digest](/monitoring/health-digest/) has a
Feedback section: how many ratings arrived since the last digest, their average
and the share rated 4 or 5.

## What each person sees about themselves

Anyone in your organisation can see their own ratings on their profile page in
the portal at `/me`. A "What recipients said" card shows the last 30 days: how
many ratings, the average, the share rated 4 or 5, and up to 50 comments. It
says nothing about who rated. It appears while your organisation holds the
add-on.

## What is kept, and for how long

Each rating records the mailbox rated, the score and scale, the template, the
time, and a device class, browser family and referring host name. A comment is
kept if comments are on. No IP address, full user agent or referring URL is
stored, and the strip's link is the same in every message that mailbox sends, so
a rating can't be tied to a recipient or a message.

Individual ratings and comments are kept for 13 months. After that only daily
totals per mailbox remain, and those are kept while your organisation uses
Sigil. See [data and privacy](/security/data-and-privacy/).

A person's ratings are included when you answer a
[privacy request](/admin/privacy-requests/) for them, and erasing the person
deletes their ratings and comments.

## Change log entries

Survey changes appear in your [change log](/monitoring/change-log/): changing
survey settings, turning a template's survey on or off, changing survey rules,
and the add-on being bought, removed, trialled, enabled or disabled by your
partner, or ending when the subscription stops.

## For partners

Partners enable the add-on for a client from the client's row on the Clients
view, and it is billed on the partner invoice. See
[enabling an add-on for a client](/partners/clients/#enabling-an-add-on-for-a-client)
and [add-ons on a client](/partners/billing/#add-ons-on-a-client).
