# Spec: the Accountable MVP

This spec turns `docs/intent.md` into requirements and a design. The stack is in `docs/TECH_STACK.md`, and the look comes from the brand skill.

## Requirements

### Platform

- **R1.** Accountable runs locally with one documented command, `npm run dev`, on Mac, Linux and Windows, and needs no internet connection once installed.
- **R2.** Every change is saved to a local SQLite database. It is still there after a browser refresh and after a restart.
- **R3.** `npm run seed` resets the database to the sample data, with no extra confirmation.
- **R4.** A new database is filled with the sample data on first start.
- **R5.** `npm test` runs all unit and end-to-end tests, uses its own database, and fails if any test fails.
- **R6.** The MVP is light mode only, for laptop and desktop screens. No sign-in, no dark mode, no phone layout.

### Records

- **R7.** Organization: name, website, industry, notes.
- **R8.** Contact: name, email, phone, job title, organization, status (lead, qualified or customer). Leads are contacts with the lead status.
- **R9.** Deal: name, organization, optional main contact, stage (New, Qualified, Proposal, Negotiation, Won, Lost), value in US dollars, probability of close, close date, and a lost reason for Lost deals.
- **R10.** The main contact of a deal must belong to the deal's organization.
- **R11.** Activity: type (note, call, email), the contact or deal it relates to, description, date, and optionally a follow-up date and a done flag.
- **R12.** Each stage has a usual probability: New 10%, Qualified 25%, Proposal 50%, Negotiation 75%, Won 100%, Lost 0%. A deal takes its new stage's probability when it moves. A probability set by hand stays until the stage changes.

### Tables and records

- **R13.** Organizations, Contacts and Deals each have a table with a search box, sortable column headings, an add button, and edit and delete on each row.
- **R14.** The Contacts table can be filtered by status.
- **R15.** Opening an organization shows its contacts and deals. Opening a contact shows their organization, their deals and a timeline. Opening a deal shows its details and a timeline.
- **R16.** A deal still open after its expected close date stands out in the Deals table and on its pipeline card.
- **R17.** Deleting always asks first and shows the counts of linked records affected:
  - Organization: also deletes its contacts, deals and all their activities.
  - Contact: deletes the contact's activities. Deals with this main contact stay, with no main contact.
  - Deal: deletes its activities.
  - Activity: deletes only that activity.

### Activities and timelines

- **R18.** From any contact or deal, a user can log an activity with an optional follow-up date, and can edit and delete it.
- **R19.** Timelines show newest first.
- **R20.** A stage change adds an automatic entry such as "Moved from Proposal to Negotiation" to the deal's timeline and to the dashboard's recent activity.
- **R21.** A follow-up shows on the dashboard as upcoming or overdue until it is marked done.

### Closing and reopening

- **R22.** Moving a deal to Won or Lost sets its close date to today. The date stays editable.
- **R23.** Moving a deal to Lost requires a reason: price, competitor, no budget, no response or other. The reason shows on the deal and in its timeline entry.
- **R24.** A closed deal can be moved back to an open stage. Its close date becomes an expected date again, and the lost reason is cleared.

### Pipeline

- **R25.** The board has one column per stage, with deals as cards.
- **R26.** Dragging a card to another column changes its stage and probability. Dragging within a column changes its place. A card can be dropped anywhere in a column, and stays there after a refresh.
- **R27.** A new deal can be added from a column, starting at that stage.
- **R28.** The board and each column show total value and expected revenue (value times probability) of open deals. They change as soon as a card moves.
- **R29.** Dragging to Lost opens the lost reason prompt. Cancelling puts the card back.

### Dashboard

- **R30.** The dashboard is the landing page.
- **R31.** It shows deals won and revenue won per month for the last 12 months, a fixed window ending with the current month.
- **R32.** It shows the open pipeline value and its expected revenue.
- **R33.** It shows a sales funnel of how much value reaches each stage.
- **R34.** It shows recent activity and upcoming or overdue follow-ups.
- **R35.** It has at least a line chart, a bar chart and a pipeline visual.
- **R36.** Its figures match the data and update after a deal is won or a follow-up is added.

### Quality

- **R37.** Every screen follows the brand, and looks sharp, modern and professional.
- **R38.** Money is always shown with its currency.
- **R39.** Sample data covers every screen: organizations in several industries, contacts at every status, deals at every stage (won and lost over the past 12 months, some due in the months ahead, a few late), and activities with follow-ups due soon and overdue.
- **R40.** The app is checked end to end in a real browser, every section and action, with no browser console errors.
- **R41.** Priority: polish and feel first, but the rules above are not optional.
- **R42.** Not in the MVP: sign-in or several users, dark mode, phone layout, AI features, integrations, other currencies, extra reports, tags or custom fields, editable stages, import or export.

