# Looma Product Blueprint

## 1. Product vision

**Looma is a friendly workspace where people can decide what to do, focus on it, track their effort, and think visually in one place.**

It is not a Trello clone. Trello is mainly a task board. Looma will connect three ways of working:

1. **Plan** — projects, boards, and tasks.
2. **Focus** — a stopwatch or Pomodoro timer linked to the task being worked on.
3. **Think** — mind maps, flowcharts, and free-form visual brainstorming that can become real tasks.

The key Looma flow is:

`Idea on a canvas → create a task → plan it on a board → start focus → see time and progress.`

## 2. Who Looma is for

Start with individuals, students, freelancers, and small teams who want one simple place for their work. They should not need to know project-management terminology before using it.

Later, Looma can support agencies, product teams, creators, and startups.

## 3. Problems Looma solves

| User problem | Looma solution |
| --- | --- |
| “I do not know what to work on today.” | Focus dashboard with today, overdue, and upcoming tasks. |
| “My tasks are scattered across notes and apps.” | Projects and boards in one workspace. |
| “I lose focus or cannot estimate effort.” | Task-linked stopwatch and Pomodoro sessions. |
| “My ideas are messy before they become tasks.” | Mind maps, flowcharts, and a free-form canvas. |
| “My team cannot see what is happening.” | Shared workspaces, members, activity, comments, and realtime updates. |

## 4. Product principles

- **Simple first:** show only what a user needs for the current job.
- **Useful empty states:** explain the next action when there is no data.
- **One-click path:** create a task, start a timer, or add an idea without hunting through menus.
- **Calm, not crowded:** generous spacing, clear language, and limited visual noise.
- **Mobile-aware:** important actions work on small screens.
- **Accessible:** labelled inputs, keyboard use, readable colour contrast, and no meaning conveyed by colour alone.
- **Fast by default:** optimise the common board and task actions before adding advanced features.
- **Safe by design:** users only see workspaces and data they are allowed to access.

## 5. User-friendly language

Use plain labels: **New task**, **Start focus**, **Due today**, **Invite teammate**, and **Create project**. Avoid terms such as “entity”, “artifact”, “sprint”, or “resource” unless they are truly needed.

Every major screen needs a clear primary action, a helpful empty state, loading feedback, validation messages, and a recoverable error message.

## 6. Product pages

| Page | Purpose |
| --- | --- |
| Landing page | Explain Looma, show its value, and invite people to try it. |
| Sign up / log in | Secure access through email, Google, or GitHub. |
| Onboarding | Help a new user create a workspace and first project. |
| Focus dashboard | Show today’s work, overdue tasks, quick add, and time summary. |
| Workspace home | Home for a person or team: projects, members, and recent activity. |
| Project overview | Project goal, progress, people, deadlines, and quick links. |
| Board view | Columns and cards for planning task flow. |
| Task detail panel | Full task: description, checklist, dates, labels, people, comments, files, and time. |
| Focus timer | Start/stopwatch or Pomodoro, optionally attached to a task. |
| Time reports | Daily and weekly time spent by task or project. |
| Mind-map / flowchart | Structured boxes and arrows for planning a process or idea. |
| Visual canvas | Freehand brainstorming, sticky notes, sketches, and diagrams. |
| Search and notifications | Find work and see assignments, comments, and reminders. |
| Settings | Profile, theme, notifications, workspace members, security, and later billing. |

## 7. Build phases

Each phase ends in a usable release. Do not begin a later phase until the current one works, is checked, and is deployed when appropriate.

### Phase 1 — Looma V1: personal board (first deployment)

**Build:** Rename and polish the existing app; fix task creation; create/delete/update tasks; search; validate forms; save boards and tasks in browser `localStorage`; responsive layout; empty states; deploy.

**Problem solved:** one person can manage simple work and retain it after refresh.

**Learn:** React components, props, `useState`, controlled forms, immutable array updates, `useEffect`, localStorage, routing, and deployment.

### Phase 2 — stronger task workflow

**Build:** proper Kanban columns, filters, sorting, task edit, drag-and-drop, task ordering, and better task details.

**Problem solved:** users can see and move work through a clear process.

**Learn:** derived state, reusable components, drag/drop events, data modelling, and state organisation.

### Phase 3 — personal focus and time

**Build:** stopwatch, configurable Pomodoro timer, task-linked focus sessions, daily total, and basic history.

**Problem solved:** users can focus and understand where their time goes.

**Learn:** dates, intervals, cleanup, browser persistence, and time calculations.

**Important timer rule:** store a session `startedAt` timestamp and calculate elapsed time from it. Do not rely on a visible counter alone; it becomes wrong after a refresh or inactive browser tab.

### Phase 4 — product experience

**Build:** landing page, logo/visual system, responsive navigation, onboarding, keyboard shortcuts, and better loading/error states.

**Problem solved:** a non-technical person understands Looma and can begin without guidance.

**Learn:** design system, responsive layout, UX writing, accessibility, and product onboarding.

### Phase 5 — real accounts and cloud data

**Build:** login/sign-up; Google and GitHub sign-in; database; protected pages; cloud-synced boards/tasks; secure access rules.

**Problem solved:** users can access their work from any device and private data is protected.

**Learn:** authentication, database relationships, asynchronous data, loading/errors, environment variables, and authorization.

### Phase 6 — workspaces and teams

**Build:** workspaces, projects, invitations, members, roles (owner/admin/member), comments, and activity history.

**Problem solved:** teams can work in a shared space while protecting private information.

