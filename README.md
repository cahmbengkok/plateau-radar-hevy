# Plateau Radar for Hevy

Hevy Labs entry concept — **Insight + Utility + Data Visualization** categories.

## Problem
Hevy logs every set, but lifters still guess: *Which lift has actually stalled? Which muscle group am I neglecting? What is the smallest change next session?*

## Solution
Plateau Radar connects to Hevy with OAuth (**read-workout scope only**), pages through workout history, and computes:
- Estimated 1RM trend per exercise (Epley) → plateau detection (<1.5% movement over ≥3 sessions)
- Muscle-group volume balance
- A concrete next-session prescription (add back-off volume before adding weight)

## Prototype
Open `index.html` — demo data shaped like Hevy API `GET /v1/workouts` responses runs the full analysis in-browser. No build step.

## Live integration plan
1. Create OAuth app at https://developers.hevy.com/apps (name: Plateau Radar, scopes: `read-workout` only).
2. Authorize: `https://hevy.com/oauth/authorize?client_id=…&redirect_uri=…&state=…` (verify state).
3. Exchange code server-side at `https://hevy.com/api/token`; keep client secret server-side only; refresh tokens (access token ~1h).
4. Fetch `GET https://api.hevyapp.com/v1/workouts?page=N&pageSize=10` with `Authorization: Bearer …` until exhausted; cache per user.
5. Run the same `analyze()` logic from the prototype on real data.
6. Optional webhook on new workout → recompute radar (verify `Hevy-Signature` HMAC).

Judges can connect their own Hevy account (OAuth app works for up to 10 accounts pre-review). No Hevy Pro required for OAuth route; personal API key route is Pro-only and NOT used.

## Privacy
Read-only scope, no write access, analysis computed from workout history only, disconnect anytime in Hevy settings.

## Status
Local prototype done 21 Dec 2026. Remaining: create OAuth app in developer portal (bro approval), deploy live URL, test with real account, screenshots, intake form before **16 Jan 2027 23:59 PST / 17 Jan 2027 14:59 WIB**.
