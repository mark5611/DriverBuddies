# RoadComms

Group voice chat for people driving or riding together. Friends join a **ride**, talk to each other hands-free, and keep listening to their own music. A shared map warns the group when someone falls behind.

**Audience:** car drivers *and* motorcyclists. Motorcyclists are covered with helmet intercoms and handlebar remotes; see 2.

> Status: planning. iOS first (native Swift / SwiftUI). Android later as a separate app.

---

## 1. Core ideas

- **Rides are one-off sessions.** A ride is created for one drive and ends when the leader ends it, or when everyone has left. Recent rides can be restarted with the same friends in one tap.
- **Music keeps playing.** Voice is mixed on top of the user's music app (Spotify, Apple Music, …). With optional **ducking**, the music volume is lowered while someone talks, instead of stopping.
- **Talk your way.** Each user chooses for themselves:
  - **Push-to-talk:** the mic is only open while the talk button (or a mapped headset/steering-wheel button) is held.
  - **Always on:** an open mic, with voice detection, so silence is not transmitted.
- **Nobody gets lost.** The map shows every member. Anyone who falls too far behind the leader (measured as a time gap) triggers an alert, and sees the leader's route so they can catch up.

---

## 2. Voice and audio routing

The app picks the best audio route automatically (**Auto**, the default). The user can override it in Settings.

| Connected device | What the app does | Trade-off |
| :--- | :--- | :--- |
| **Bluetooth with mic** (headset, car hands-free, helmet intercom) | **Phone mic mode (default):** music and voices play over high-quality Bluetooth A2DP, and the phone's own mic records. | Full music quality. The phone mic is farther away and picks up road noise. |
| | **Headset mic mode (HFP):** the device's own mic records. | Better voice pickup, but Bluetooth switches to call mode: music quality drops while the mic is in use, and switching takes about 0.5–1 s. |
| **Bluetooth without mic** (speaker, some car stereos) | Music and voices over A2DP, phone mic records. | No conflict. |
| **Wired** (AUX, USB, headphones) | Normal playback and recording. | No limitations. |
| **CarPlay** (later version) | Audio goes through CarPlay. Wired CarPlay uses USB; wireless CarPlay uses Bluetooth for pairing and Wi-Fi for audio. | A CarPlay screen needs a special entitlement from Apple, so it is not in v1. |

