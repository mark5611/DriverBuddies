# RoadComms

Group voice chat for people driving or riding together. Friends join a **ride**, talk to each other hands-free, and keep listening to their own music. A shared map warns the group when someone falls behind.

**Audience:** car drivers *and* motorcyclists. Motorcyclists are covered with helmet intercoms; see 2.

> Status: planning. iOS first (native Swift / SwiftUI). Android later as a separate app.

---

## 1. Core ideas

- **Rides are one-off sessions.** A ride is created for one drive and ends when the leader ends it, when everyone has left, or automatically after inactivity (see "Idle rides, pauses and resuming" in 5). Recent rides can be restarted with the same friends in one tap.
- **Music keeps playing.** Voice is mixed on top of the user's music app (Spotify, Apple Music, …). With optional **ducking**, the music volume is lowered while someone talks, instead of stopping.
- **Hands-free talking.** The mic is **always on, with voice detection**, so only speech is sent and silence is not transmitted. Nobody needs to touch the phone to talk. Each member can mute themselves with one tap. Push-to-talk is planned for later (see 13).
- **Nobody gets lost.** The map shows every member. Anyone who falls too far behind the leader (measured as a time gap) triggers an alert, and sees the leader's route so they can catch up.

---

## 2. Voice and audio routing

The app picks the best audio route automatically (**Auto**, the default). The user can override it in Settings.

| Connected device | What the app does | Trade-off |
| :--- | :--- | :--- |
| **Bluetooth with mic** (headset, car hands-free, helmet intercom) | **Phone mic mode (default for the Car profile):** music and voices play over high-quality Bluetooth A2DP, and the phone's own mic records. | Full music quality. The phone mic is farther away and picks up road noise. |
| | **Headset mic mode (HFP, default for the Motorcycle profile):** the device's own mic records. | Better voice pickup, but Bluetooth switches to call mode: music quality drops while the mic is in use, and switching takes about 0.5–1 s. |
| **Bluetooth without mic** (speaker, some car stereos) | Music and voices over A2DP, phone mic records. | No conflict. |
| **Wired** (AUX, USB, headphones) | Normal playback and recording. | No limitations. |
| **CarPlay** (later version) | Audio goes through CarPlay. Wired CarPlay uses USB; wireless CarPlay uses Bluetooth for pairing and Wi-Fi for audio. | A CarPlay screen needs a special entitlement from Apple, so it is not in v1. |

