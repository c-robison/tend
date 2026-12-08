# SPEC.md: Tend (working name)

A self-hosted, body-first app for developing one body through strength work, intervals, Pilates, yoga, sitting, and walks and hikes.

Status: design for review. Written to be handed to Claude Code. Nothing here is trimmed for team capacity: build all of it.

Notation: "Chris decided" marks choices made by the owner. "Spec call" marks choices made by the spec author that Chris has not explicitly approved and may overrule.

---

## 1. Intent

Chris trains at home and walks and hikes. His activities live in separate apps, and planning his own sessions trips him up: self-directed workouts get cut short and repeat the same few motions.

The deeper intent, in his words, is "a tool for refining the body." Strength, cardio, yoga, and sitting are not separate hobbies. They are different ways of working on the same body, and they inform each other (sitting practice draws his attention to hips, leg flexibility, and lower back strength; cardio keeps legs and heart healthy).

So the app is organized around the body, not around activity types. The human figure is the main thing on screen. Interface controls stay out of the way.

Current personal focus: steadily better posture, framed as growing capacity (range, strength, endurance, awareness) and not as holding one perfect shape.

## 2. Goals, non-goals, anti-goals

### Goals

1. One place to do, record, and look back on all body work.
2. A guide that stays with the user through a session, start to finish.
3. Sessions drafted on demand from available time, mood, and owned equipment, so planning friction disappears and variety goes up.
4. Near-effortless logging of sets, reps, and weight for later analysis.
5. Interval timing with spoken announcements.
6. A visual of how every movement is performed, with a simple default view and detail on demand.
7. A body map that shows what has been worked and what has been neglected.
8. Exploration: make it interesting to discover new ways to develop the body.
9. Paths: progressions toward capabilities, with posture as the headline path.
10. Walks and hikes imported automatically, with analysis of how long, how fast, and how often.
11. Scheduling of routines and a weekly rhythm.

### Non-goals

- No native phone app. Chris decided.
- No GPS recording inside this app. Apple's Fitness app records; this app imports.
- No guided meditation content. Sitting is a plain timer with bells.
- No replacement for Resonance. That stays a separate app. Chris decided.
- No social features, sharing feeds, or leaderboards.
- No nutrition tracking.
- No multi-tenant accounts. One household instance. (Spec call: support a small number of local profiles so another household member can use it, with fully separate data.)

### Anti-goals (these make it a failure even if it works)

- It looks like a themed dashboard: boxes, cards, tables, and buttons with a colour scheme. Chris rejected exactly this.
- The figure looks clinical, robotic, or like a medical diagram.
- Logging a set takes more than one gesture in the common case.
- The app scolds, grades, or guilt-trips (streak shaming, red warnings about missed days, "bad form" labels).
- Health disclaimers or safety boilerplate anywhere in the interface or copy. Chris finds these patronizing. Do not add them.
- Points, badges, or confetti. (Spec call. Interest should come from the body map, paths, and discovery.)

## 3. Constraints

- Runs on Attic, Chris's home platform: Coolify runs containers, Homepage discovers apps by Docker labels, each app is a subdomain of attic.zerobison.com, hosts stay on the private LAN, Tailscale gives remote access, GitHub hosts the repo. Follow the Attic template repo and its Claude Code skill as the deployment contract. Read them before scaffolding.
- Primary device is an iPhone, used as an installed home-screen web app (PWA). Also usable in a desktop browser for planning and analysis.
- Must work with no network mid-session (home gym, trail). Sync when the network returns.
- Stack Chris is comfortable with: Linux, Docker, React, Python.
- Written copy and code comments: never use em-dashes.

## 4. Approaches considered

### Overall shape

| Approach | Trade-off | Outcome |
|---|---|---|
| PWA plus a small server and database on Attic | Needs a backend, but gives cross-device history and a place for health data to land | Chosen |
| Pure browser PWA with no server (like Resonance) | Simplest, but hikes cannot be pushed to it and history is trapped in one browser | Rejected |
| Extend an existing open-source workout tracker | Free exercise data and logging, but form-and-table interfaces fight the body-first design | Rejected. Open exercise data may be used as a starting list only |
| Native iPhone app | Could record GPS and read Apple Health directly | Rejected by Chris |

### How the body is drawn

