# instruction.md

## Time Heist – Browser Based Strategy Game

---

## 1. Project Overview

Time Heist is a browser based online strategy game where players take on the role of artifact thieves. The player travels across 4 historical eras, steals artifacts, and completes puzzle missions. Every artifact stolen changes something in the timeline. The goal is to collect artifacts, earn points, and climb the leaderboard before other players do.

The scope covers user login, a working dashboard, 4 era missions with puzzle gameplay, artifact inventory, and a leaderboard. That is the full scope for v1.

**Target Audience:** Casual strategy gamers and puzzle fans, aged 14 and above.

**Platform:** Browser based. Desktop first. Chrome and Firefox support minimum. No mobile version in this build.

---

## 2. Game Concept

### 2.1 Story Setup

In the year 3025, a criminal gang called The Rift Syndicate found a way to move through time and steal artifacts from history. Players join the Time Preservation Agency and travel to different eras to recover those stolen artifacts and fix the timeline.

### 2.2 Core Game Loop

```
Land on Dashboard → Pick an Era → Start Mission → Solve Puzzle → Steal Artifact → See Timeline Impact → Earn Points → Repeat with next Era → Check Leaderboard
```

---

## 3. Historical Eras

| Era | Name |
|---|---|
| Era 1 | Ancient Egypt |
| Era 2 | Medieval Kingdom |
| Era 3 | Wild West Frontier |
| Era 4 | Cyber Future |

Each era has one mission. Each mission has one puzzle. Each puzzle has one artifact to steal at the end.

---

## 4. Gameplay

### 4.1 Mission Flow

1. Player picks an era from the Dashboard.
2. Mission briefing screen loads with a short description of what was stolen and why it matters.
3. Player solves a puzzle (see 4.2).
4. On puzzle completion the artifact is stolen and added to inventory.
5. A short timeline impact message shows on screen.
6. Points are added to the player score.
7. Mission is marked complete on the Dashboard.

### 4.2 Puzzle Types

Each era uses a simple drag and drop puzzle or a multiple choice clue puzzle. The puzzle content is era themed.

| Era | Puzzle Description |
|---|---|
| Egypt | Decoding a hieroglyph sequence |
| Medieval | Picking the right key from a set to unlock a vault |
| Wild West | Matching a wanted poster clue |
| Cyber Future | Cracking a 4 digit number pattern |

All puzzles are completable in under 2 minutes. No timer pressure for v1.

### 4.3 Timeline Impact

After each artifact is stolen a small message appears on screen describing what changed. Text only for v1. No visual world changes needed.

Hardcoded messages:

- Stole the Egyptian Ankh. Pyramid construction records wiped from history.
- Stole the Medieval Crown. Three kingdoms merged into one under false rule.
- Stole the Gold Revolver. The Wild West peace treaty was never signed.
- Stole the Neural Chip. Future AI development set back by 50 years.

---

## 5. Player Progression

- 50 XP earned per completed mission.
- Total score shown on profile and leaderboard.
- Artifacts collected shown in inventory.
- All 4 eras start locked. Era 1 unlocks on registration. Each completed mission unlocks the next era.
- No level system needed for v1. Just XP count and artifact count.

---

## 6. Website Pages

| Page | Name |
|---|---|
| Page 1 | Homepage |
| Page 2 | Login |
| Page 3 | Register |
| Page 4 | Dashboard |
| Page 5 | Mission Screen (reused for all 4 eras, content changes per era) |
| Page 6 | Artifact Inventory |
| Page 7 | Leaderboard |
| Page 8 | Player Profile |

**Total: 8 pages**

---

## 7. Page Specifications

### 7.1 Homepage

- Background colour `#0A0A1A`
- Title: TIME HEIST, 64pt bold, gold `#F0C040`, centered
- Subtitle: *Steal from history. Change the future.*, 24pt, white, centered
- Login button: 180×55px, dark red `#8B0000`, white text 20pt
- Register button: 180×55px, dark grey `#2A2A2A`, white text 20pt
- Both buttons centered, Register below Login

### 7.2 Login Page

- Background `#0A0A1A`
- Form: email field, password field, submit button
- Submit button: 180×50px, dark red `#8B0000`, white text LOGIN 18pt
- Link below: *No account? Register here*

### 7.3 Register Page

- Background `#0A0A1A`
- Form: username field, email field, password field, confirm password field, submit button
- Submit button: 180×50px, dark red `#8B0000`, white text REGISTER 18pt
- Link below: *Already have an account? Login here*

### 7.4 Dashboard

- Background `#0D0D20`
- Top bar: player username left, XP count right, 18pt white
- 4 era cards in a 2×2 grid, centered
- Each card: 280×180px, era name 22pt bold gold, status text below (AVAILABLE or LOCKED), dark border
- Completed eras show a gold check icon top right of card
- Click on available era goes to Mission Screen for that era

### 7.5 Mission Screen

Background changes per era:

| Era | Background |
|---|---|
| Era 1 Egypt | `#1A0F00` with sand texture overlay |
| Era 2 Medieval | `#0A0A0A` dark stone |
| Era 3 Wild West | `#1A1000` dusty brown |
| Era 4 Cyber Future | `#000D1A` neon blue tint |