**Known risk: your music getting into the voice chat.** Echo cancellation removes only the audio the app plays itself (your friends' voices), not other apps' music. In phone mic mode, music from the car speakers can be picked up and sent to the group. Mitigations:
- Push-to-talk is the recommended default.
- Ducking lowers the music while you talk.
- Noise suppression and voice detection in always-on mode.
- To be measured in a real car during the first prototype (v0.1).

**Motorcycles:**
- The phone is in a pocket or tank bag, and wind noise is extreme, so the phone mic can't be used. A helmet intercom (Bluetooth headset) means **headset mic mode (HFP)**, and music quality drops while the mic is open.
- The motorcycle default is therefore **always on with voice detection**, so the mic is open only while someone speaks. Push-to-talk can be mapped to a handlebar or intercom button.
- At first launch the user picks a profile, **Car** or **Motorcycle**, which sets these defaults. It can be changed in Settings.

**Road and wind noise:** how much noise the phone mic and helmet mics pick up will be measured in the v0.1 test. That test decides the default mic mode for cars.

**Background:** voice and location must keep working with the screen locked or while another app (e.g. navigation) is in front. This needs the iOS background audio and location modes. Apple's PushToTalk framework will be evaluated; it is unknown whether it allows music to keep playing.

---

## 3. Map and fall-behind alerts

Falling behind is measured as a **time gap**: *how long ago the leader was where the member is now*. A fixed distance does not work: 150 m is about 4 seconds on a motorway, but a whole block in town.

### Time-gap calculation

1. **Leader trail:** the leader's phone records a breadcrumb point every 10–20 m. Each point stores a sequence number, position, time, and the leader's **total moving time so far** (moving seconds since the ride started): `(seq, lat, lon, t, moving)`.
2. **Match:** each member's position is matched to the nearest point on the trail, within a corridor of about 40 m plus the GPS accuracy.
3. **Leader passing time:** interpolate between the time stamps of the two trail points either side of the match. Example: 40 % of the way between 10:00:00 and 10:00:05 gives 10:00:02.
4. **Gap:** the leader's **moving time** since that passing time. Time the leader spends stopped (traffic lights, fuel stops) is not counted, so a stopped leader doesn't make the whole group "behind".

```
moving_at_match = interpolated total moving time at the member's matched point
gap             = leader's latest total moving time − moving_at_match
```

Because each point carries its own running total, deleting old points never changes the result (see "Deleting old breadcrumbs").

- **No clock synchronisation needed:** both times come from the leader's own trail. Each phone separately tracks how long since the leader's last update; if that is too old, alerts pause.
- **Why not distance ÷ speed:** average speed jumps around with traffic, so it gives noisy results. The trail's time stamps record what actually happened on that road.
- **Who calculates it:** every phone calculates everyone's state from the shared positions. There is no server logic and no dependency on the leader's phone. Each phone plays its own alerts.

### States

| State | Condition | What happens |
| :--- | :--- | :--- |
| **OK** | gap < 30 s, or less than 150 m back along the trail | – |
| **Behind** | gap > 30 s **and** more than 150 m back, held for 10 s | Visual marker on the map and member list; optional quiet sound |
| **Back in line** | gap drops below 20 s | Marker clears. The lower threshold stops it flickering at the limit |
| **Lost** | gap > 2 min | Spoken and visual alert for the group ("Dani is 2 minutes behind"). Dani's map shows the leader's trail |
| **Off route** | more than 40 m from the trail for over 15 s | "Dani left the route" for the group; the leader's trail is shown to Dani |
| **No signal** | no update for over 30 s | Pin faded with "last seen …", no alerts |
| **Joining route** | late joiner not yet on the trail | No alerts until they reach the trail |

- The 150 m minimum stops false alarms in slow traffic, where 30 s may only be a few cars back.
- **Settings:** the main setting is the **time gap**, 30 s by default (range 15 s – 2 min). The minimum distance and the "lost" threshold are fixed at first.
- All numbers are starting values, to be tuned with recorded test drives.

### Edge cases

- **Out-and-back roads, loops, roundabouts:** the trail passes the same place twice. Matching only searches near the member's previous match (progress only moves forward), and the member's heading must roughly match the trail direction (within about 60°).
- **Member ahead of the leader:** they don't match onto the trail, so the state is OK.
- **GPS jitter:** readings worse than about 50 m accuracy are ignored, and the matched position is smoothed.
- **Leader loses signal** (e.g. in a tunnel): alerts pause. If the leader is gone for more than 2 minutes, leadership passes to the next member (see 5).
- **Leadership handover:** the old trail stays in use until the new leader's trail is about 200 m long.

### Deleting old breadcrumbs

Memory is not the reason to delete: 20 km of trail is only about 1,300 points, roughly 40 KB. Deleting matters for **correctness**, because old points on loops and out-and-back roads cause wrong matches, and for **privacy**, because data nobody needs should not exist.

**Main rule: delete everything behind the rearmost member.**

```
prune point = earliest matched position of any member − safety buffer (about 500 m or 1 min of moving time)
```

The trail is therefore only as long as the convoy is spread out, normally a few hundred metres to a few km.

**Members not on the trail:**

| Member state | Keeps the trail from… |
| :--- | :--- |
| OK / Behind | their current matched position |
| Off route | the point where they left the trail, so they can find their way back |
| No signal | their last matched position, for up to about 30 min |
| Joining route, or left the ride | does not keep the trail |

**Hard limit:** the trail never exceeds about **20 km or 60 min** of the leader's moving time. If this limit removes the part a member is still on, that member becomes **Lost**, and in the later version gets "Navigate to leader". A member who is very far away, or whose phone died, can't keep hours of route alive.

**Keeping phones in step:**
- The **leader's phone decides** what is deleted. It broadcasts a short message, "trail starts at #1834", and every phone drops the earlier points.
- Late joiners receive only the current trail.
- If the leader's app crashes or restarts, it asks a member for the trail back, since every member has a copy.

**Other deletions:**
- **Leadership handover:** the old leader's trail is deleted once the new leader's trail is usable (about 200 m).
- **Ride end:** every trail is deleted on every phone. Nothing is stored on the server.
- **Plus ride history** is unaffected. It is the user's **own** recorded route, saved on their phone only if they turn it on, not the leader's breadcrumbs.

### Location data

- Positions are read with `CLLocationUpdate.liveUpdates` (iOS 17+). Background tracking uses `CLBackgroundActivitySession` with "While Using" permission, so "Always" permission is not needed (to verify in the prototype).
- **Adaptive send rate:** every 2–3 s or every 20–30 m, whichever comes first. Much less often when stopped.
- Positions go over the LiveKit data channel in unreliable mode, because only the newest position matters. Each update is about 40 bytes.
- The trail is sent piece by piece and simplified. Old points are deleted as described in "Deleting old breadcrumbs". A late joiner receives the current trail on joining.
- The map camera follows automatically and fits the leader plus all members, so nobody needs to zoom while driving. Alerts are spoken, so nobody needs to look at the map.
- Location is shared **only during an active ride** and only with that ride's members. Nothing is stored on the server; trails are deleted when the ride ends.
- Map provider: Apple MapKit in v0.3, behind an interface. MapLibre with self-hosted map data is an option later, for Android, the web dashboard and exact theme colours.
- Testing: GPX route playback in Xcode, plus recorded real drives (city, motorway, mountain roads) replayed after every change.

### Later: Navigate to leader

- A member in the **Lost** or **Off route** state gets a **"Navigate to leader"** button. It opens Apple Maps or Google Maps with the leader's **last recorded position** as the destination. This is a snapshot, not live tracking.
- When the button is used, the rest of the group gets a **spoken and visual notification**, along the lines of: *"Dani is navigating to the leader's last position. Consider stopping somewhere safe to let them catch up."*
- The leader can respond with one tap: **"Waiting at …"** shares the leader's current stop position. Dani's navigation can then be updated to that point.

---

## 4. Accounts

- **Sign up** with either:
  - Sign in with Apple, or
  - a unique **username** plus password.
- **Username vs display name:**
  - The **username** is unique, is what friends search for, and can't be changed often.
  - The **display name** is shown in rides and can be anything.
- **Later:** phone number with SMS verification, which also makes it easy to find friends from contacts (opt-in).
- **Account deletion** from Profile removes all personal data (required by Apple and GDPR).

## 5. Friends and rides

**Friends**
- Search by **exact username**, so people can't browse the user list.
- Friend requests:
  - The other user has to accept a request.
  - While a request is pending, another one can't be sent.
  - After a request is declined, the sender has to wait **7 days** before sending a new one.
  - After **3 declines**, the sender can't send that user any more requests.
- **Block and report** are available on any user.

**Rides**
- Only friends can be invited, either directly or with a short **invite code** (the code still needs the friendship).
- Group size limit: 6 on the free plan, 15 on Plus, 50 for club rides (see 9).
- The ride creator is the **leader**. The leader can:
  - invite and remove members,
  - transfer leadership,
  - end the ride.
- **If the leader leaves or disconnects for more than 2 minutes**, leadership passes to the member who joined earliest.
- Every member can:
  - mute themselves,
  - mute a single member, or change that member's volume.

---

## 6. Navigation

There is a bottom **tab bar**, with large targets that are easy to reach in a car mount:

| Home | Ride | Friends | Settings | Profile |
| :--- | :--- | :--- | :--- | :--- |
| Start a ride | Ride name, live status, member list (talking / listening / muted / behind) | Username search | Voice mode: push-to-talk / always on | Display name |
| Join with invite code | Voice / Map switch | Pending requests (accept / decline) | Microphone: Auto / phone mic / headset mic | Account details |
| Last 3 rides with **Restart** | Big talk button | Friends list with status | Duck music while talking | Subscription |
| While in a ride, Home shows the active ride | Leader: transfer leadership, remove member, end ride | Block / report | Fall-behind time gap and alert on/off | Log out |
| | Member: leave ride, mute others | | Theme (see 7), language (English, German) | Delete account |

**Driving safety:** no typing is needed during a ride. Every in-ride action is one tap. Text is large, and contrast is high.

---

## 7. Themes

The app is dark by default. Users can pick one of five dark palettes, and each palette maps onto the same roles, so every screen works with every theme.

| Theme | Background | Surface | Surface 2 / border | Accent |
| :--- | :--- | :--- | :--- | :--- |
| **Midnight** (default) | `#0B132B` | `#1C2541` | `#3A506B` | `#5BC0BE` |
| **Dusk** | `#1D356D` | `#52366F` | `#86396E` | `#C23E73` |
| **Mint** | `#000000` | `#222222` | `#169976` | `#1DCD9F` |
| **Ocean** | `#021526` | `#03346E` | `#6EACDA` | `#E2E2B6` |
| **Ember** | `#0C0C0C` | `#481E14` | `#9B3922` | `#F2613F` |

Status colours are the same in every theme, so the meaning never changes:
- talking = accent,
- fell behind = amber `#FFB800`,
- muted / error = red `#FF4D4F`.

Each theme is checked for text contrast (WCAG AA) before release.

---

## 8. Privacy and safety

- Location and voice are never stored after a ride (no recording).
- All voice traffic is encrypted.
- GDPR: data export, account deletion, and EU data hosting.
- First launch shows a short safety notice: set things up before driving; the driver should not handle the phone.

---

## 9. Monetization

**Decided:** a freemium subscription for individuals, plus a paid tier for clubs and events. Prices are placeholders.

### RoadComms Plus (individuals)

| | Free | Plus (€2.99 / month or €24.99 / year) |
| :--- | :---: | :---: |
| Ride size | up to 6 | up to 15 |
| Push-to-talk, always on, ducking | ✓ | ✓ |
| Map and fall-behind alerts | ✓ (30 s gap, fixed) | ✓ (custom gap 15 s – 2 min) |
| Themes | Midnight, Mint | all 5 |
| Ride stats and route history | – | ✓ |
| Voice minutes | fair-use monthly limit | unlimited (fair use) |

- Paid through Apple in-app purchase (StoreKit 2). Apple takes 15 % (Small Business Program).
- A Plus leader's ride gets the Plus ride size, so friends can join a large ride for free.

### RoadComms Clubs (car clubs, motorcycle clubs, tour organisers)

- **Club page:** members, upcoming club rides, and a join button.
- **Club rides** of up to 50 people. Several leaders ("marshals") can share the leader role: one at the front, one at the back.
- **Admins** manage members and plan rides.
- The club's colours are offered as a club theme.
- Price per club, e.g. €9.99 / month up to 50 members. Larger events are quoted individually.
- Club members don't need Plus for club rides.
- Billing: in-app purchase for small clubs. A web dashboard and invoicing for larger organisers come later.

**Not used:** ads (they distract drivers and interrupt voice), and a lifetime unlock (no ongoing income to cover server costs).

---

## 10. Technology (proposed, under discussion)

### What needs a server

| Job | Needs a server? | Why |
| :--- | :---: | :--- |
| Accounts, username search, friends, clubs | Yes | Shared data that has to live somewhere all users can reach |
| Ride invites, friend request notifications | Yes | Apple push notifications are sent from a server |
| Finding each other's phones to start a voice call (signalling) | Yes | Small, cheap traffic |
| Connecting phones on mobile networks (TURN relay) | Often | Mobile carriers often block direct phone-to-phone connections; a relay carries the audio |
| Carrying the voice itself | Optional | See the options below |
| Payments | Mostly no | StoreKit 2 verifies purchases on the phone; clubs need a server |

### Voice options

| Option | How it works | Good | Bad |
| :--- | :--- | :--- | :--- |
| **A. Central voice server (SFU)** | Each phone sends its voice once to a server, which forwards it to everyone | Works on any network, handles cell-tower changes, scales to 50 (clubs) | Server cost per minute |
| **B. Peer-to-peer mesh** | Each phone sends its voice directly to every other phone | Less server traffic, more private | Upload grows with the group; fine up to about 4–5 people. Still needs a TURN relay when carriers block direct links. Reconnecting while driving is harder |
| **C. Local radio** (Bluetooth / Wi-Fi Direct) | Phones talk without the internet | No server at all | Range of tens of metres; doesn't work between moving cars |
| **D. Hybrid** | Mesh for small rides, SFU for big rides or as fallback | Lowest cost | Two systems to build and test |

**Decided:**
- **First version: A**, a central voice server (self-hosted LiveKit). Club rides need it anyway.
- **Final goal: D**, hybrid. Small rides go peer-to-peer (plain WebRTC with our own signalling plus a coturn relay); large rides and fallback use the server.
- The app's voice code sits behind one interface (`VoiceTransport`) from day one, so peer-to-peer can be added without rewriting the app.
- Peer-to-peer is built only if measured server cost or a privacy need justifies it. On a flat-rate server, traffic is already paid for.
- Known difficulty: a ride that grows past the peer-to-peer limit has to move to the server while it is running.

Rough data use: voice at about 32 kbit/s is around 15 MB per hour per person, both ways, in a 6-person ride using an SFU.

### Stack

| Part | Choice |
| :--- | :--- |
| App | Swift, SwiftUI, AVAudioSession (routing, ducking), CoreLocation, MapKit |
| Voice | LiveKit server, self-hosted (WebRTC, Opus codec, built-in TURN relay). Each ride is a room; positions are sent over the same connection |
| Accounts, friends, clubs, ride history | Supabase, self-hosted (Postgres, auth incl. Sign in with Apple, realtime). A backend function issues ride tokens and sends push notifications directly to Apple |
| TLS / reverse proxy | Caddy (automatic Let's Encrypt certificates) |
| Payments | StoreKit 2 subscriptions |

Apple CloudKit was rejected for accounts: it is iOS-only, which would block the Android app and the club web dashboard.

### Hosting (fully self-hosted)

The goal is to pay as little as possible until there is a user base.

| Stage | Where | Cost |
| :--- | :--- | :--- |
| Development | Everything in Docker on a local machine (LiveKit dev mode) | €0 |
| Trial / beta | **Oracle Cloud free tier**: an Arm server in the EU region (Frankfurt) | €0 |
| Real users | **Hetzner**: an Arm server (CAX line, same processor type as Oracle) in Germany or Finland, roughly €5–10 / month (to verify) | low |
| Growth | LiveKit on its own server(s), the database separate | grows with use |

Costs that can't be avoided: the Apple Developer Program (US$99 / year) and a domain (about €10 / year).

**Oracle is temporary from day one.** Rules that keep the move to Hetzner to an evening's job:
1. **All setup lives in files:** `docker-compose.yml`, configs and a setup script, in a private repo. The `.env` secrets are stored securely, never in the repo. A fresh server is rebuilt by running the script.
2. **Domains only, never IP addresses**, in the app and in the configs. There are separate subdomains, e.g. `api.` and `voice.`, so moving the server needs only a DNS change and **no App Store update**.
3. **Same secrets on the new server:** the Supabase JWT secret and API keys, and the LiveKit API keys. Otherwise every user is logged out.
4. **Off-site nightly backups** of the Supabase database (including the `auth` schema) and stored files, kept outside Oracle. Oracle may reclaim idle free servers.
5. **A test restore** onto a fresh server, done once. This doubles as a rehearsal of the move.
6. **Firewall ports are written down:** 443, the TURN port, and the LiveKit UDP range. Oracle needs them opened in both its security lists and the server's `iptables`.

**Moving day:**
1. Lower the DNS cache time (TTL) a day before.
2. Start a short maintenance window at night; any active rides drop.
3. `pg_dump` the database on Oracle and `pg_restore` it on Hetzner, using the same or a newer Postgres version.
4. Copy the stored files.
5. Switch the DNS records to the new server.

Expected effort: 2–4 hours.

**The real cost of self-hosting is time:** updates, security patches, monitoring and backups, and a single server is a single point of failure. That is acceptable for the beta; it will be revisited when there are real users.

## 11. Roadmap

1. **v0.1 Voice prototype:** 2 phones, push-to-talk and always on, music playing, ducking, every audio route above. Tested in a real car and on a motorcycle with a helmet intercom.
2. **v0.2 Accounts and rides:** sign-up, friends, starting and joining rides, leader rules.
3. **v0.3 Map:** live positions, time-gap fall-behind detection, alerts, leader trail.
4. **v0.4 Polish and launch:** themes, settings, German translation, Plus subscription, App Store.
5. **v0.5 Clubs:** club pages, club rides up to 50, multiple marshals.
6. **Later:** Navigate to leader (with group notification), CarPlay, Android app, club web dashboard, peer-to-peer voice for small rides.

## 12. Decisions and open questions

**Decided**
- Name: **RoadComms**.
- Audience: car drivers and motorcyclists.
- Monetization: Plus subscription plus Clubs.
- Voice: a central server (self-hosted LiveKit) first; hybrid with peer-to-peer as the final goal.
- Backend: self-hosted Supabase.
- Hosting: Oracle Cloud free tier for the trial, then Hetzner.

**Open**
- Default mic mode for cars: decided by the v0.1 road-noise test.
- Confirm that LiveKit and Supabase run on Arm before setting up on Oracle.
- When to move to Hetzner: e.g. at public launch, or at a user or traffic threshold.
- Final prices for Plus and Clubs.
