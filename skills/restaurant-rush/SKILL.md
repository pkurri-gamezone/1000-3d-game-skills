---
name: restaurant-rush
description: Build a 3D restaurant rush game — serve a chaotic diner. Use when asked for restaurant rush mechanics on Roblox, Three.js or Godot.
---

# Restaurant Rush

**Fantasy:** serve a chaotic diner. **Core verb:** cook orders against the clock. **Key entity:** order ticket. **North-star metric:** customers served.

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

1. **[Prototype]** Build the smallest playable loop: player can cook orders against the clock around one order ticket, with a visible customers served counter and a restart button. Prompt: "Using the restaurant-rush skill, do task 1 (prototype): Build the smallest playable loop: player can cook orders against the clock around one order ticket, with a visible customers served counter and a restart button."
2. **[Prototype]** Add third-person camera with smooth follow, collision pull-in, and a toggle to first-person; test it against the order ticket. Prompt: "Using the restaurant-rush skill, do task 2 (prototype): Add third-person camera with smooth follow, collision pull-in, and a toggle to first-person; test it against the order ticket."
3. **[Prototype]** Create a greybox arena sized for 60 seconds of play that teaches cook orders against the clock without any text tutorial. Prompt: "Using the restaurant-rush skill, do task 3 (prototype): Create a greybox arena sized for 60 seconds of play that teaches cook orders against the clock without any text tutorial."
4. **[Core]** Implement the core state machine (menu, playing, paused, results) and persist best customers served locally. Prompt: "Using the restaurant-rush skill, do task 4 (core): Implement the core state machine (menu, playing, paused, results) and persist best customers served locally."
5. **[Core]** Add input for keyboard, gamepad and touch (virtual stick + one action button) mapped to cook orders against the clock. Prompt: "Using the restaurant-rush skill, do task 5 (core): Add input for keyboard, gamepad and touch (virtual stick + one action button) mapped to cook orders against the clock."
6. **[Core]** Design 5 difficulty tiers that scale spawn rate, speed and reward around the order ticket; expose them in a config table. Prompt: "Using the restaurant-rush skill, do task 6 (core): Design 5 difficulty tiers that scale spawn rate, speed and reward around the order ticket; expose them in a config table."
7. **[Core]** Add juice: squash-and-stretch, hit-stop, particles and a sound cue when the player interacts with the order ticket. Prompt: "Using the restaurant-rush skill, do task 7 (core): Add juice: squash-and-stretch, hit-stop, particles and a sound cue when the player interacts with the order ticket."
8. **[Core]** Build a HUD showing customers served, timer, combo/streak and a minimap or objective arrow. Prompt: "Using the restaurant-rush skill, do task 8 (core): Build a HUD showing customers served, timer, combo/streak and a minimap or objective arrow."
9. **[Systems]** Add an upgrade shop with 8 upgrades that change how you cook orders against the clock; price them against expected customers served earnings. Prompt: "Using the restaurant-rush skill, do task 9 (systems): Add an upgrade shop with 8 upgrades that change how you cook orders against the clock; price them against expected customers served earnings."
10. **[Systems]** Implement save/load with versioned schema, offline earnings capped at 8 hours, and corruption fallback. Prompt: "Using the restaurant-rush skill, do task 10 (systems): Implement save/load with versioned schema, offline earnings capped at 8 hours, and corruption fallback."
11. **[Systems]** Add daily quests (3 rotating) tied to customers served, with streak rewards and a claim animation. Prompt: "Using the restaurant-rush skill, do task 11 (systems): Add daily quests (3 rotating) tied to customers served, with streak rewards and a claim animation."
12. **[Systems]** Create a rarity system (Common to Mythic) for rewards from the order ticket, with pity timer and reveal animation. Prompt: "Using the restaurant-rush skill, do task 12 (systems): Create a rarity system (Common to Mythic) for rewards from the order ticket, with pity timer and reveal animation."
13. **[Content]** Author 10 hand-made levels/stages, each introducing one new twist on cook orders against the clock; order by measured completion rate. Prompt: "Using the restaurant-rush skill, do task 13 (content): Author 10 hand-made levels/stages, each introducing one new twist on cook orders against the clock; order by measured completion rate."
14. **[Content]** Add a procedural generator that remixes the order ticket layout from a seed; same seed must reproduce the same level. Prompt: "Using the restaurant-rush skill, do task 14 (content): Add a procedural generator that remixes the order ticket layout from a seed; same seed must reproduce the same level."
15. **[Content]** Design 6 cosmetic skins/themes with palette swaps only; no gameplay advantage, preview in a turntable. Prompt: "Using the restaurant-rush skill, do task 15 (content): Design 6 cosmetic skins/themes with palette swaps only; no gameplay advantage, preview in a turntable."
16. **[Multiplayer]** Add co-op for 2-4 players sharing customers served; handle join/leave mid-session without resetting progress. Prompt: "Using the restaurant-rush skill, do task 16 (multiplayer): Add co-op for 2-4 players sharing customers served; handle join/leave mid-session without resetting progress."
17. **[Multiplayer]** Add a leaderboard (friends + global) for customers served with anti-cheat sanity bounds on submitted scores. Prompt: "Using the restaurant-rush skill, do task 17 (multiplayer): Add a leaderboard (friends + global) for customers served with anti-cheat sanity bounds on submitted scores."
18. **[Multiplayer]** Implement emotes, nameplates and a ping system so players can coordinate around the order ticket. Prompt: "Using the restaurant-rush skill, do task 18 (multiplayer): Implement emotes, nameplates and a ping system so players can coordinate around the order ticket."
19. **[Polish]** Profile frame time on a low-end phone; cut draw calls via instancing for repeated order ticket meshes, target 60fps. Prompt: "Using the restaurant-rush skill, do task 19 (polish): Profile frame time on a low-end phone; cut draw calls via instancing for repeated order ticket meshes, target 60fps."
20. **[Polish]** Add accessibility: colorblind-safe palette, remappable controls, reduced-motion toggle, scalable HUD text. Prompt: "Using the restaurant-rush skill, do task 20 (polish): Add accessibility: colorblind-safe palette, remappable controls, reduced-motion toggle, scalable HUD text."
21. **[Polish]** Write an onboarding funnel: first 30 seconds teach cook orders against the clock, first reward within 60 seconds, skip always available. Prompt: "Using the restaurant-rush skill, do task 21 (polish): Write an onboarding funnel: first 30 seconds teach cook orders against the clock, first reward within 60 seconds, skip always available."
22. **[Live]** Add analytics events (start, first_reward, level_complete, churn_point) with no personal data; dashboard the funnel. Prompt: "Using the restaurant-rush skill, do task 22 (live): Add analytics events (start, first_reward, level_complete, churn_point) with no personal data; dashboard the funnel."
23. **[Live]** Design monetization that never blocks progress: cosmetics, 2x customers served boost with daily cap, remove-ads if applicable. Prompt: "Using the restaurant-rush skill, do task 23 (live): Design monetization that never blocks progress: cosmetics, 2x customers served boost with daily cap, remove-ads if applicable."
24. **[Live]** Create a 7-day event variant reskinning the order ticket with a limited quest chain and a free completion reward. Prompt: "Using the restaurant-rush skill, do task 24 (live): Create a 7-day event variant reskinning the order ticket with a limited quest chain and a free completion reward."
25. **[Ship]** Ship checklist: playtest with 5 strangers, fix top 3 confusion points, write store page copy around 'serve a chaotic diner', capture 3 screenshots and a 15s clip. Prompt: "Using the restaurant-rush skill, do task 25 (ship): Ship checklist: playtest with 5 strangers, fix top 3 confusion points, write store page copy around 'serve a chaotic diner', capture 3 screenshots and a 15s clip."