| Approach | Trade-off | Outcome |
|---|---|---|
| A. Generated illustrations, one per movement | Most painterly, but flat images cannot be tinted by muscle, tapped by region, or kept consistent across hundreds of movements | Rejected |
| B. One posable figure, each movement stored as poses | Muscle tinting, tap-to-explore, motion, and the body map all come from one body. Risk: looks clinical if drawn lazily | Chosen by Chris |
| C. Posable figure plus generated art for atmosphere | More warmth, more moving parts | Not chosen |

### How sessions are drafted

| Approach | Trade-off | Outcome |
|---|---|---|
| A. Rules only | Instant, offline, predictable. No free-text input | Part of the choice |
| B. Language model only | Flexible, but slow, unpredictable, and unavailable offline | Rejected |
| C. Rules as the engine, a model as the ear | Model turns typed intent into settings for the rules. Sliders do the same job when the model is unreachable | Chosen by Chris |

## 5. Decisions Chris made

- Web app on Attic with a small backend. No native app.
- iPhone records walks and hikes with Apple's Fitness app. A bridge app pushes them to this app.
- The session experience is a guide that stays with him, not only a planner.
- Strength mode: follow a routine and record reps, as he did for years in Jefit.
- Interval mode: Tabata-style timer with announcements.
- The app drafts sessions from time available and how he feels. Drafts can be saved as routines.
- Screen stays awake during sessions.
- Equipment owned: weight bench, dumbbells, padded mat, Exo Chair (Pilates chair), Pilates reformer, TRX, kettlebells, various balance boards, bodyweight.
- Interface out of the way. Emphasize the human body.
- Body-first session screen with two states (quiet default, detail on tap): approved as a direction.
- Body as history view (worked areas warm, neglected areas pale): approved.
- Body map exploration and paths: approved.
- Yoga is in.
- Meditation as a pillar is out. A minimal sit (timer, bells, logged, feeds paths) stays.
- Posture framed as capacity, as the headline path, with periodic self-checks: approved.
- Posable figure. Rules plus model drafting.

## 6. System overview

One repository, one container.

- **Frontend:** React, TypeScript, Vite, installed as a PWA. Service worker caches the app shell, the movement library, and figure data. Local data in IndexedDB.
- **Backend:** Python, FastAPI. Serves the API and the built frontend.
- **Database:** SQLite on a mounted volume. (Spec call. Single household, simple backups. Use SQLAlchemy and migrations so a move to Postgres stays possible.)
- **Model access:** any OpenAI-compatible chat endpoint, configured by environment variables, pointed at a local model on Attic. Optional at runtime.
- **Health data bridge:** the Health Auto Export iPhone app posts JSON to an ingest endpoint. Manual upload of Apple Health's export file is the fallback and the way to backfill history.

### Offline and sync

- The phone is the source of truth during a session. Every log entry is written locally first.
- A sync queue pushes changes to the server when reachable. Records carry client-generated UUIDs and updated-at stamps. Last write wins per record. Session logs are append-only, so conflicts are rare.
- Drafting, timers, voice, and the body map all work offline. Only free-text drafting and new hike imports need the network.

## 7. The body model

This is the core data structure. Everything else reads from it.

### Regions

Neck, shoulders, upper back, mid back, lower back, chest, core, obliques, hips, glutes, quads, hamstrings, inner thighs, calves, ankles and feet, upper arms, forearms and grip, heart and lungs.

Each region maps to named shapes on the figure (front, back, and side). "Heart and lungs" is shown as a soft glow in the chest and is fed by walks, hikes, and intervals.

### Qualities

Strength, mobility, stability, endurance.

### Contributions

Every movement declares how much it develops each region and quality pair, as weights from 0 to 1. Example, goblet squat: quads strength 1.0, glutes strength 0.8, core stability 0.4, hips mobility 0.3, ankles mobility 0.2.

### Two things the map shows

1. **Warmth (recent work).** For each region and quality, sum the work done, weighted by contribution, with a decay so that work fades over roughly a week. Warm means recently worked. Pale means neglected. The decay half-life is a setting (default 5 days).
2. **Development (long-term).** Progress on paths and self-checks for that region. Shown in the region's detail view, not as colour on the default map.

"Work done" is normalized per style so that a hike, a yoga flow, and a strength session are comparable: use time under effort scaled by an intensity factor per movement, not raw weight lifted.

## 8. The figure

One body, drawn the same way everywhere: session screen, library, body map, paths, self-checks.

### Requirements

