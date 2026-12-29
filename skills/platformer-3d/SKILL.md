---
name: platformer-3d
description: Build a 3D 3d platformer game — leap across floating islands. Use when asked for 3d platformer mechanics on Roblox, Three.js or Godot.
---

# 3D Platformer

**Fantasy:** leap across floating islands. **Core verb:** jump, wall-run and collect. **Key entity:** floating island. **North-star metric:** stars collected.

## Engine notes
- **Roblox:** Luau, Rojo project layout, server-authoritative state, DataStore with session locking (ProfileStore pattern), leaderstats, RemoteEvents validated on server; never trust client amounts.
- **Three.js:** TypeScript + Vite, instanced meshes, fixed-timestep physics step, WebAudio cues, save to localStorage with version key; keep bundle under 2MB gzipped.
- **Godot:** GDScript, scenes per system, signals over polling, Resource-based config tables, export presets for Web + Android; use physics layers deliberately.

## Guardrails
- Original art/names only; no copyrighted characters or ripped assets.
- Server validates currency, scores and purchases; client only requests.
- Playtest the first 60 seconds before adding content.
- Stop before publishing/monetizing without owner approval.

## 25 build tasks

1. **[Prototype]** Build the smallest playable loop: player can jump, wall-run and collect around one floating island, with a visible stars collected counter and a restart button. Prompt: "Using the platformer-3d skill, do task 1 (prototype): Build the smallest playable loop: player can jump, wall-run and collect around one floating island, with a visible stars collected counter and a restart button."
2. **[Prototype]** Add third-person camera with smooth follow, collision pull-in, and a toggle to first-person; test it against the floating island. Prompt: "Using the platformer-3d skill, do task 2 (prototype): Add third-person camera with smooth follow, collision pull-in, and a toggle to first-person; test it against the floating island."
3. **[Prototype]** Create a greybox arena sized for 60 seconds of play that teaches jump, wall-run and collect without any text tutorial. Prompt: "Using the platformer-3d skill, do task 3 (prototype): Create a greybox arena sized for 60 seconds of play that teaches jump, wall-run and collect without any text tutorial."
4. **[Core]** Implement the core state machine (menu, playing, paused, results) and persist best stars collected locally. Prompt: "Using the platformer-3d skill, do task 4 (core): Implement the core state machine (menu, playing, paused, results) and persist best stars collected locally."
5. **[Core]** Add input for keyboard, gamepad and touch (virtual stick + one action button) mapped to jump, wall-run and collect. Prompt: "Using the platformer-3d skill, do task 5 (core): Add input for keyboard, gamepad and touch (virtual stick + one action button) mapped to jump, wall-run and collect."
6. **[Core]** Design 5 difficulty tiers that scale spawn rate, speed and reward around the floating island; expose them in a config table. Prompt: "Using the platformer-3d skill, do task 6 (core): Design 5 difficulty tiers that scale spawn rate, speed and reward around the floating island; expose them in a config table."
7. **[Core]** Add juice: squash-and-stretch, hit-stop, particles and a sound cue when the player interacts with the floating island. Prompt: "Using the platformer-3d skill, do task 7 (core): Add juice: squash-and-stretch, hit-stop, particles and a sound cue when the player interacts with the floating island."
8. **[Core]** Build a HUD showing stars collected, timer, combo/streak and a minimap or objective arrow. Prompt: "Using the platformer-3d skill, do task 8 (core): Build a HUD showing stars collected, timer, combo/streak and a minimap or objective arrow."
9. **[Systems]** Add an upgrade shop with 8 upgrades that change how you jump, wall-run and collect; price them against expected stars collected earnings. Prompt: "Using the platformer-3d skill, do task 9 (systems): Add an upgrade shop with 8 upgrades that change how you jump, wall-run and collect; price them against expected stars collected earnings."
10. **[Systems]** Implement save/load with versioned schema, offline earnings capped at 8 hours, and corruption fallback. Prompt: "Using the platformer-3d skill, do task 10 (systems): Implement save/load with versioned schema, offline earnings capped at 8 hours, and corruption fallback."
11. **[Systems]** Add daily quests (3 rotating) tied to stars collected, with streak rewards and a claim animation. Prompt: "Using the platformer-3d skill, do task 11 (systems): Add daily quests (3 rotating) tied to stars collected, with streak rewards and a claim animation."
12. **[Systems]** Create a rarity system (Common to Mythic) for rewards from the floating island, with pity timer and reveal animation. Prompt: "Using the platformer-3d skill, do task 12 (systems): Create a rarity system (Common to Mythic) for rewards from the floating island, with pity timer and reveal animation."
13. **[Content]** Author 10 hand-made levels/stages, each introducing one new twist on jump, wall-run and collect; order by measured completion rate. Prompt: "Using the platformer-3d skill, do task 13 (content): Author 10 hand-made levels/stages, each introducing one new twist on jump, wall-run and collect; order by measured completion rate."
14. **[Content]** Add a procedural generator that remixes the floating island layout from a seed; same seed must reproduce the same level. Prompt: "Using the platformer-3d skill, do task 14 (content): Add a procedural generator that remixes the floating island layout from a seed; same seed must reproduce the same level."
15. **[Content]** Design 6 cosmetic skins/themes with palette swaps only; no gameplay advantage, preview in a turntable. Prompt: "Using the platformer-3d skill, do task 15 (content): Design 6 cosmetic skins/themes with palette swaps only; no gameplay advantage, preview in a turntable."
16. **[Multiplayer]** Add co-op for 2-4 players sharing stars collected; handle join/leave mid-session without resetting progress. Prompt: "Using the platformer-3d skill, do task 16 (multiplayer): Add co-op for 2-4 players sharing stars collected; handle join/leave mid-session without resetting progress."
17. **[Multiplayer]** Add a leaderboard (friends + global) for stars collected with anti-cheat sanity bounds on submitted scores. Prompt: "Using the platformer-3d skill, do task 17 (multiplayer): Add a leaderboard (friends + global) for stars collected with anti-cheat sanity bounds on submitted scores."
18. **[Multiplayer]** Implement emotes, nameplates and a ping system so players can coordinate around the floating island. Prompt: "Using the platformer-3d skill, do task 18 (multiplayer): Implement emotes, nameplates and a ping system so players can coordinate around the floating island."
19. **[Polish]** Profile frame time on a low-end phone; cut draw calls via instancing for repeated floating island meshes, target 60fps. Prompt: "Using the platformer-3d skill, do task 19 (polish): Profile frame time on a low-end phone; cut draw calls via instancing for repeated floating island meshes, target 60fps."
20. **[Polish]** Add accessibility: colorblind-safe palette, remappable controls, reduced-motion toggle, scalable HUD text. Prompt: "Using the platformer-3d skill, do task 20 (polish): Add accessibility: colorblind-safe palette, remappable controls, reduced-motion toggle, scalable HUD text."
21. **[Polish]** Write an onboarding funnel: first 30 seconds teach jump, wall-run and collect, first reward within 60 seconds, skip always available. Prompt: "Using the platformer-3d skill, do task 21 (polish): Write an onboarding funnel: first 30 seconds teach jump, wall-run and collect, first reward within 60 seconds, skip always available."
22. **[Live]** Add analytics events (start, first_reward, level_complete, churn_point) with no personal data; dashboard the funnel. Prompt: "Using the platformer-3d skill, do task 22 (live): Add analytics events (start, first_reward, level_complete, churn_point) with no personal data; dashboard the funnel."
23. **[Live]** Design monetization that never blocks progress: cosmetics, 2x stars collected boost with daily cap, remove-ads if applicable. Prompt: "Using the platformer-3d skill, do task 23 (live): Design monetization that never blocks progress: cosmetics, 2x stars collected boost with daily cap, remove-ads if applicable."
24. **[Live]** Create a 7-day event variant reskinning the floating island with a limited quest chain and a free completion reward. Prompt: "Using the platformer-3d skill, do task 24 (live): Create a 7-day event variant reskinning the floating island with a limited quest chain and a free completion reward."
25. **[Ship]** Ship checklist: playtest with 5 strangers, fix top 3 confusion points, write store page copy around 'leap across floating islands', capture 3 screenshots and a 15s clip. Prompt: "Using the platformer-3d skill, do task 25 (ship): Ship checklist: playtest with 5 strangers, fix top 3 confusion points, write store page copy around 'leap across floating islands', capture 3 screenshots and a 15s clip."