## Design

### Architecture

```
Browser (React + Vite)  --JSON over HTTP-->  FastAPI  -->  SQLAlchemy Core  -->  SQLite file
```

- `frontend/`: React, TypeScript, Vite. It calls the API under `/api`. Vite proxies `/api` to the backend in development.
- `backend/`: FastAPI, with `pyproject.toml` and `uv.lock` at the repo root. Routers per record type, one module for database tables, one for seeding, one for stage and timeline rules.
- `e2e/`: Playwright Test against the installed Chrome. It starts the app on its own ports with a separate database file.
- Root `package.json` scripts: `dev`, `test`, `seed`.

Business rules (probability on stage change, close dates, lost reason, timeline entries, cascades, same-organization check) live in the backend, so the UI cannot skip them. The frontend repeats the checks only to give early feedback.

### Libraries

| Need | Library |
| --- | --- |
| Routing | React Router |
| Server data and cache | TanStack Query |
| Tables (search, sort) | TanStack Table |
| Drag and drop | dnd-kit |
| Charts | Recharts |
| Forms and validation | React Hook Form with Zod |
| Icons | Lucide |
| Fonts | Instrument Sans, Instrument Serif, JetBrains Mono, bundled with the app so it works offline |

### Data model

| Table | Columns |
| --- | --- |
| `organizations` | id, name, website, industry, notes, created_at |
| `contacts` | id, organization_id, name, email, phone, job_title, status, created_at |
| `deals` | id, organization_id, main_contact_id (nullable), name, stage, value_cents, probability, close_date, lost_reason (nullable), position, created_at |
| `activities` | id, type, contact_id (nullable), deal_id (nullable), description, occurred_at, follow_up_date (nullable), done, system (true for stage changes), created_at |

- Money is stored as whole dollars in an integer column and formatted in the UI as `US$48,000`.
- An activity belongs to a contact, a deal, or both. At least one is required.
- `position` orders cards within a stage, stored as a float so a drop between two cards needs one update. The backend renumbers a column when gaps get too small.
- Stage change entries are activities with `system = true`. Users cannot edit them, and they are deleted with their deal.
- Deletes are done in the backend in one transaction, following R17.

### API

All paths are under `/api`. Lists return plain arrays. The sample data is small enough to load whole, so tables search, sort and filter in the browser.

| Method and path | Purpose |
| --- | --- |
| `GET/POST /organizations`, `GET/PATCH/DELETE /organizations/{id}` | Organizations |
| `GET/POST /contacts`, `GET/PATCH/DELETE /contacts/{id}` | Contacts |
| `GET/POST /deals`, `GET/PATCH/DELETE /deals/{id}` | Deals |
| `POST /deals/{id}/move` | Body: stage, position, optional lost reason. Applies R12, R22 to R24 and writes the timeline entry |
| `GET/POST /activities`, `PATCH/DELETE /activities/{id}` | Activities. Filter by `contact_id` or `deal_id` |
| `POST /activities/{id}/done` | Marks a follow-up done or not done |
| `GET /{organizations,contacts,deals,activities}/{id}/delete-impact` | Counts shown in the delete confirmation |
| `GET /dashboard` | All dashboard figures in one response |

Errors return a status code and a plain message the UI can show, for example "A lost deal needs a reason."

### Screens

The layout follows mockup 2, "Midnight", in `docs/mockups/` (`mockup-2-midnight.html` and its two screenshots). The other two mockups were rejected.

A narrow Midnight rail on the left holds the logo mark and icon links, each with a small label, to Dashboard, Pipeline, Deals, Contacts and Organizations. The content area has a page title, a Sea Green "New deal" button, and white rounded panels on the page background `#F0F4F5`.