- **A posable skeleton.** Head, neck, a spine of at least three segments (so rounding, arching, and neutral are all visible, which matters for posture, yoga, and Pilates), shoulder girdle, upper arms, forearms, hands, pelvis, thighs, shins, feet.
- **Spec call: store poses in three dimensions and project to two.** Each pose is a set of joint rotations. A simple projection draws the figure from any chosen angle (side, front, back, three-quarter). This keeps one body consistent from every view and lets each movement pick its clearest angle. If the builder finds a two-dimensional rig with per-view poses gives better-looking results faster, that is acceptable, provided all other requirements hold.
- **Organic line.** Limbs and torso are drawn as tapered, brush-like forms with slight irregularity, as if made by hand with ink and wash. The irregularity is seeded so the figure does not jitter between frames. No perfect circles, no uniform stroke widths, no mannequin joints, no wireframe look.
- **Neutral body.** Not exaggerated, not gendered in a stereotyped way. Calm and capable.
- **Muscle regions as overlays** attached to the skeleton, so any region can be tinted in any pose. Working regions tint warm in proportion to the movement's contributions.
- **Tappable regions.** Tapping a region on the figure is the main way to navigate to it.
- **Motion.** Each movement has two or more key poses. The figure eases between them at the movement's natural tempo. Yoga and Pilates movements may have several poses in sequence. Motion is slow and breath-like, never mechanical.
- **Props.** Equipment is drawn in the same hand: dumbbell, kettlebell, bench, mat, reformer (carriage, footbar, straps, springs), Exo Chair (seat, pedal, springs), TRX straps with anchor, balance boards (rocker, wobble, roller types), wall, floor line. Props attach to hands, feet, or the ground and move with the pose.
- **Light and dark.** The figure and tints read well on both a light and a dark ground.

### Pose authoring and review

- Poses are data files in the repo, one per movement.
- Build a pose editor (development screen, also available to Chris in settings) to drag joints, set key poses, choose the camera angle, attach props, and preview motion.
- Build a gallery page that renders every movement's key poses in a grid.
- The builder must render and look at every pose. A pose that reads wrong (limbs through the torso, feet off the floor, an impossible joint) is a bug. Automated checks: feet or hands that should touch the ground do, joint angles stay inside human limits, props stay attached.

## 9. Movement library

Each movement record holds: name, other names, styles it belongs to, equipment needed, contributions (section 7), difficulty, how it is measured (reps, reps per side, time, breaths, distance), whether it carries load and what kind (weight, spring setting, strap angle, bodyweight), default tempo, key poses, camera angle, three or four short form cues, common mistakes, an easier and a harder variation, and which movements are good substitutes.

### Seed content

Author at least 350 movements, spread so that every piece of owned equipment is first-class:

- Bodyweight and mat: 60
- Dumbbell, with and without bench: 60
- Kettlebell: 35
- TRX: 35
- Reformer: 45
- Exo Chair: 30
- Balance boards: 20
- Yoga poses and transitions: 60
- Stretches and mobility drills: 30 (overlap with yoga is fine)

Open exercise datasets may seed names and muscle tags. Check the licence before using any. All poses, cues, and contributions are authored for this app.

Users can add their own movements with the pose editor.

### Equipment

An editable list. Each item records what the user owns in detail: dumbbell and kettlebell weights available, reformer and chair spring sets (springs are named and coloured per maker, so let the user define them), bench adjustability, board types. Drafting only uses what is listed and only prescribes loads that exist.

## 10. Sessions

A session is an ordered list of blocks. Each block has a style and a list of movements with targets. Sessions come from three places: drafted on demand, a saved routine, or built by hand.

### The session screen (all styles)

- The figure fills the screen, moving through the current movement, working regions tinted.
- Beneath it, small and quiet: movement name, current target (for example "12 at 35 lb"), and progress marks for sets or rounds.
- **Tap anywhere:** the set, hold, or pose is done.
- **Swipe up or down on a number:** adjust reps, weight, spring, or time before or after completing.
- **Tap the figure:** detail state. Labels for working regions and form cues appear on the figure itself, with common mistakes and the easier and harder variations beneath. Tap again to return.
- **Long press:** a small menu: skip, swap for a substitute, add a note, undo last entry, end session.
- **Swipe sideways:** peek at the next movement or go back.
- First use shows these gestures once, drawn as light hints over the figure. A setting can show small persistent controls for anyone who prefers them.
- The screen stays awake for the whole session. Use the Screen Wake Lock API and verify behaviour in an installed iPhone PWA. Include a fallback if it is unavailable.
- Ending early is always allowed and never commented on. The app records planned versus completed quietly for analysis.

### Strength

