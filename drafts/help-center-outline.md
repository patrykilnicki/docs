# Dayneat help center — structure draft

Status: sidebar and first-pass pages created from Proposed sidebar. Hold pages are not in the nav.

Pages live next to `docs.json`. `drafts/` is listed in `.mintignore`, so this file does not publish.

## Assumptions

Correct these before any pages are created.

- Readers are people using Dayneat, not people building it. The admin console stays out.
- The help center is in Polish. The product UI is English and Polish.
- Pages describe what the app does today. Checkout for Starter, Pro, and Power is not in the product, so those plans are listed under "Hold" and are not written yet.
- The download and onboarding flows offer the Mac app (macOS 14 or later). Windows packaging exists in the repo and is not a user-facing download yet.
- One job per page. A page is a tutorial, a how-to, an explanation, or a reference. Mixed pages get split.

## What a reader can already do

Taken from the app navigation, English UI copy, and the recording-hours code.

| Area | What it is in the product |
| --- | --- |
| Today | Home. Greeting, upcoming meetings, today's tasks, and **Prepare for meeting**. |
| Library | Recordings, Calendar, People, Notes, Tasks. |
| Record | **Record now**, or pick a calendar event. Recording needs the Mac app. No bot joins the call. |
| During a recording | Floating bar in the Dayneat window. Overlay when the window is not active. Stop, resume, then **Generate summary**. |
| After a recording | Transcript with speakers, summary from a template, playback, suggested tasks. Status can be in progress, completed, or **Waiting to be processed**. |
| People | A person, their recordings, notes, tasks, custom fields, and a **Preparation** brief. |
| Calendar | Google or Outlook. Events sync both ways. Create a meeting, send an invite, add a Meet link. |
| Notes | A note linked to a person or a recording. |
| Tasks | List and board. Status, priority, due date. Suggestions from a transcript can be added or dismissed. |
| Templates | Built-in summary templates (General, Sales call, 1:1) and your own. Sections, writing style, preview on a past meeting, default template. Person fields live here too. |
| Settings | Profile, language, time zone, where audio is kept, automatic deletion, calendars, email when a summary is ready, meeting notifications. |
| Account menu | Hours balance on the Free plan (used, available, reset), **Upgrade**, **What's new**, **Suggest a change**, log out. |
| Sign-in | Email and password, or Google. The Mac app finishes sign-in in the browser. |

Recording hours, as implemented:

- The Free pool is 2 hours.
- Speech shorter than 2 minutes is not charged.
- Longer recordings are charged for the span from the first speech to the last, rounded up to the next minute, and capped at 2 hours.
- When the pool is empty, a new recording is saved and waits to be processed.
- The account menu shows used time, time left, and the reset.

## Industry pattern

Help centers that readers can predict use the same journey, then name the groups after the product. The four Diátaxis kinds (tutorial, how-to, reference, explanation) decide how a page is written. They are not the sidebar labels for an app like this. Meeting-notes products (Granola, Otter, Fathom) group by the job: set up, capture, review notes, account, fix a problem.

Standard order, adapted for Dayneat:

| Standard section | Dayneat group | Why it is here |
| --- | --- | --- |
| Overview | Get started → Welcome | Required first page. What Dayneat does and where to go next. |
| Get started | Get started → Set up Dayneat | Required. Account, calendar, Mac app, permissions, one recording. |
| Concepts | Get started → How a session is stored | One explanation page, before the task pages. |
| Features / how-to | Record, Recordings, Calendar, People, Notes and tasks, Templates | One task per page, in the order of the app. |
| Configuration | Account → Settings | Settings a person changes, not a dump of every control. |
| Reference | Account → Recording hours | Limits and rules, written to look up. |
| Platform | What's new | Changelog. Plans stay on hold until checkout exists. |
| Troubleshooting | Fix a problem | Last. Symptom in the title, numbered fixes. |
| FAQ | Folded into troubleshooting | A question that is really a task belongs in the how-to. |

Stripe's split (start here, guides, reference) is the same idea with fewer folders. Cloudflare's developer set (API, models, observability, examples) does not fit this product.

Writing rules taken from that pattern:

- The title is the task or the symptom: "Record a meeting", "No transcript".
- The first sentence answers the page.
- Link to the next task. Do not paste the hours rules into the recording tutorial.
- Screenshots follow the English UI labels (**Record now**, **Generate summary**, **Preparation**).

## Proposed sidebar

```
Get started
  Welcome
  Set up Dayneat
  How a session is stored

Record
  Record a meeting
  The recording bar
  Allow microphone and system audio
  Choose where audio is kept

Recordings
  Open a recording
  Edit the transcript
  Generate a summary
  Play the audio
  Link a recording to an event
  Delete a recording

Calendar
  Connect Google or Outlook
  See today
  Create a meeting
  Meeting notifications

People
  Add a person
  Import people from your calendar
  Preparation before a meeting
  Custom fields on a person

Notes and tasks
  Write a note
  Manage tasks
  Add tasks from a recording

Templates
  Choose a summary template
  Create a summary template

Account
  Profile, language, and time zone
  Recording hours
  What's new

Privacy
  What is saved from a meeting
  How long recordings are kept

Fix a problem
  Recording needs the Mac app
  No transcript
  Summary did not generate
  Calendar is not updating
  Sign-in does not open the app
```