**Known risk: your music getting into the voice chat.** Echo cancellation removes only the audio the app plays itself (your friends' voices), not other apps' music. In phone mic mode, music from the car speakers can be picked up and sent to the group. Mitigations:
- Voice detection sends audio only while someone speaks, plus noise suppression. Music is a hard case, because voice detection can mistake singing for speech.
- Ducking lowers the music while someone talks.
- A one-tap self-mute.
- To be measured in a real car during the first prototype (v0.1). If the leak is too strong with always on, push-to-talk (see 13) becomes a higher priority.

**Motorcycles:**
- The phone is in a pocket or tank bag, and wind noise is extreme, so the phone mic can't be used. A helmet intercom (Bluetooth headset) means **headset mic mode (HFP)**, and music quality drops while the mic is open.
- Like cars, motorcycles use **always on with voice detection**, so the mic is open only while someone speaks.
- At first launch the user picks a profile, **Car** or **Motorcycle**, which sets the default microphone (phone mic or headset mic). It can be changed in Settings.

**Traffic law:** with always on, drivers never need to hold the phone to talk. The Terms of Use still include a disclaimer that the driver is responsible for following local traffic laws.

**Road and wind noise:** how much noise the phone mic and helmet mics pick up will be measured in the v0.1 test. That test decides the default mic mode for cars.

**Background:** voice and location must keep working with the screen locked or while another app (e.g. navigation) is in front. This needs the iOS background audio and location modes.

---

## 3. Map and fall-behind alerts

The **leader drives at the front** of the group, and the leader's route is the reference for everyone else. A leader who doesn't want to drive first passes the role to the member who does (see 5).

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
- **Who calculates it:** every phone calculates everyone's state itself, from the shared positions and the leader's trail. There is no server logic. Each phone plays its own alerts.
- **Dependency on the leader's phone:** the trail is recorded only by the leader's phone, and the leader's phone decides when old points are deleted. If the leader's phone drops out, alerts pause; every member keeps a copy of the trail, so it can be restored (see "Deleting old breadcrumbs").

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
- **Settings:** the time gap is a **ride setting chosen by the leader**, so every member gets the same alerts. It is 30 s by default; a Plus leader can set 15 s – 2 min. The minimum distance and the "lost" threshold are fixed at first. Each member can still turn alert *sounds* on or off for themselves.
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
- Location is shared **only during an active ride** and only with that ride's members. Live positions and trails pass through the server but are never stored there; trails are deleted from the phones when the ride ends.
- **One exception:** during a pause, the leader's **stop position** (one point, for the "Group waiting here" pin) is kept in the ride state on the server, because the leader's phone may be asleep. It is deleted when the pause ends, or at the latest when the ride ends.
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
- **Account recovery** (forgotten password) is not defined yet. See 13.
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
- Only friends can be invited, either directly or with a short **invite code** (the code still needs the friendship). The purpose of the invite code is not defined yet; see 13.
- Group size limit: 6 on the free plan, 15 on Plus, 50 for club rides (see 9).
- The ride creator is the **leader**, and the leader is the **front vehicle**: their route is what everyone follows and what the fall-behind alerts measure against. A creator who doesn't want to drive first passes the role to the member who does. The leader can:
  - invite and remove members,
  - transfer leadership,
  - set the fall-behind time gap for the ride,
  - end the ride.
- **If the leader leaves or disconnects for more than 2 minutes**, leadership passes to the member who joined earliest.
- Every member can:
  - mute themselves,
  - mute a single member, or change that member's volume.
- **The ride keeps the plan it started with.** If a Plus member creates the ride, it keeps Plus rules (size, settings) even if leadership later passes to a Free member. Club rides follow the club plan.

### Idle rides, pauses and resuming

A forgotten ride would keep sharing location and draining batteries, so inactive rides end automatically. Planned stops use a pause. There is **no monthly minutes limit**.

| | Free | Plus |
| :--- | :--- | :--- |
| Whose plan counts | the plan the ride **started** with (the creator's plan) | same |
| Idle warning | after 10 min with **no movement and no speech** from anyone | same |
| Countdown | 2 min, spoken and on screen; any speech or a tap keeps the ride going | same |
| Pause | **leader only**, **1 per ride**, up to 15 min | **leader only**, unlimited, each up to 3–4 h |
| Resume after auto-end | within **10 min** | within **60 min** |
| Hard backstop | 60 min without speech or confirmed movement ends the ride (outside a pause) | same |

**What counts as idle:**
- "No movement" must be **confirmed**: good-accuracy GPS showing no movement, or the phone's motion sensor (CoreMotion, processed on the phone) reporting no vehicle movement.
- With no GPS or poor accuracy (tunnels, parking garages) and no motion-sensor confirmation, the idle timer **freezes**. Unreliable data never ends a ride.
- Speech counts as activity, so a group chatting in a traffic jam is never ended.
- The countdown can be answered without touching the screen (by speaking), and by **any member** for the whole group.

**Pause:**
- Only the **leader** can start a pause. It is announced on every phone, spoken and on screen: *"Mark paused the ride. Voice and location are off."*
- During a pause, **voice and location are both off**. The leader's stop position stays visible as a fixed **"Group waiting here"** pin, so a member who is still catching up knows where to go.
- If someone is Behind, Lost or Off route, the leader is asked first: *"Dani is still behind. Pause anyway?"*
- **Any member can end the pause early**; otherwise it ends when its time runs out. Automatic leader handover is suspended during a pause.
- Announcements: *"Ride resumes in 1 minute"* and *"Ride resumed."*

**Resume after auto-end:** the ride ends with *"Ride ended due to inactivity. Tap to resume."* Within the grace period, **Resume** brings back the same ride: members, leader, settings and plan.

**How pause and resume work technically:**
- During a pause, iOS may suspend the app, because it is no longer using audio or location. That is expected.
- The ride's state lives **on the server** (Supabase): members, leader, settings, plan, pause state and pause end time. The voice room (LiveKit) closes when empty and is simply created again on resume. The leader's trail stays on the phones.
- The **pause timer runs on the server**, because the phones may be asleep. The server sends push notifications: "Ride resumes in 1 minute" and "Ride resumed. Tap to rejoin".
- The member who ends the pause wakes their own phone with the button. **Every other member taps the notification** to rejoin. iOS doesn't let a suspended app start the microphone by itself, so one tap per member is the reliable way. Everyone is stopped at that point.
- Ride notifications are marked **Time Sensitive**, so they get through Driving Focus and other Focus modes, if the user allows it.

> ⚠️ **If notifications from RoadComms are blocked**, the app can't tell a member that:
> - a pause has ended or the ride has resumed,
> - the ride is about to end due to inactivity,
> - someone has invited them to a ride, or sent a friend request.
>
> The member only rejoins when they open the app themselves, and may be left out of the conversation without knowing. The app explains this when it asks for notification permission, and shows a warning in the Ride screen and Settings while notifications are off.

---

## 6. Navigation

There is a bottom **tab bar**, with large targets that are easy to reach in a car mount:

| Home | Ride | Friends | Settings | Profile |
| :--- | :--- | :--- | :--- | :--- |
| Start a ride | Ride name, live status, member list (talking / listening / muted / behind) | Username search | Car / Motorcycle profile | Display name |
| Join with invite code | Voice / Map switch | Pending requests (accept / decline) | Notification status, with a warning while off | Account details |
| Last 3 rides with **Restart** | Big **mute** button (one tap) | Friends list with status | Microphone: Auto / phone mic / headset mic | Subscription (Plus) |
| While in a ride, Home shows the active ride | Leader: **pause**, transfer leadership, remove member, set fall-behind time gap, end ride | Block / report | Duck music while talking | **Clubs**: my clubs, club pages, create or join a club |
| After auto-end: **Resume** banner during the grace period | Member: leave ride, mute others, end a pause early | | Fall-behind alert sounds on/off | Log out |
| | Pause, idle-warning and resume states | | Theme (see 7), language (English, German) | Delete account |
| | Warning banner while notifications are off | | | |

**Driving safety:** no typing is needed during a ride. Every in-ride action is one tap. Text is large, and contrast is high. Talking is always hands-free (always on with voice detection).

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

- Voice is **never recorded**. Location is **never stored on the server**, except the leader's single stop point during a pause, which is deleted when the pause or the ride ends (see "Location data" in 3). The only route saved anywhere is Plus ride history, on the user's own phone and only if they turn it on.
- Voice traffic is encrypted between each phone and the voice server. The server itself could technically decrypt it, because that is how a central voice server works. End-to-end encryption (supported by LiveKit, at extra complexity) is planned for later (see 13). Until then, the privacy policy says exactly this.
- GDPR: data export, account deletion, and EU data hosting.
- First launch shows a short safety notice: set things up before driving; the driver should not handle the phone.

---

## 9. Monetization

**Decided:** a freemium subscription for individuals, plus a paid tier for clubs and events. Prices are placeholders.

### RoadComms Plus (individuals)

| | Free | Plus (€2.99 / month or €24.99 / year) |
| :--- | :---: | :---: |
| Ride size | up to 6 | up to 15 |
| Always-on voice with voice detection, ducking | ✓ | ✓ |
| Map and fall-behind alerts | ✓ (30 s gap, fixed) | ✓ (leader sets the gap, 15 s – 2 min) |
| Themes | Midnight, Mint | all 5 |
| Ride stats and route history | – | ✓ |
| Voice minutes | unlimited | unlimited |
| Pauses per ride (leader) | 1, up to 15 min | unlimited, each up to 3–4 h |
| Resume after auto-end | within 10 min | within 60 min |

- Paid through Apple in-app purchase (StoreKit 2). Apple takes 15 % (Small Business Program).
- A ride started by a Plus member keeps Plus rules for its whole length, so friends can join a large ride for free.
- **No usage limit.** A minutes limit would be the most annoying kind of restriction, and with flat-rate self-hosting, idle voice costs almost nothing. Forgotten rides are handled by the idle auto-end instead (see "Idle rides, pauses and resuming" in 5). The Terms keep the right to add fair-use rules later, if real usage requires it.

### RoadComms Clubs (car clubs, motorcycle clubs, tour organisers)

- **Club page:** members, upcoming club rides, and a join button.
- **Club rides** of up to 50 people. Several leaders ("marshals") can share the leader role: one at the front, one at the back.
- **Admins** manage members and plan rides.
- The club's colours are offered as a club theme.
- Price per club, e.g. €9.99 / month up to 50 members. Larger events are quoted individually.
- Club members don't need Plus for club rides.
- Billing: in-app purchase for small clubs. A web dashboard and invoicing for larger organisers come later.

**Not used in v1:** ads (they distract drivers, interrupt voice, and an ad network brings tracking), and a lifetime unlock (no ongoing income to cover server costs). Optional rewarded ads and sponsor cards are considered for later (see 13).

---

## 10. Technology

### What needs a server

| Job | Needs a server? | Why |
| :--- | :---: | :--- |
| Accounts, username search, friends, clubs | Yes | Shared data that has to live somewhere all users can reach |
| Ride invites, friend request notifications | Yes | Apple push notifications are sent from a server |
| Finding each other's phones to start a voice call (signalling) | Yes | Small, cheap traffic |
| Connecting phones on mobile networks (TURN relay) | Often | Mobile carriers often block direct phone-to-phone connections; a relay carries the audio |
| Carrying the voice itself | Optional | See the options below |
| Payments | Yes | The ride keeps the plan it started with, so the **server** must know a creator really has Plus (otherwise a modified app could claim it). The backend verifies subscriptions with Apple's App Store Server API and receives Apple's subscription notifications (renewals, cancellations, refunds). Clubs need the same |

### Voice options

| Option | How it works | Good | Bad |
| :--- | :--- | :--- | :--- |
| **A. Central voice server (SFU)** | Each phone sends its voice once to a server, which forwards it to everyone | Works on any network, handles cell-tower changes, scales to 50 (clubs) | All voice passes through our server: server load and traffic (included in a flat-rate VPS up to its limits); the server can technically decrypt voice without end-to-end encryption |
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
| Payments | StoreKit 2 subscriptions in the app; a backend function verifies them with the App Store Server API and stores each user's current plan |

Apple CloudKit was rejected for accounts: it is iOS-only, which would block the Android app and the club web dashboard.

### Hosting (fully self-hosted)

The goal is to pay as little as possible until there is a user base.

| Stage | Where | Cost |
| :--- | :--- | :--- |
| Development | Everything in Docker on a local machine (LiveKit dev mode) | €0 |
| v0.1 prototype, trial / beta | **Oracle Cloud free tier**: an Arm server in the EU region (Frankfurt). Needed from v0.1, because the test phone reaches it from the car | €0 |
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

1. **v0.1 Voice prototype:** 2 phones, always on with voice detection, music playing, ducking, every audio route above. Tested in a real car and on a motorcycle with a helmet intercom. Also tested:
   - how much music leaks into the chat with always on, and how well voice detection ignores it;
   - **iOS background behaviour:** how quickly iOS suspends the app when voice and location are paused (push notification delivery is tested in v0.2, once the paid account exists);
   - rejoining voice after a phone call interrupts the ride.
2. **v0.2 Accounts and rides:** sign-up, friends, starting and joining rides, leader rules.
3. **v0.3 Map:** live positions, time-gap fall-behind detection, alerts, leader trail.
4. **v0.4 Polish and launch:** themes, settings, German translation, Plus subscription, App Store.
5. **v0.5 Clubs:** club pages, club rides up to 50, multiple marshals.
6. **Later:** push-to-talk, Navigate to leader (with group notification), CarPlay, Android app, club web dashboard, peer-to-peer voice for small rides.

## 12. Decisions and open questions

**Decided**
- Name: **RoadComms**.
- Audience: car drivers and motorcyclists.
- Monetization: Plus subscription plus Clubs.
- Voice: a central server (self-hosted LiveKit) first; hybrid with peer-to-peer as the final goal.
- Backend: self-hosted Supabase.
- Hosting: Oracle Cloud free tier for the trial, then Hetzner.
- The leader is the front vehicle; the role can be passed on.
- The fall-behind time gap is a ride setting, chosen by the leader.
- v1 talking: always on with voice detection and one-tap mute; push-to-talk later.

**Open**
- Default mic mode for cars: decided by the v0.1 road-noise test.
- Confirm that LiveKit and Supabase run on Arm before setting up on Oracle (before v0.1).
- When to move to Hetzner: e.g. at public launch, or at a user or traffic threshold.
- Final prices for Plus and Clubs.

## 13. Up for later development

These parts are known but not defined yet. Each needs its own discussion before it is built.

**Accounts**
- **Account recovery:** with only a username and password, a forgotten password means a lost account. Options: require an email address (needs an email service), make Sign in with Apple the main sign-up path, or add the phone number with SMS.
- **Minimum age:** GDPR consent age is 16 in Germany and, as far as we know, 16 in Hungary.

- **GDPR data export:** promised in 8, but what it contains (account data, friends, club memberships, subscription status) and in which format (e.g. a JSON file) is not defined.

**Rides and leadership**
- **Invite code:** rides require friendship, and friends can already be invited directly, so the code's purpose is unclear. Options: drop it; use it as a quick way to send a friend request *and* join a ride in one step; or use it for joining club rides (see Clubs).
- **Leader reconnecting:** if the leader drops out for more than 2 minutes, leadership passes on automatically. Not decided: does the old leader get the role back on reconnecting, and how is back-and-forth switching avoided in long dead zones (mountains, long tunnels)?

**Clubs**
- **Talk rules for large rides:** 50 open mics are chaos. For example, only marshals' mics are open by default and everyone else is muted until they unmute, or talk permissions set by the leader. Push-to-talk (see Audio and device) would also help here.
- **Joining club rides:** rides currently require friendship with the leader. Club membership should be enough to join a club ride.
- **Front and back marshals in the time-gap model:** how a back marshal is used as a reference (e.g. alerts for anyone behind the back marshal).

**Audio and device**
- **Interruptions:** an incoming phone call (iOS interrupts the app's audio, so the app must reconnect afterwards), and spoken directions from navigation apps mixing with voice and music.
- **Overheating:** a phone on the dashboard in the sun, running GPS, screen and voice, may slow itself down. Possible measures: a low-power map mode, a dimmed screen.
- **End-to-end voice encryption** with LiveKit, so the server can't listen in.
- **Push-to-talk** (moved out of v1). The mic would only be open while a talk button is held. It reduces how much music and road noise reach the chat. Open points:
  - **Traffic law:** in Germany (§23 StVO) and, as far as we know, in Hungary, a driver may only use a mounted phone briefly. Holding an on-screen button to talk is most likely not allowed while driving, so drivers would need a **physical button**. The on-screen button would be for passengers and when stopped. The rules need confirming per country; this is not legal advice.
  - **Physical buttons:** iOS sends media buttons (play/pause) to the app currently playing audio. While music plays, that is usually the music app, so steering-wheel and headset buttons may not reach RoadComms. Dedicated Bluetooth push-to-talk remotes, which act like a small keyboard, avoid this. Needs a device test.
  - **Motorcycles:** a handlebar or helmet-intercom button.
  - **Apple's PushToTalk framework:** to evaluate; it is unknown whether it lets music keep playing.

**Plus features**
- **Ride stats and route history:** sold as a Plus feature, but not defined. Open: which stats (distance, duration, average and top speed, stops), how long history is kept on the phone, whether routes can be exported (e.g. as GPX), and whether stats are shared with the ride's members.

**Monetization extras (only once there is a user base)**
- **Rewarded ads:** the user chooses to watch an ad in exchange for a short Plus trial, e.g. "unlock all themes for 7 days" or "15 people for this ride". Only shown when no ride is active and the phone isn't moving. This works as a free trial of Plus and may increase subscriptions. Downsides to weigh:
  - an ad network (e.g. AdMob) brings Apple's tracking prompt, an EU consent banner, and data sent to the ad company;
  - ad income per user is small (cents per month).
- **Sponsor cards:** a small "Partner" card on the Home screen (helmet intercoms, Bluetooth accessories, car and motorbike shops), served from our own server with **no tracking**. It fits the audience and the privacy approach, but needs someone to find sponsors.

**Safety, moderation and legal**
- **Block / report handling:** who reviews reports, and on what evidence, since voice isn't recorded.
- **Legal documents:** privacy policy, terms of use (including the traffic-law disclaimer), and a German *Impressum* (legal notice).
- **Business setup:** a legal entity to receive App Store payouts and handle taxes, and VAT invoicing for clubs (Apple handles VAT only for in-app purchases).

**Product quality**
- **Crash reports and anonymous usage statistics** (self-hosted or Apple's built-in reports), also needed to tune the fall-behind thresholds.
- **Accessibility:** VoiceOver and larger text sizes.
- **Minimum iOS version:** the location API needs iOS 17. Decide whether older iPhones are supported.
- **Hungarian translation**, in addition to English and German.
- **Beta testing** through TestFlight: who tests, and how feedback is collected.

## 14. Design checklist per version

What has to be designed or decided **before** work on each version starts. v0.1 is a voice prototype with a throwaway debug screen, so it needs almost no UI design; the biggest batch comes before v0.2.

| Before | Area | What needs to be designed or decided |
| :--- | :--- | :--- |
| **v0.1** Voice prototype | Audio | How audio routes (phone mic / headset mic), ducking, voice detection and mute work together, and how the app reacts to route changes |
| | Architecture | The `VoiceTransport` interface, so peer-to-peer can be added later without a rewrite |
| | Testing | Test plan with pass criteria: music leaking into the chat, voice delay, headset-mic switch time, background suspension, rejoining after a phone call. Phone + Mac setup with recording and a simulated friend (see 15) |
| | Decision | Minimum iOS version (iOS 17 assumed; decides which APIs can be used) |
| | Setup | Oracle free server with LiveKit (the phone must reach it from the car), a small ride-token script, Xcode project and bundle ID, **free** Apple ID (see 15) |
| | Figma | None; a debug screen is enough |
| **v0.2** Accounts and rides | Data | Data model (users, friendships, rides, ride members, plans, pause state, clubs) and Supabase database access rules |
| | Logic | Ride lifecycle: created → active → idle warning → paused → ended → resumable. Includes leadership handover, the plan staying with the ride, and the server-side timers |
| | Notifications | Full list of push notifications and their wording |
| | Decisions (13) | Account recovery, minimum age, purpose of the invite code, leader reconnecting |
| | Figma | Sign up and sign in; "Start a ride" friend picker; receiving a ride invite; editing the profile; screens explaining the microphone, location and notification permissions; empty and no-connection states |
| | Accounts | Buy the paid Apple Developer Program (TestFlight, push notifications, Sign in with Apple) |
| | Testing | Push notification speed and reliability, incl. Driving Focus with Time Sensitive notifications |
| | Server | Domain, Supabase on the Oracle server, backups |
| | Legal | Privacy policy (likely needed for external TestFlight testers) |
| **v0.3** Map | Data | Message formats: positions, trail pieces, "trail starts at #…", state changes |
| | Figma | Map states: Off route, No signal (faded pin), Lost alert, Joining route; how the map camera moves |
| | Audio | List of spoken alert texts |
| | Testing | Plan for recorded test drives (city, motorway, mountain roads) |
| **v0.4** Polish and launch | Payments | Server-side subscription verification; StoreKit products; final prices |
| | Legal and business | Terms of use, privacy policy, *Impressum*; legal entity and taxes |
| | Figma | App icon and logo; App Store screenshots; contrast check of all themes (Dusk and Ocean especially) |
| | App Store | Privacy labels |
| | Product quality | German translation, Hungarian decision, accessibility, crash reporting, beta process |
| | Hosting | When to move from Oracle to Hetzner |
| **v0.5** Clubs | Decisions (13) | Talk rules for large rides, joining through club membership, front and back marshals |
| | Payments | Club billing (in-app purchase, later invoicing) |
| | Figma | Create a club, invite members, plan a club ride, admin screens (only the club page exists today) |
| **Later** | Features | Push-to-talk, Navigate to leader, ride stats and history, rewarded ads and sponsor cards, end-to-end encryption, CarPlay, Android, peer-to-peer voice |

## 15. Developer guide

Practical information for building and testing RoadComms. It is updated as the project moves on.

### Accounts and costs per stage

| Stage | Apple account | Server | Cost |
| :--- | :--- | :--- | :--- |
| **v0.1** Voice prototype | **Free Apple ID** in Xcode | Oracle Cloud free tier | €0 |
| **v0.2** onwards (friends testing) | **Paid Apple Developer Program**, US$99 / year | Oracle Cloud free tier | US$99 / year |
| Public launch | Paid account | Hetzner (roughly €5–10 / month, to verify) | + server |

A domain (about €10 / year) is needed once the server gets TLS certificates; a free subdomain service can stand in during v0.1.

### Building without the paid Apple account (v0.1)

A free Apple ID added in Xcode (Settings → Accounts) is enough to install the app on your own iPhone and run it on the Mac.

**Works with the free account:**
- installing on your own iPhone directly from Xcode (cable or Wi-Fi);
- the iOS Simulator, and running the app on an Apple Silicon Mac ("Designed for iPad");
- microphone, background audio, location, the motion sensor;
- in-app purchase testing with a local StoreKit configuration file in Xcode (no App Store connection needed).

**Does not work with the free account:**
- **push notifications** (pause/resume, invites and idle warnings on a suspended phone);
- **Sign in with Apple**;
- **TestFlight**, so friends can't install the app from a link;
- publishing on the App Store.

**Limits** (to double-check, Apple changes them occasionally):
- builds expire after **7 days** and must be reinstalled from Xcode;
- only a small number of devices and apps per free account.

None of the missing features are needed for v0.1, so the paid account is bought **right before v0.2**, when friends start testing through TestFlight. It is needed from then on regardless of push notifications: TestFlight, Sign in with Apple, in-app purchases and publishing all require it.

### v0.1 test setup: phone + Mac

| Device | Role | What it does |
| :--- | :--- | :--- |
| **iPhone** | Primary rider | Plays music, talks, uses the real audio routes (Bluetooth, phone mic, headset mic), ducking, voice detection, locked screen. Taken on real drives |
| **Mac** | The rest of the group | Listens to the phone; talks through a **developer-only push-to-talk button** (debug tool, not a product feature). Runs either the app (Simulator or "Designed for iPad" on Apple Silicon) or a LiveKit web test client in the browser |

- **Server:** the phone is on mobile data in the car, so it can't reach a LiveKit server running on the Mac. The **Oracle free server** is therefore set up before v0.1, not v0.2. Tunnels such as ngrok or Cloudflare Tunnel are a poor fit, because voice uses UDP. For a first quick test at home, both devices can use a local LiveKit on the Mac over Wi-Fi.
- **Recording on the Mac (testing only):** when testing alone in the car, the Mac records what it receives, to review afterwards: music leaking into the chat, voice quality at motorway speed, and when voice detection triggered. Real rides are never recorded.
- **Simulated friend:** the Mac plays a recorded voice clip into the room every few minutes. The driver hears whether the voice is understandable over music and whether ducking works, with no second person needed.
- **Headphones** on at least one device when both are in the same room, to avoid echo and feedback.
- **Map logic (v0.3):** the Simulator plays a GPX route as the second rider, while the phone drives for real or plays another GPX route.

**Not covered by this setup** (needs a second real phone or the paid account): two moving phones in real traffic, push notification delivery, TestFlight installs.

### Secrets

Real keys (LiveKit, Supabase, Apple) live only in `secrets/`, which is git-ignored; see `secrets/README.md`. Only `*.example` files with placeholder values are committed.
