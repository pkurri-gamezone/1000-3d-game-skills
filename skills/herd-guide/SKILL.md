---
name: herd-guide
description: Build a 3D herd guide game — guide sheep home through rain. Use when asked for herd guide mechanics on Roblox, Three.js or Godot.
---

# Herd Guide

**Fantasy:** guide sheep home through rain. **Core verb:** circle, whistle and pen the herd. **Key entity:** sheep. **North-star metric:** sheep penned.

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

1. **[Prototype]** Build the smallest playable loop: player can circle, whistle and pen the herd around one sheep, with a visible sheep penned counter and a restart button. Prompt: "Using the herd-guide skill, do task 1 (prototype): Build the smallest playable loop: player can circle, whistle and pen the herd around one sheep, with a visible sheep penned counter and a restart button."
2. **[Prototype]** Add third-person camera with smooth follow, collision pull-in, and a toggle to first-person; test it against the sheep. Prompt: "Using the herd-guide skill, do task 2 (prototype): Add third-person camera with smooth follow, collision pull-in, and a toggle to first-person; test it against the sheep."
3. **[Prototype]** Create a greybox arena sized for 60 seconds of play that teaches circle, whistle and pen the herd without any text tutorial. Prompt: "Using the herd-guide skill, do task 3 (prototype): Create a greybox arena sized for 60 seconds of play that teaches circle, whistle and pen the herd without any text tutorial."
4. **[Core]** Implement the core state machine (menu, playing, paused, results) and persist best sheep penned locally. Prompt: "Using the herd-guide skill, do task 4 (core): Implement the core state machine (menu, playing, paused, results) and persist best sheep penned locally."
5. **[Core]** Add input for keyboard, gamepad and touch (virtual stick + one action button) mapped to circle, whistle and pen the herd. Prompt: "Using the herd-guide skill, do task 5 (core): Add input for keyboard, gamepad and touch (virtual stick + one action button) mapped to circle, whistle and pen the herd."
6. **[Core]** Design 5 difficulty tiers that scale spawn rate, speed and reward around the sheep; expose them in a config table. Prompt: "Using the herd-guide skill, do task 6 (core): Design 5 difficulty tiers that scale spawn rate, speed and reward around the sheep; expose them in a config table."
7. **[Core]** Add juice: squash-and-stretch, hit-stop, particles and a sound cue when the player interacts with the sheep. Prompt: "Using the herd-guide skill, do task 7 (core): Add juice: squash-and-stretch, hit-stop, particles and a sound cue when the player interacts with the sheep."
8. **[Core]** Build a HUD showing sheep penned, timer, combo/streak and a minimap or objective arrow. Prompt: "Using the herd-guide skill, do task 8 (core): Build a HUD showing sheep penned, timer, combo/streak and a minimap or objective arrow."
9. **[Systems]** Add an upgrade shop with 8 upgrades that change how you circle, whistle and pen the herd; price them against expected sheep penned earnings. Prompt: "Using the herd-guide skill, do task 9 (systems): Add an upgrade shop with 8 upgrades that change how you circle, whistle and pen the herd; price them against expected sheep penned earnings."
10. **[Systems]** Implement save/load with versioned schema, offline earnings capped at 8 hours, and corruption fallback. Prompt: "Using the herd-guide skill, do task 10 (systems): Implement save/load with versioned schema, offline earnings capped at 8 hours, and corruption fallback."
11. **[Systems]** Add daily quests (3 rotating) tied to sheep penned, with streak rewards and a claim animation. Prompt: "Using the herd-guide skill, do task 11 (systems): Add daily quests (3 rotating) tied to sheep penned, with streak rewards and a claim animation."
12. **[Systems]** Create a rarity system (Common to Mythic) for rewards from the sheep, with pity timer and reveal animation. Prompt: "Using the herd-guide skill, do task 12 (systems): Create a rarity system (Common to Mythic) for rewards from the sheep, with pity timer and reveal animation."
13. **[Content]** Author 10 hand-made levels/stages, each introducing one new twist on circle, whistle and pen the herd; order by measured completion rate. Prompt: "Using the herd-guide skill, do task 13 (content): Author 10 hand-made levels/stages, each introducing one new twist on circle, whistle and pen the herd; order by measured completion rate."
14. **[Content]** Add a procedural generator that remixes the sheep layout from a seed; same seed must reproduce the same level. Prompt: "Using the herd-guide skill, do task 14 (content): Add a procedural generator that remixes the sheep layout from a seed; same seed must reproduce the same level."
15. **[Content]** Design 6 cosmetic skins/themes with palette swaps only; no gameplay advantage, preview in a turntable. Prompt: "Using the herd-guide skill, do task 15 (content): Design 6 cosmetic skins/themes with palette swaps only; no gameplay advantage, preview in a turntable."
16. **[Multiplayer]** Add co-op for 2-4 players sharing sheep penned; handle join/leave mid-session without resetting progress. Prompt: "Using the herd-guide skill, do task 16 (multiplayer): Add co-op for 2-4 players sharing sheep penned; handle join/leave mid-session without resetting progress."
17. **[Multiplayer]** Add a leaderboard (friends + global) for sheep penned with anti-cheat sanity bounds on submitted scores. Prompt: "Using the herd-guide skill, do task 17 (multiplayer): Add a leaderboard (friends + global) for sheep penned with anti-cheat sanity bounds on submitted scores."
18. **[Multiplayer]** Implement emotes, nameplates and a ping system so players can coordinate around the sheep. Prompt: "Using the herd-guide skill, do task 18 (multiplayer): Implement emotes, nameplates and a ping system so players can coordinate around the sheep."
19. **[Polish]** Profile frame time on a low-end phone; cut draw calls via instancing for repeated sheep meshes, target 60fps. Prompt: "Using the herd-guide skill, do task 19 (polish): Profile frame time on a low-end phone; cut draw calls via instancing for repeated sheep meshes, target 60fps."
20. **[Polish]** Add accessibility: colorblind-safe palette, remappable controls, reduced-motion toggle, scalable HUD text. Prompt: "Using the herd-guide skill, do task 20 (polish): Add accessibility: colorblind-safe palette, remappable controls, reduced-motion toggle, scalable HUD text."
21. **[Polish]** Write an onboarding funnel: first 30 seconds teach circle, whistle and pen the herd, first reward within 60 seconds, skip always available. Prompt: "Using the herd-guide skill, do task 21 (polish): Write an onboarding funnel: first 30 seconds teach circle, whistle and pen the herd, first reward within 60 seconds, skip always available."
22. **[Live]** Add analytics events (start, first_reward, level_complete, churn_point) with no personal data; dashboard the funnel. Prompt: "Using the herd-guide skill, do task 22 (live): Add analytics events (start, first_reward, level_complete, churn_point) with no personal data; dashboard the funnel."
23. **[Live]** Design monetization that never blocks progress: cosmetics, 2x sheep penned boost with daily cap, remove-ads if applicable. Prompt: "Using the herd-guide skill, do task 23 (live): Design monetization that never blocks progress: cosmetics, 2x sheep penned boost with daily cap, remove-ads if applicable."
24. **[Live]** Create a 7-day event variant reskinning the sheep with a limited quest chain and a free completion reward. Prompt: "Using the herd-guide skill, do task 24 (live): Create a 7-day event variant reskinning the sheep with a limited quest chain and a free completion reward."
25. **[Ship]** Ship checklist: playtest with 5 strangers, fix top 3 confusion points, write store page copy around 'guide sheep home through rain', capture 3 screenshots and a 15s clip. Prompt: "Using the herd-guide skill, do task 25 (ship): Ship checklist: playtest with 5 strangers, fix top 3 confusion points, write store page copy around 'guide sheep home through rain', capture 3 screenshots and a 15s clip."