## Page briefs

Type is the Diátaxis kind. "Now" means the behavior is in the app and the page can be written. "Hold" means the page waits for the feature.

### Get started

| Page | Type | Intent |
| --- | --- | --- |
| Welcome | Explanation | Dayneat records on your Mac, writes the transcript and summary, and keeps people, notes, and tasks together. Three cards: set up, record, open a recording. |
| Set up Dayneat | Tutorial | One path: create an account, add your name and role, connect Google or Outlook, import people, download Dayneat for Mac, allow microphone, system audio, and Accessibility, record one short meeting, open the summary. No branches. |
| How a session is stored | Explanation | A calendar event is the plan. A recording is what happened. A person is who was there. They can exist apart: a spontaneous call has no event, a cancelled event has no recording. |

### Record

| Page | Type | Intent |
| --- | --- | --- |
| Record a meeting | How-to | **Record now**, or **Choose event**. What you see when the call starts. Stop when you are done. |
| The recording bar | How-to | Large bar on that recording's page (time, stop, then resume and **Generate summary**). Small bar on other pages. Overlay when Dayneat is not the active window: drag it, click it to return. |
| Allow microphone and system audio | How-to | Microphone for your voice. System audio for everyone else. Accessibility so Dayneat can tell which meeting you are in. Where to turn each one on after a denial, then restart the app. |
| Choose where audio is kept | How-to | Only on this Mac, in the cloud, or not saved after transcription. The choice applies to new recordings. |

### Recordings

| Page | Type | Intent |
| --- | --- | --- |
| Open a recording | How-to | Library → **Recordings**. Status: in progress, completed, waiting to be processed. Summary, tasks, notes, transcript. |
| Edit the transcript | How-to | Read the transcript, set speakers, set the language, save. Emails and phone numbers in the transcript stay hidden. |
| Generate a summary | How-to | Pick a template, **Generate** or **Regenerate**. The summary can be edited. The AI mark means the text was created with AI. New generation does not replace tasks you already accepted. |
| Play the audio | How-to | Play, pause, seek, speed. What you see when audio is only on the Mac, was not saved, or was deleted. |
| Link a recording to an event | How-to | **Link event**, change it, or unlink it. Linking replaces recording participants with the event's guests. |
| Delete a recording | How-to | Delete the meeting record, the audio only, or the transcript only, and what each one keeps. Deleting the meeting removes the recording, transcript, and summary, including the Mac copy. The calendar event, notes, and tasks stay. |

### Calendar

| Page | Type | Intent |
| --- | --- | --- |
| Connect Google or Outlook | How-to | Connect, reconnect, choose which calendars show, disconnect. Events already in Dayneat stay after a disconnect. |
| See today | How-to | Upcoming meetings, **Prepare for meeting**, **Join meeting**, empty state when no calendar is connected. |
| Create a meeting | How-to | Title, time, person, invite, Meet link. **Keep in Dayneat only** when it should not go to the calendar. |
| Meeting notifications | How-to | Desktop notifications one minute before a scheduled meeting, and when a call is detected. |

### People

| Page | Type | Intent |
| --- | --- | --- |
| Add a person | How-to | Create a person, edit details, see their recordings, notes, and tasks. Delete unlinks them from meetings and keeps the meetings. |
| Import people from your calendar | How-to | Onboarding and later imports. People come from guests on meetings in the past year and the next year. Group addresses are skipped. |
| Preparation before a meeting | How-to | Open **Preparation** on the person. Generate or regenerate. Sections: current state, since last meeting, still open, recurring patterns, focus, questions to ask. A brief needs history with that person and an upcoming meeting. |
| Custom fields on a person | How-to | Templates → **Person fields**. Text, long text, number, date, list, yes/no. Deleting a field removes its values. |

### Notes and tasks

| Page | Type | Intent |
| --- | --- | --- |
| Write a note | How-to | Create a note, link a person or a recording, edit, delete. |
| Manage tasks | How-to | List and board. Status (Later, To do, In progress, Done, Canceled), priority, due date. Link a person or a recording. Today shows tasks that are due. |
| Add tasks from a recording | How-to | Suggested tasks on the recording. Add one, add all, or dismiss. You can add a task when the transcript has no next step. |

### Templates

| Page | Type | Intent |
| --- | --- | --- |
| Choose a summary template | How-to | Built-in General, Sales call, and 1:1. Set a default. A template describes the meeting and the sections the notes should have. |
| Create a summary template | How-to | Name, context, writing style, sections (paragraph, bullets, numbered list, outline). Preview against a past meeting. Delete keeps summaries already written. |

### Account