- **Dashboard.** A Midnight hero panel on top. On its left is expected revenue in large Sea Green type, with open pipeline, won this month and overdue follow-ups under it. On its right is the open pipeline as one stacked bar, one segment per open stage with its value. Below, one white panel holds the revenue line chart and the deals bar chart side by side, with the sales funnel (centred bars, step percentages) in a panel next to it. At the bottom, follow-ups (overdue first) sit next to recent activity.
- **Tables (Organizations, Contacts, Deals).** Search box on top left, add button on top right. Contacts has status filter chips. Sort arrows appear on column headings. Row actions are edit and delete icons. Clicking a row opens its record page. Add and edit use a slide-in panel. Late deals show the close date in Raspberry with a "Late" label.
- **Record pages.** A header panel with the main fields and edit and delete, a panel of linked records, and a timeline panel with a "Log activity" button. Timeline entries show an icon per type, the date, the description and any follow-up with a "Mark done" action.
- **Pipeline.** A Midnight strip on top shows the open value and expected revenue of the board, with the open pipeline as a stacked bar. Below it are six white columns, scrolling sideways if needed. Each column has a solid header in its stage color with the stage name and deal count, then its total value and expected revenue (Won and Lost show a total only). Cards sit on a light grey fill and show deal name, organization, value, probability and close date. Each open column ends with an "Add deal" button. Won and Lost columns are included, but only open columns count in the board totals.
- **Dialogs.** The delete confirmation names the record and lists counts. The lost reason prompt is a small dialog with the five reasons.

### Visual design

Follows the brand skill.

- **Type.** Instrument Sans for headings and body. JetBrains Mono for money, percentages, dates and counts in tables and cards. Instrument Serif only for a short line on the empty states.
- **Surfaces.** Page `#F0F4F5`, white rounded panels with no outline and a soft shadow. No one-edge borders, no single line at the top of the page.
- **Ink.** Midnight `#073B4C` for text. Sea Green and Marigold are too bright for text on white, so text and links in those hues use darker shades.
- **Buttons.** Primary buttons are Sea Green with Midnight text. Destructive actions use Raspberry with white text.
- **Stage colors.** New is Sea Green, Qualified is Marigold, Proposal is Coral, Negotiation is Cerulean, Won is Midnight, Lost is Raspberry. Each stage chip uses the brand's text color for that fill. Raspberry is also the alert color for late deals and overdue follow-ups.
- **Charts.** Revenue line in Cerulean, deals bar in Sea Green, funnel bands in stage colors for the open stages. Direct labels on the data where they fit, and a hover tooltip with exact values. Gradient fills are not used.
- **Motion.** Cards lift while dragged, a drop target column highlights, and totals count to their new values. Motion stays short and is skipped for users who prefer reduced motion.
- **Tone.** Plain business English, short labels, no exclamation marks. Empty states say what to do next, for example "No deals yet. Add the first one."
- **Money.** Always `US$` plus the amount. Large dashboard figures may be shortened, such as `US$1.2M`, with the exact figure on hover.

### Sample data

Created by `backend/seed.py`. It uses dates relative to today, so the dashboard's 12-month window and the late deals always look right.

- About 12 organizations across 6 or more industries.
- About 30 contacts, with at least 5 leads, 5 qualified and 5 customers.
- About 30 deals: 8 or more Won and 4 or more Lost spread over the past 12 months, the rest open across New, Qualified, Proposal and Negotiation, with a few past their expected close date.
- About 60 activities of all three types, including stage change entries for moved deals, 5 or more follow-ups due in the next two weeks and 3 or more overdue.
- All names, emails and phone numbers are made up.

### Testing

- **Backend (pytest).** Stage probability rules, close date and lost reason rules, reopening, the three cascading deletes and their counts, same-organization check on the main contact, position ordering, dashboard figures against known data.
- **Frontend (Vitest).** Money and date formatting, late deal detection, pipeline totals, table search and sort.
- **End to end (Playwright).** One test per section and per success criterion in `docs/intent.md`: add, search, sort, edit and delete on each table, drag between and within columns with a refresh in between, lost reason prompt, log an activity and mark it done, and a dashboard check after a deal is won. Each test fails on any console error.
- **Manual check.** Before the MVP is called done, a person walks through every screen in Chrome and looks at each one, as criterion 8 in `docs/intent.md` asks.

### Build order

1. Repo scaffolding: root scripts, backend and frontend skeletons, test runners.
2. Database tables, seed data and `npm run seed`.
3. Backend API with the business rules, with pytest.
4. App shell, brand theme, shared table and form components.
5. Organizations, Contacts and Deals tables and record pages.
6. Activities and timelines.
7. Pipeline board.
8. Dashboard.
9. End-to-end tests, the full browser walkthrough, polish.

Update `docs/STATUS.md` after each step.

## Open decisions

- None that block a start. The chart and funnel details on the dashboard are left to the designer, as `docs/intent.md` says.