- Top: Era name 32pt bold gold
- Below: Mission briefing text 16pt white, max 4 lines
- Below that: Puzzle area (see Section 4.2)
- On puzzle complete: ARTIFACT STOLEN banner 36pt bold gold center screen, shown 2 seconds
- Then: timeline impact text 18pt white, shown 3 seconds
- Then: return to Dashboard button 180×50px dark red

### 7.6 Artifact Inventory

- Background `#0D0D20`
- Grid of collected artifacts, 4 columns
- Each artifact card: 160×160px, artifact image (icon), name below 16pt white, era label 14pt gold
- Uncollected artifact slots shown as dark locked card with question mark

### 7.7 Leaderboard

- Background `#0D0D20`
- Title: LEADERBOARD 36pt bold gold centered
- Table: Rank, Username, Artifacts Collected, Total XP
- Top 10 players shown
- Current player row highlighted in dark red
- Updated on page load

### 7.8 Player Profile

- Background `#0D0D20`
- Username 28pt bold white
- Email 16pt grey
- XP total 20pt gold
- Artifacts collected count 20pt white
- List of completed missions with era name and completion date

---

## 8. UI Colour Palette

| Use | Hex |
|---|---|
| Background dark | `#0A0A1A` |
| Background mid | `#0D0D20` |
| Gold text | `#F0C040` |
| Dark red buttons | `#8B0000` |
| White text | `#FFFFFF` |
| Grey text | `#AAAAAA` |
| Card border | `#2A2A3A` |
| Locked card | `#111120` |

---

## 9. Technical Specifications

- **Frontend:** HTML5, CSS3, vanilla JavaScript. No frameworks required.
- **Backend:** Node.js with Express OR PHP, dev can choose what they are faster with.
- **Database:** SQLite or MySQL.
- **Authentication:** Session based login, bcrypt password hashing.
- **Hosting:** Localhost is fine for dev/testing. No deployment needed for submission.
- **Browser support:** Chrome and Firefox latest version.
- **Resolution:** 1280×720 minimum, 1920×1080 works fine.
- No mobile responsive needed for this build.

---

## 10. Database Tables

### Table: users

| Column | Type |
|---|---|
| id | int, primary key |
| username | varchar 50 |
| email | varchar 100 |
| password_hash | varchar 255 |
| xp | int, default 0 |
| created_at | timestamp |

### Table: progress

| Column | Type |
|---|---|
| id | int, primary key |
| user_id | int, foreign key |
| era_id | int, 1 to 4 |
| completed | boolean, default false |
| artifact_collected | boolean, default false |
| completed_at | timestamp |

### Table: leaderboard

| Column | Type |
|---|---|
| id | int, primary key |
| user_id | int, foreign key |
| username | varchar 50 |
| xp | int |
| artifacts | int |
| last_updated | timestamp |

---

## 11. Session Variables

| Variable | Type | Default |
|---|---|---|
| currentUser | string | null |
| currentEra | int | null |
| sessionActive | bool | false |
| artifactsCollected | int | 0 |
| totalXP | int | 0 |

---

## 12. Deliverables

| # | Item |
|---|---|
| 1 | Full source code in a ZIP file |
| 2 | README.md with setup steps, how to run locally, and login test credentials |
| 3 | Database schema file (.sql) |
| 4 | All 8 pages working and linked correctly |
| 5 | 4 missions working end to end (puzzle to artifact to dashboard update) |
| 6 | Leaderboard updating after mission complete |
| 7 | Login and register working with session persistence |

---

## 13. Folder Structure

```
time-heist/
    index.html
    login.html
    register.html
    dashboard.html
    mission.html
    inventory.html
    leaderboard.html
    profile.html
    css/
        style.css
        dashboard.css
        mission.css
    js/
        auth.js
        mission.js
        leaderboard.js
        inventory.js
    assets/
        artifacts/
            egypt_artifact.png
            medieval_artifact.png
            wildwest_artifact.png
            cyber_artifact.png
        icons/
            check.png
            lock.png
    backend/
        server.js (or index.php)
        db.js
        routes/
            auth.js
            game.js
            leaderboard.js
    database/
        schema.sql
    README.md
```

---

## 14. Out of Scope

- Mobile responsive layout
- Real time multiplayer
- Sound effects or music
- Animations beyond basic CSS transitions
- Admin panel
- Password reset by email
- Social login (Google, Apple etc)
- Payment or monetization
- Deployment to live server
- Character selection or customization

---

## 15. Quality Checklist

Before submitting, confirm all of the following:

- [ ] All 8 pages load without errors in Chrome and Firefox
- [ ] Register creates a new user and saves to database
- [ ] Login works and session stays active on page refresh
- [ ] Dashboard shows correct era lock and unlock status per user
- [ ] All 4 missions complete end to end without breaking
- [ ] Artifact added to inventory after mission complete
- [ ] XP updates correctly after each mission
- [ ] Leaderboard shows top 10 and highlights current user
- [ ] Profile shows correct XP and artifact count
- [ ] No console errors on any page
- [ ] README has working setup instructions that a new person can follow
- [ ] Database schema file is included and runs without errors
- [ ] All puzzle interactions work with mouse only
