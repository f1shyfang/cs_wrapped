# CS Wrapped

> **Your year in code, as a story you can swipe through.**
> A Spotify Wrapped clone for developers. Enter a GitHub username, add your LeetCode and Codeforces stats, and get an animated deck of slides you can export as a PNG. Built with Next.js 16, React 19, Tailwind 4 and Framer Motion.

[![Next.js](https://img.shields.io/badge/Next.js-16.1.1-black?style=flat-square)](https://nextjs.org)
[![React](https://img.shields.io/badge/React-19.2.3-61DAFB?style=flat-square)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square)](https://www.typescriptlang.org)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square)](https://tailwindcss.com)
[![Tests](https://img.shields.io/badge/Tests-none_configured-lightgrey?style=flat-square)](#testing)

---

## Demo & visual preview

<p align="center">
  <img src="docs/demo.gif" alt="Typing a GitHub username, LeetCode username and Codeforces handle into CS Wrapped, filling in personal stats, then scrolling the generated deck: intro card, contributions, language chart, top repositories, LeetCode, Codeforces and a summary card" width="100%">
  <br>
  <sub><b>▶ The whole flow on the public build: GitHub username, two competitive programming handles, a few personal stats, then the deck. Recorded at <code>900x563</code>, sped up 1.5x, no login used.</b></sub>
</p>

Data in the recording comes from `nealwu` on GitHub, `neal_wu` on LeetCode and `neal` on Codeforces. The commit total, hackathons and coffee counts are typed into the form, because the public build cannot read them from the public API.

---

## The vision

GitHub gives you a contribution graph and little else. It says nothing about the other half of a computer science student's year: LeetCode grinds, Codeforces rating, hackathons, all-nighters. Assembling that story by hand means screenshotting five dashboards and pasting them into a group chat.

CS Wrapped turns it into one deck:

1. **Zero setup.** Type a username, no account, no token, nothing stored on a server. LeetCode and Codeforces data come from their public APIs through this app's own route handlers.
2. **Story navigation.** Tap the sides, scroll, or use arrow keys. Slides animate in with spring transitions and a progress bar, like an Instagram story.
3. **Exportable.** The final card renders to a 2x PNG with `html-to-image`, so it is shareable without a screenshot tool.

There are two builds in this repo. They share the slide design and differ in where the GitHub data comes from.

---

## Architecture

```mermaid
flowchart TD
    subgraph Client ["Client / Next.js app router"]
        UI["Username input, custom stats form, slide deck"]
    end

    subgraph Core ["Next.js route handlers"]
        LC["/api/leetcode"]
        CF["/api/codeforces"]
        ST["/api/stats (OAuth build only)"]
    end

    subgraph External ["Public APIs"]
        GH["GitHub REST or GraphQL"]
        LEET["leetcode.com/graphql"]
        CFR["codeforces.com/api"]
    end

    subgraph Storage ["Browser only"]
        LS["localStorage: cs_wrapped_data, cs_wrapped_custom"]
    end

    UI -->|username| GH
    UI -->|username / handle| LC
    UI -->|username / handle| CF
    LC --> LEET
    CF --> CFR
    ST -->|"session token, Octokit GraphQL"| GH
    GH -->|"profile, repos, events"| UI
    UI --> LS
    LS -->|"rehydrate on load"| UI
```

The two variants:

| | `public-version/` | `frontend/` |
|---|---|---|
| GitHub auth | none, public REST API | GitHub OAuth via next-auth |
| Data source | `api.github.com/users/...` plus `/events` | Octokit GraphQL `contributionsCollection` |
| Private repos | no | yes, scope `repo` |
| Commit counts | push events from the last 300 events | real commit contributions for the calendar year |
| Persistence | `localStorage` | session JWT |
| Extra slides | LeetCode, Codeforces, editable custom stats | a productivity slide (busiest months and day) |

The GraphQL build asks for a single year window (`contributionsCollection(from: Jan 1, to: now)`), so its numbers cover the current calendar year rather than all time.

### Data the deck uses

| Slide | Source |
|---|---|
| Intro | GitHub profile: name, avatar, bio, followers, account age |
| Contributions | public build: custom stats form plus repo count. OAuth build: `contributionCalendar` with current and longest streaks |
| Languages | repo primary language counts, top 10, with a fallback color map |
| Repositories | top 5 by stars, total stars and forks, forks excluded |
| LeetCode | solved counts by difficulty, ranking |
| Codeforces | rating, max rating, contests, distinct accepted problems |
| Custom | hackathons, certifications, courses, Lyra conversations, coffee, all-nighters |
| Summary | generated title based on commit and rating thresholds, plus export |

---

## Getting started

Requires Node 20.9 or newer, which is the floor for Next.js 16. Each variant installs separately.

### Public version (no login)

```bash
cd public-version
npm install
npm run dev
```

Open http://localhost:3000, or use `npm run dev -- -p 3001` to run it beside the OAuth build.

### OAuth version

Create a GitHub OAuth app with callback `http://localhost:3000/api/auth/callback/github`, then add `frontend/.env.local`:

```
GITHUB_ID=your_client_id
GITHUB_SECRET=your_client_secret
NEXTAUTH_SECRET=any_random_string
NEXTAUTH_URL=http://localhost:3000
```

```bash
cd frontend
npm install
npm run dev
```

Both variants build with `npm run build` and lint with `npm run lint`.

### Where the numbers come from, honestly

The public build counts push events, not commits, because the Events API does not expose commit counts and only returns about 300 recent events. That is why the custom stats form asks for a real commit total. If accuracy matters more than simplicity, use the OAuth build.

---

## Testing

There is no test suite. Neither `package.json` defines a test script, and no test files exist. Checks available today are `npm run lint` and `npm run build` in each variant. The LeetCode endpoint scrapes a public GraphQL API that LeetCode does not document or support, so it can break without notice.

---

## Project layout

```
.
├── frontend/                 # OAuth build
│   ├── src/app/api/stats/    # session -> Octokit GraphQL
│   ├── src/app/api/auth/     # next-auth GitHub provider
│   └── src/components/slides/
└── public-version/           # no-login build
    ├── src/app/api/leetcode/ # LeetCode GraphQL proxy
    ├── src/app/api/codeforces/
    ├── src/lib/github-public.ts
    └── src/components/slides/
```

Slide components are duplicated between the two builds, not shared. A change to the design means editing both.