- Sets, reps, and load. Each set is pre-filled from the last time that movement was done. One tap confirms.
- A rest timer starts on its own after each set, shown as a slow ring around the figure, with a soft tone at the end. Rest length comes from the draft and can be changed.
- Supports per-side sets, timed holds, supersets and circuits (blocks that alternate movements), and warm-up sets.
- Gentle progression: when the last two sessions hit the top of the rep range, the pre-fill suggests the next load the user owns.

### Intervals

- Work, rest, rounds, and sets of rounds. Presets: Tabata (20 seconds on, 10 off, 8 rounds), 30/30, 40/20, every-minute-on-the-minute, plus custom.
- Each round can have its own movement or repeat one.
- **Spoken announcements:** next movement name during rest, a three-second countdown into work, halfway, "last round," and done. Distinct tones for start and stop.
- Use the browser speech engine for names and Web Audio for tones. Speech must be started from a user gesture on iPhone. Verify that audio plays over music from another app and decide how the ring switch affects it, then document the behaviour in settings.
- Nothing is logged mid-interval. Afterward, one optional screen to note reps per round or a general effort level.

### Pilates

- Reformer, Exo Chair, and mat sequences. Movements flow in order with reps or breaths.
- Each movement shows its spring setting, drawn on the apparatus itself. The setting is logged and pre-filled next time.
- Calm voice cues are optional: movement name and a single cue.

### Yoga

- A flow is a sequence of poses with holds measured in time or breaths, including sides and transitions.
- Voice gives the pose name, an optional cue, and a soft tone to move. Pace is adjustable (slower, as written, faster).
- Seed flows: at least 12, covering short morning, hip opening, hamstrings and lower back, shoulders and upper back, balance, a longer full practice, pre-sit preparation, and post-hike recovery.

### Sit

- A timer with an opening bell, a closing bell, and an optional interval bell. Nothing else on screen but the figure seated and still, breathing slowly.
- Optional: start with a short preparation sequence (yoga style) chosen for hips, legs, and lower back.
- Logged as time sat, with an optional note on posture comfort (a three-step scale drawn as figures, not words). This feeds the posture path.

### Walks and hikes

- Not run inside the app. Imported (section 13). They appear in history and on the body map like any session.

## 11. Drafting sessions

### What the user gives

- Time available.
- Any of: a style or mix of styles, an energy level, focus regions (tapped on the body), things to avoid today.
- Or nothing at all: "draft something" uses the map and paths.
- Or free text: "35 minutes, stiff from yesterday, something for my back."

### The rules engine

1. Filter the library to movements possible with listed equipment, in the chosen styles, at a suitable difficulty.
2. Score each candidate: need (how pale its regions and qualities are on the map), path work that is due, novelty (not done in the last few weeks scores higher), and fit to today's focus and energy. Subtract for overlap with movements already picked.
3. Fill a structure: warm-up, main blocks, cool-down. Balance front and back of the body, pushing and pulling, both sides, and upper and lower, unless a focus overrides it.
4. Fit to time using each movement's estimated duration, including rests and equipment changes. Group movements to limit equipment changes.
5. Prescribe targets from history: last loads and reps, or sensible starting points for movements never done.

The engine is deterministic for a given seed. "Reshuffle" gives a new seed. Any single movement can be swapped, and the app offers substitutes that serve the same purpose. The draft shows a preview of the body with the regions it will work tinted, so the user sees the shape of the session before starting.

Weights for need, novelty, and paths are settings with sane defaults.

### The model layer

- Sends the user's text plus a short description of available styles and regions to the configured model. Asks for a strict JSON object: duration, styles, energy, focus regions, avoid regions, notes.
- Validate the JSON against a schema. On any failure, timeout (5 seconds), or missing configuration, fall back to the sliders with whatever could be understood.
- The model never picks movements. The rules do.
- Optional second use: after a draft, one or two plain sentences on why this session ("your hamstrings and mid back have been quiet this week, and your posture path is due for back endurance work"). This sentence can also be generated from a template with no model.

### Routines

Any draft or finished session can be saved as a named routine, edited, duplicated, and scheduled. Routines can also be built from scratch in a simple builder: pick a style, add movements by tapping regions on the body or searching, set targets.

## 12. Exploring the body

### The map

- Home screen. The figure stands, front view, with a turn gesture to see the back. Regions glow by warmth.
- A quality switch (all, strength, mobility, stability, endurance) changes what the glow counts.
- A time switch (this week, this month, this season) changes the window.

### A region

