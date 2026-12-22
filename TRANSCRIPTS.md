# AI coding-agent transcripts

This game was built in a single AI coding-agent session on 2026-12-23
(Asia/Shanghai). The session transcript is attached through make.fun's
submission flow, as the bounty requires ("The AI coding-agent transcripts
of the sessions that built it").

Summary of the session:

1. Pulled the live bounty board from make.fun's official API and ranked the
   free, unexpired bounties by reward, paid places, submission count and
   fit. The kart racer bounty was picked as the best match.
2. Read the full bounty brief: static desktop-browser game, keyboard and
   mouse, original and complete, screenshots showing a track, karts on a
   grid, pick-up items, a lap counter and a finish; deliverables are a
   public repo (or source bundle) with `main.ts`, the unchanged
   `vendor/makefun-game.ts` kit file, `game/`, and 3–4 screenshots.
3. Wrote the game as one self-contained `game/index.html` (no network
   requests, no external assets): spline circuit pre-rendered on canvas,
   arcade kart physics with drifting, 7 AI rivals, item crates, boost pads,
   oil slicks, shields, minimap, HUD and synthesized WebAudio sound.
4. Verified it headlessly in Chrome: syntax check, autopilot race
   simulation to the finish screen, and four real screenshots rendered
   from the game's own code (`?shot=grid|race|item|finish` demo modes).
5. Ran `node main.ts` locally to confirm `dossier.json` builds cleanly
   within the screenshot size caps.