| Page | Type | Intent |
| --- | --- | --- |
| Profile, language, and time zone | How-to | Name, photo, email, English or Polish, time zone. |
| Recording hours | Reference | Free plan, 2 hour pool, what is charged, the 2 minute speech rule, the 2 hour cap, reset, and **Waiting to be processed**. **Upgrade** is visible. Do not describe paid plans until checkout exists. |
| What's new | Reference | Where release notes appear in the app, and how to send **Suggest a change**. |

### Privacy

| Page | Type | Intent |
| --- | --- | --- |
| What is saved from a meeting | Explanation | Your voice, other people's voices from the Mac, transcript, summary, tasks. Audio location follows the recording setting. No bot in the call. |
| How long recordings are kept | How-to | Automatic deletion from Off through 1 year. Shortening the period deletes older transcripts and their audio. Summaries and tasks stay. **Delete all audio stored online** keeps transcripts, summaries, and copies on the Mac. |

### Fix a problem

Each page: symptom, likely cause, numbered fix, link to the how-to that prevents it.

| Page | Intent |
| --- | --- |
| Recording needs the Mac app | The browser shows **Dayneat app required**. Download for Apple Silicon or Intel. |
| No transcript | Permissions, silent system audio, transcription failed, transcript deleted. |
| Summary did not generate | Transcript not ready, generation failed, retry from the recording or the bar. |
| Calendar is not updating | Reconnect, import still running, calendar hidden. |
| Sign-in does not open the app | Finish Google or email in the browser, **Open Dayneat**, install the app if the prompt never appears. |

## Hold until the feature ships

Outlined so the sidebar has a place for them. Do not write these as if they work.

| Page | Waiting on |
| --- | --- |
| Compare plans | Checkout. Planned names: Free, Starter, Pro, Power. Prices and hour pools are in the product plan, not in the app. |
| Start the trial | 30 days of Pro, 10 hours, no card. Not implemented. |
| Change plan, card, or invoices | Subscription management. Not implemented. |
| Payment failed | Seven-day grace, then Free. Not implemented. |
| Windows app | A user download. Packaging exists for development. |

## Write these first

Eight pages cover the path from a new account to a summary, plus the two questions support will get immediately.

1. Welcome
2. Set up Dayneat
3. Record a meeting
4. Allow microphone and system audio
5. Generate a summary
6. Connect Google or Outlook
7. Preparation before a meeting
8. Recording hours

Troubleshooting pages come in the second pass, using the same titles, once the first eight are reviewed.

## Words to keep

Use the Polish UI label from `messages/pl.json`. The product shows these words when the language is Polish.

| Say | For |
| --- | --- |
| Nagranie | The captured session. The nav label is **Nagrania**. |
| Spotkanie | The calendar event, and the page you open for one recording. |
| Przygotowanie | The brief on a person. |
| Szablon podsumowania | How a transcript becomes notes. |
| Pola osób | Custom fields on every person. |
| Czeka na przetworzenie | A recording saved after the hours pool is empty. |
| Dziś | The home screen. |
| Ustawienia | Settings. |

## Before publishing

The starter Mintlify links (support email, dashboard button, footer, anchors) are removed. Add the Dayneat support address and app URL in `docs.json` when those destinations are set. `/quickstart` redirects to `/pierwsze-kroki/skonfiguruj`.

## Sources

Industry structure:

- [Diátaxis](https://diataxis.fr/start-here/) — tutorial, how-to, reference, explanation.
- [Mintlify content types](https://www.mintlify.com/docs/guides/content-types) — one type per page, and how to tell them apart.
- [Cloudflare information architecture](https://developers.cloudflare.com/style-guide/documentation-content-strategy/information-architecture/) — Overview and Get started are required. Core sections stay in a fixed order.
- [Longbridge information architecture](https://open.longbridge.com/docs/style-guide/information-architecture) — sidebar follows overview, get started, concepts, how-to, reference, troubleshooting.
- [PostHog docs categories](https://posthog.com/handbook/wizard-and-docs/writing-product-docs) — overview, get started, then lookup pages for pricing and troubleshooting.
- [GitBook documentation structure](https://gitbook.com/docs/guides/docs-best-practices/documentation-structure-tips) — quickstart, tutorials, how-tos, reference, changelog, help center.
- [Otter Help Center](https://help.otter.ai/hc/en-us) — getting started, using the product, meeting settings, account and billing.
- [Granola setup guide](https://docs.granola.ai/help-center/getting-started/setting-up-granola-for-the-first-time) and the [Granola docs index](https://docs.granola.ai/llms.txt) — install, calendar, audio permissions, notes, templates, briefs, billing, transcription troubleshooting.
- [Docsio, user documentation examples](https://docsio.co/blog/user-documentation-examples) — getting started, feature guides, FAQ, reference, changelog, policy pages. Stripe's three buckets: getting started, guides, reference.

Product facts: Dayneat app routes, `messages/en.json`, `lib/recording-hours/speech.ts` (2 minute gate, minute rounding, 2 hour cap), `lib/recording-hours/period.ts` (2 hour Free pool), and the current product plan in `context/foundation/prd.md` for the held billing pages.