Tapping a region opens it without leaving the body: the figure turns and comes closer to that area. Around it:

- **What you already do for it:** the sessions, hikes, and sits that fed it recently.
- **What is untouched:** which of the four qualities is pale here.
- **What you could try:** movements for this region you have never done or have not done in a long time, limited to owned equipment, each shown as a small moving figure. One tap adds it to the next session or starts a short session built around it.
- **Paths** that pass through this region and where you stand on them.

### Discovery

- A "something new" suggestion on the home screen: one unfamiliar movement or flow chosen for a pale area.
- Browsing the library is done by body region, by equipment, or by style, always as moving figures, never as a text list by default.

## 13. Paths and self-checks

### Paths

A path is a progression toward something the body can do. Each path has: a plain statement of the capability, the region and quality pairs it depends on, ordered stages, criteria for each stage (a self-check result, an amount of consistent work, or both), and movements suited to each stage.

Active paths influence drafting. Progress is shown on the body as well as in a simple stage view. Finishing a stage can reveal related paths.

Seed paths:

1. **Posture (headline).** Pieces: hip mobility, hamstring length, lower back endurance, mid back strength and mobility, core control, shoulder and chest opening, neck ease.
2. Sit comfortably for 30 minutes.
3. A stronger lower back.
4. Open hips.
5. A first pistol squat.
6. Pulling strength on the TRX.
7. Balance, using the boards.
8. Hike farther and faster on hills.
9. Kettlebell fundamentals through to the swing and get-up.
10. Reformer fundamentals.
11. A deep, comfortable squat.
12. Overhead reach and shoulder range.

Users can create their own paths.

### Self-checks

Short tests repeated every few weeks (cadence is a setting, default four weeks). Each is demonstrated by the figure and recorded with a timer, a count, or a picture scale where the user taps the figure that matches them.

Seed checks: unsupported upright sit (time), cross-legged knee height relative to hips (picture scale), standing against a wall with head, shoulder blades, and pelvis touching (comfort scale), forward fold reach (picture scale), deep squat hold (time), plank hold (time), prone back extension hold (time), single-leg balance each side (time), TRX rows at a set angle (count), shoulder reach behind the back (picture scale).

Results plot over time and feed the development layer of the body model.

### Tone

The app guides and does not grade. Cues describe good positions ("chest tall, knees follow toes"). Posture is treated as capacity that grows, with variety of position valued over holding one shape.

## 14. Walks and hikes

### Getting the data

- **Automatic:** Health Auto Export on the iPhone, set to post workouts (with routes) and optionally daily steps to `POST /api/ingest/health`, with a secret token in a header. Read the app's published JSON format before writing the parser. Store every raw payload before parsing so the parser can be fixed and re-run. Ingest must be idempotent: the same workout sent twice is stored once.
- **Manual:** upload of Apple Health's "Export All Health Data" zip. Parse workouts and their GPX route files. Used for backfilling years of history.
- **Direct GPX upload** for any single route.
- The phone reaches the endpoint on home Wi-Fi or over Tailscale. Document the setup steps in the README, including which Health Auto Export settings to choose.

### What is kept

Type (walk, hike, other outdoor), start, end, duration, moving time, distance, pace, elevation gain and loss, route points, heart rate if present, and source.

### Analysis

- How often: per week, month, and season, with a calendar view.
- How long and how far: trends, longest, typical.
- How fast: pace over time, pace against elevation, pace by distance band.
- When: time of day and day of week patterns.
- Where: each route on a map (MapLibre with OpenStreetMap tiles, cached), and recognition of repeated routes so "your usual loop" can be compared against itself over time.
- Daily steps as a quiet background trend if ingested.
- All of it also feeds the body map: legs endurance, heart and lungs.

Imported strength or yoga workouts recorded elsewhere are ignored by default to avoid double counting, with a setting to include them.

## 15. Scheduling

- A weekly rhythm: assign a style, a routine, or "draft for me" to days and rough times.
- A calendar showing planned and done.
- Today view: what is planned, with one tap to start, and the option to draft something else.
- Missed days simply pass. Nothing turns red. The planner can offer to move a missed session.
- Reminders by web push for the installed PWA, off by default.
- A private calendar feed (ICS) so planned sessions show in Chris's calendar app.

## 16. History and analysis

