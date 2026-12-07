# Frame · 1928OS

**Frame** is the studio workspace of [1928 Creative Studio](https://1928creativestudio.com): Pumble-style team chat and the studio's ERP in one app. Everyone uses the same sign-in, and each role lands on its own home screen. The look and motion come from the studio's website: near-black and crimson, the "forming frame" intro, a 3D studio room on the sign-in screen, and a logo that loops **FRAME ↔ 1928OS**.

- **Stack:** Node.js 22 + Express, built-in SQLite (`node:sqlite`) with full-text search, WebSockets (`ws`), WebRTC calls, and a vanilla-JS frontend with no build step. Fonts are self-hosted (Montserrat, Inter, Instrument Serif and JetBrains Mono, all SIL OFL).
- **Dependencies:** express, helmet, express-rate-limit, zod, qrcode, ws, exceljs, nodemailer. `npm audit` reports 0 vulnerabilities.
- **Docs:** [Deploy on Hostinger (step by step)](docs/HOSTINGER-DEPLOYMENT.md) · [Security design & test report](docs/SECURITY.md) · [Studio analysis: website → Frame](docs/STUDIO-ANALYSIS.md)

## One login, a home for every role

| Who | Role | Home screen |
|---|---|---|
| Amii Panchal | Creative Head | **Review queue** (Deliver / Changes in one tap), today's agenda, the studio process rail for every live project, team workload, team deadlines |
| Tusshar Panchal | Marketing Head | **Client pipeline** by phase, outstanding / overdue / received money, overdue invoices, work by service, team deadlines |
| Trusha · Harsh · Urvish | Graphic Designer / Video Editors | **Their numbered queue**, today's agenda, latest feedback on their work, their recent uploads, projects they're on |
| Nidhi Ludhani | Social Media Manager (+ project manager) | **Seven-day planner**, her queue, a studio-wide project tracker, feedback |
| System Admin | Admin | **System health**: backups, mobile numbers, locked accounts, phones awaiting approval, disk space, recent audit activity, and shortcuts to every admin control |
| Clients | Guest | Only the channels they're invited to |

### Who can do what

| | Admin | Creative Head | Marketing Head | Social Media Manager | Designer / Video Editor |
|---|---|---|---|---|---|
| Add a task for themselves (My work → **Add task**) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Mark their own work **Delivered** (the assigner is notified and can reopen it) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Assign work to others (**Tasks** page, calendar, channel boards) | Anyone | Anyone | Marketing + creative team | Designers, editors, social | — |
| Edit, reassign or delete a task | Any | Any | Any | The ones they created | Their own tasks |
| Create channels · start new DMs | ✅ | ✅ | ✅ | — | — |
| Remove people from a channel or group DM | ✅ | ✅ | ✅ | — | — |

Staff can still read and reply in every channel and DM they're in. **My work** shows what's on your plate (work from others plus your own tasks). **Tasks** is where Admin, the heads and the Social Media Manager assign work and track everything they've handed out, as a board or a list. On the **calendar**, clicking a task opens it to edit, reassign or deliver, and the day panel has an **Assign task** button.

Every project can follow the studio's own process, **Discover → Define → Create → Connect → Grow**. Frame plans the phases from the project dates and shows them on the timeline, the calendar and the dashboards.

## Try it on a laptop

```bash
npm install
npm run seed:demo        # the real team (admin, amii, tusshar, trusha, harsh, nidhi, urvish) + demo clients, projects, tasks, leave; prints one-time passwords
SMS_PROVIDER=test npm start   # http://localhost:3000; login codes are written to sms-outbox.jsonl next to the database
npm run test:security    # 109 automated attack tests against an isolated copy
```

**Forgot password?** on the sign-in screen lets anyone reset their own password with a code texted to their registered mobile. When Mail is set up, a second code is emailed too, and both are needed. Authenticator-app users use an app code instead. Every device is signed out afterwards. Heads can also reset staff passwords (Team → Employees), and the admin can reset anyone's. If even the admin is stuck, run `node scripts/reset-password.js <username>` on the server.

First sign-in for every account: password → **6-digit code by SMS** to the registered mobile → choose a new password. The `test` SMS provider is refused in production.

## What's inside

### Team chat (Pumble feature set)
| Feature | |
|---|---|
| Public & 🔒 private channels, browse/join/leave, topics, archive | ✅ |
| Direct messages & group DMs | ✅ |
| Threads with reply counts | ✅ |
| Emoji **reactions** for everyone, with a picker and recent emoji | ✅ |
| @mentions, `@channel` / `@here`, and **@tag groups** (e.g. `@reel-master`) | ✅ |
| Share **images, videos, voice notes, PDFs, PSD/AI, Office, ZIP** up to **10 GB** per file (resumable 8 MB chunks; drag & drop, paste, progress, lightbox, in-chat video player) | ✅ |
| **Voice messages & video messages** (record in browser) | ✅ |
| **Google Meet**: *Meet now* from any channel or DM posts a real meet.google.com link; scheduled meetings send Google Calendar invites | ✅ |
| Quick in-app voice & video calls, screen sharing, call recording (up to 8 people) | ✅ |
| Channel tabs: Messages · **Tasks** · Files · Pinned | ✅ |
| **Channel task boards**: each channel and group chat has its own To do / In progress / In review / Delivered board. Heads assign work there or turn any message into a task (⋯ → *Create task from message*); a live task card appears in the chat, and moves are logged in the channel. Tasks also show on the person's My work, with a link back to the channel. In channels with a client guest, nothing about tasks is posted in the chat. | ✅ |
| Saved items, Mentions & reactions feed, Threads view, Files view | ✅ |
| Drafts (synced) & **scheduled messages** · "Remind me about this" | ✅ |
| Edit / delete, mark unread, copy link, star, mute | ✅ |
| Full-text **search** (messages + files) | ✅ |
| Presence dots, typing indicator, custom status, **pause notifications (DND)** | ✅ |
| Desktop notifications + sound, unread & mention badges | ✅ |
| **Guest** accounts (clients: chat only, invited channels only) | ✅ |
| Message retention setting | ✅ |

### Studio ERP
- **Punch in/out:** allowed only within **250 m** of the studio. Every punch is signed by a device-bound key and checked against a one-time challenge and server time. An optional office-Wi-Fi lock and fake-GPS flags are included. A person's first phone is trusted automatically, the heads are always trusted, and only a staff member's extra phone needs a head's approval.
- **Calendar:** month and week views. Click any date to add an **event**, a **meeting** (optional Google Meet link) or a **to-do**. You can invite people (they RSVP), set private / invited / whole-team visibility, and get a reminder 10 minutes before. Deadlines, milestones, approved leave and holidays appear alongside.
- **Employees:** the **Creative Head and Marketing Head add, edit, deactivate and remove** designers, editors, social media managers and guests (Team → Employees), and can reset passwords or attendance phones. Heads and admins are managed by the System Admin.
- **My work / Team:** kanban with drag & drop. The Creative Head assigns work to everyone; the Marketing Head assigns to marketing and creative staff. Only a head marks work finished.
- **Deadline alerts:** fire 3 days before, 1 day before, on the day, and daily while overdue, for any task that isn't finished. They arrive in-app, as desktop pop-ups and by email. Each dashboard also has a "deadline radar".
- **Accurate project timeline:** day-exact Gantt chart (inclusive end dates, IST "today" line, Sundays shaded, week/month/quarter zoom). It shows milestone progress and task due-date markers, with click-to-edit milestones.
- **Leave:** staff request leave (casual, sick, earned, WFH, unpaid; half days). The **Creative Head or Marketing Head approves** it, and no one can approve their own. Includes balances, a team calendar, and holidays and Sundays excluded from day counts.
- **Tags:** heads give people badges ("Reel Master"), which double as mention groups.
- **Idea board**, **Finance** (GST invoices, expenses, payroll hours).
- **Design:** the studio's own brand language: near-black with one crimson accent, heavy uppercase Montserrat headlines, `1928 // …` mono labels, a red glow, a custom line-icon set, the forming-frame intro and the FRAME ↔ 1928OS logo loop. Dark by default, with a light mode. *Reduce motion* turns the animation off. Fonts are self-hosted, so nothing loads from third parties.
- **Role dashboards** with no security or risk panels. Security lives only in the Admin console.

### Plugins (Admin console → Plugins; secrets encrypted)
- **Excel:** properly formatted `.xlsx` with real formulas, ₹ formats, frozen headers, filters and totals for Finance (Summary, Invoices, Expenses, By category, Payroll hours), Tasks, Attendance and Leave.
- **Mail (SMTP):** works with Hostinger Email. Sends deadline, task and leave alerts, and Excel reports as attachments.
- **Google Workspace:** creates Google Meet meetings and Calendar invites, and saves chat files or Excel reports to Drive (reports can be converted to Google Sheets). Uses the least-privilege scopes `calendar.events` and `drive.file`.
- **SMS:** sends the login codes through MSG91, 2Factor or Twilio. It's configured in the server env file, so the first sign-in works.
- **ChatGPT:** `/gpt your question` in any channel posts the answer for the team.

### System Admin holds every control
Users & access, roles, mobile numbers and two-step method (SMS or authenticator app), password resets, plugins, office geofence & network lock, studio settings (leave policy, holidays, retention), **Security center (Confidentiality · Integrity · Availability · Authenticity)** and the tamper-evident **audit log**. These are visible only to the admin.

## Roles
`admin` · `creative_head` · `marketing_head` · `graphic_designer` · `video_editor` · `social_media_manager` · `guest`

All permissions live in `src/rbac.js`, and anything not granted there is denied.

## Layout
```
src/server.js            app, headers/CSP, routing, dashboard
src/realtime.js          WebSocket hub: presence, typing, live messages, call signalling
src/scheduler.js         deadline alerts, scheduled messages, reminders, retention, backups
src/routes/chat.js       channels, DMs, threads, reactions, mentions, pins, saved, drafts, search
src/routes/files.js      secure uploads (magic-byte sniffing), resumable 10 GB chunked uploads, range downloads
src/routes/leaves.js     leave requests / approvals / calendar
src/routes/tags.js       tags & mention groups
src/routes/calendar.js   calendar events, to-dos, RSVPs, Google Meet
src/routes/people.js     employee management for heads
src/routes/dashboard.js  role home screens (one login, data scoped per role)
src/plugins/sms.js       SMS login codes (MSG91 / 2Factor / Twilio)
src/routes/plugins.js    ChatGPT, Google Drive OAuth, Mail
src/routes/exports.js    Excel download / email / Drive
src/plugins/*.js         excel, mail, gpt, drive, encrypted settings
public/js/*.js           core, chat, calls (WebRTC), pages, calendar, admin, main
public/fonts/            Montserrat, Inter, Instrument Serif, JetBrains Mono (SIL OFL, self-hosted)
scripts/set-mfa.js       emergency switch between SMS and authenticator app
tests/security-test.mjs  automated pentest suite
deploy/                  nginx (WebSocket + uploads), systemd, coturn, off-site backup
```