**Learn:** permissions, relational data, server-side checks, and audit trails.

### Phase 7 — reports and realtime

**Build:** time reports, project progress, realtime board changes, notifications, and reminders.

**Problem solved:** teams stay informed without manually refreshing or asking for status.

**Learn:** realtime subscriptions, event-driven UI, aggregation, and notifications.

### Phase 8 — visual planning

**Build:** structured mind maps/flowcharts first, then a free-form Excalidraw canvas; convert a visual item into a Looma task; link tasks back to the canvas.

**Problem solved:** users can move from rough ideas to planned, actionable work.

**Learn:** node/edge data, third-party libraries, canvas persistence, and collaboration conflicts.

### Phase 9 — SaaS launch hardening

**Build:** pricing and billing, usage limits, backups, monitoring, tests, security review, legal pages, support contact, and analytics.

**Problem solved:** Looma can be operated reliably as a product for real users.

**Learn:** payments, observability, automated testing, rate limiting, and operations.

## 8. Technology decisions

### Recommended stack

| Need | Technology | Why |
| --- | --- | --- |
| Frontend | React + Vite | Keep the current project and build a fast single-page app. |
| Language | JavaScript in V1, then TypeScript gradually | Start comfortably; add stronger error checking as the app grows. |
| Styling | Tailwind CSS | Fast consistent UI using shared spacing, colours, and component patterns. |
| Routing | React Router | Handles pages such as dashboard, project, board, and settings. |
| Server data later | TanStack Query | Caches server data and handles loading, retries, and refetching. |
| Small global UI state later | Zustand | Keeps non-server state such as a sidebar or active timer organised. |
| Database + backend services | Supabase (PostgreSQL, Auth, Storage, Realtime) | One free-first service for secure database, login, files, and realtime features. |
| Custom server logic later | Node.js + Express | Use when Looma needs custom APIs, webhooks, billing, or complex business rules. |
| Database schema access if Express is added | Prisma | Safer, readable access from Node/TypeScript to PostgreSQL. |
| Structured diagrams | React Flow (`@xyflow/react`) | Purpose-built draggable nodes and connecting edges for flowcharts and mind maps. |
| Freehand whiteboard | Excalidraw | Add a mature drawing editor instead of building one from scratch. |
| Frontend deployment | Vercel | Simple Git-based deployment and previews. |
| Error monitoring later | Sentry | Shows real production errors so they can be fixed. |

### Why this instead of pure MERN?

You will still use your MERN knowledge: React, JavaScript/TypeScript, Node.js, APIs, and authentication. The planned difference is **PostgreSQL instead of MongoDB**. Looma has many relationships—users, workspaces, roles, projects, tasks, comments, and time sessions. PostgreSQL makes those links and permission checks easier to model safely.

MongoDB is not wrong; it is simply not the strongest default for this multi-workspace collaboration SaaS.

## 9. Free-first plan and authentication choice

Start free and avoid paid tools until Looma has real users or a clear need to upgrade.

### Best initial choice: Supabase Auth

Use Supabase for PostgreSQL database, authentication, storage, and realtime together. This reduces the number of services, integrations, dashboards, and costs while we are learning. Its free plan currently includes 50,000 monthly active users, a 500 MB database, 1 GB storage, and two active projects; inactive free projects can be paused after one week. Recheck limits before launch because prices and quotas can change.

### Clerk is also valid

Yes, Clerk can provide Google/GitHub OAuth, email login, and polished ready-made auth screens. It is a good option if authentication UI and speed of setup are more important than keeping services minimal. Clerk’s Hobby plan is currently free and lists up to 50,000 monthly retained users per app, but its organisation features and future paid requirements must be reviewed before choosing it permanently.

### Decision

For Looma, choose **Supabase Auth first** in Phase 5. It keeps auth and the PostgreSQL data model together. We can use Clerk instead only if we later decide its authentication experience saves enough time to justify a second service.

Vercel’s Hobby tier is currently free for starting personal projects and supports Git deployments, HTTPS, and preview deployments. Its terms and limits should also be checked again when Looma becomes commercial.

## 10. Core data model (future-ready)

Start small, but keep these concepts separate:

`User → Workspace → Project → Board → Column → Task → TimeSession`

Additional connected records later:

- `WorkspaceMember`: which user is in a workspace and their role.
- `Comment`, `Attachment`, `Label`, and `Activity` for task collaboration.
- `Canvas` with saved Excalidraw elements.
- `Diagram` with React Flow nodes and edges.
- `CanvasTaskLink` or `DiagramTaskLink` to connect an idea to a task.

Every database row should have an ID, creation time, and update time. Permission checks happen on the server/database, never only by hiding a button in the user interface.

## 11. Industry-grade checklist

Before describing Looma as production-ready, confirm:

- Secure authentication and database row-level permissions.
- Input validation on both client and server.
- No secrets committed to Git; configuration lives in environment variables.
- Error, loading, empty, and offline states for important screens.
- Automated tests for important task, auth, and permission flows.
- Mobile and keyboard checks; accessible colour contrast and labels.
- Monitoring, backups, and a process for fixing production errors.
- Rate limits and abuse prevention on public endpoints.
- Privacy policy, terms, and a support contact before public launch.
- A simple analytics system that respects user privacy and measures activation, retention, and feature use.

## 12. What we do next

Build only **Phase 1** now: transform the existing code into a polished, deployable Looma personal board. Do not add authentication, teams, canvases, or a backend yet. When Phase 1 is working, deploy it and start the next phase from a stable base.