- Timeline of everything, filterable by style and region, each entry shown with a small figure tinted by what it worked.
- Per movement: every set ever logged, load and reps over time, best efforts.
- Per region and quality: work over time.
- When and how: time of day, day of week, session length, split by style.
- Planned versus completed: how often sessions end early and at what point, since cutting short is a stated problem.
- Variety: distinct movements and regions covered per four weeks.
- Charts follow the same quiet, hand-drawn character as the figure. No dashboard grid.
- Full export of all data as JSON and CSV. Import of past logs from CSV with column mapping, so Jefit history can be brought in if Chris has an export.

## 17. Look and feel

- The body is the largest thing on every primary screen.
- Controls are gestures first. Visible controls are few, small, and text-like, not boxed buttons.
- No cards, no tab bars full of icons, no tables on primary screens. Navigation is through the body and a single unobtrusive menu.
- Colour carries meaning only: warmth for work. Everything else is near-neutral.
- Type is calm and sparse. Numbers are quiet until being adjusted.
- Motion is slow and breath-paced. No bounces, flashes, or celebratory effects.
- Light and dark modes.
- The exact palette, typeface, and line character are for the builder to propose with three rendered options of the session screen and the map, using the real figure, for Chris to choose from before the rest of the interface is built. Earlier flat mockups in three colour themes were rejected as looking like terminal themes: differences must be in line, shape, and texture, not palette swaps.

## 18. Data model (tables)

profile, equipment_item, movement, movement_pose, movement_contribution, routine, routine_block, routine_item, session, session_block, session_entry (one row per set, hold, pose, or interval round), sit, outdoor_activity, route_point, daily_steps, path, path_stage, path_enrollment, self_check, self_check_result, schedule_slot, ingest_raw, setting.

All user records have a UUID, created and updated stamps, and a profile id.

## 19. API (outline)

- `/api/movements`, `/api/equipment`, `/api/routines`, `/api/sessions`, `/api/sits`, `/api/paths`, `/api/checks`, `/api/schedule`: standard read and write.
- `/api/sync`: batched push and pull for the offline queue.
- `/api/draft`: rules engine. Also runs fully in the browser for offline use, so implement the engine once in TypeScript and call it from both places, or keep it client-only. (Spec call: client-only engine, server stores results.)
- `/api/interpret`: free text to draft settings through the model.
- `/api/ingest/health`, `/api/import/apple-health`, `/api/import/gpx`, `/api/import/csv`.
- `/api/map`: computed warmth and development, also computable on the client.
- `/api/outdoor/...`: activities, routes, analysis.
- `/api/export`.
- `/calendar.ics`.

## 20. Deployment

- One Dockerfile. The container serves API and frontend on one port. A volume holds the database and raw ingests.
- Follows the Attic template: Coolify deployment, Homepage Docker labels, subdomain under attic.zerobison.com, HTTPS (required for the service worker, wake lock, and push).
- Environment variables: ingest token, model endpoint URL, model name, model key, public base URL, timezone (default America/Chicago).
- A README covering install on Attic, adding the app to the iPhone home screen, Health Auto Export setup, backfill from an Apple Health export, and backup and restore.

## 21. Testing and acceptance

- Unit tests: drafting (equipment filter, time fit, balance, determinism), body map math, progression pre-fill, ingest parsing with fixture payloads, idempotent ingest.
- Pose checks from section 8, run in CI, plus the rendered gallery.
- Browser tests of each session style end to end, including airplane mode mid-session and later sync.
- On a real iPhone as an installed PWA: screen stays awake for a 45-minute session, voice and tones work, a logged set survives closing the app.

It is done when Chris can: open the app and see his body with warm and pale regions; say he has 35 minutes and get a session he would not have planned himself; run it start to finish touching the screen once per set; run a Tabata with spoken cues; flow through a yoga sequence; sit with a bell; finish a hike and find it analysed without doing anything; tap his hips and find something new to try; and see where he stands on posture.

## 22. Left to the builder

Library choices within the stack, the figure's rendering technique, the exact projection and pose format, chart drawing, the decay and scoring formulas (within the behaviour described), database indexes, and visual details not fixed above. Where this spec and the Attic template disagree on deployment, the template wins.

## 23. Spec calls to confirm

1. Working name "Tend."
2. No points, badges, or streak mechanics.
3. A few local profiles for other household members.
4. SQLite as the database.
5. Poses stored in three dimensions and projected, with a two-dimensional rig allowed if it looks better.
6. Drafting engine runs in the browser.
7. Imported non-outdoor workouts ignored by default.
8. Reminders off by default.
9. CSV import for old Jefit logs.
10. Visual direction chosen from three rendered options early in the build.
