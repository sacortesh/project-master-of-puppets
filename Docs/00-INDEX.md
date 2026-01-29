# Project Master of Puppets - Quick Reference Index

## What Is This Game?
**Genre**: Dynasty Warriors-style action + squad management
**Theme**: Post-apocalyptic puppet/construct warfare
**Core Loop**: Recruit enemy puppets → Train them (they learn from YOUR playstyle) → Deploy in missions → Repeat

## Documentation Map

| Doc | Purpose | When to Use |
|-----|---------|-------------|
| [01-PLANNING.md](./01-PLANNING.md) | Roadmap, phases, milestones | Weekly planning, scope checks |
| [02-TECHNICAL-REFERENCE.md](./02-TECHNICAL-REFERENCE.md) | Code patterns, Unity APIs, data structures | While coding |
| [puppet-war-game-guide.md](../puppet-war-game-guide.md) | Original braindump | Deep design reference |

---

## Game Pillars (Never Forget These)

1. **Puppets learn from YOU** - Track player actions, reward affinities post-mission
2. **Survival matters** - Puppets that live level up, dead puppets are gone
3. **Hub + Missions** - Not open world. Contained, scoped, manageable.
4. **Low-poly aesthetic** - Fast to make, runs on anything, fits the puppet theme

---

## Scope Boundaries

### MVP (Build This First)
- 1 hub scene
- 1 castle mission (replayable for testing)
- Player + 2-3 puppet squad
- Basic melee combat
- Playstyle tracking (stealth vs combat)
- Post-mission affinity rewards
- Simple training menu

### NOT MVP (Resist The Urge)
- 5 castles (do 1 first)
- Complex AI behaviors
- Multiple weapon types
- Off-screen missions
- Procedural anything
- Cosmetics
- Story cutscenes

---

## Key Design Decisions (Already Made)

| Decision | Choice | Why |
|----------|--------|-----|
| Engine | Unity LTS | Community, assets, C# |
| Art style | Low-poly flat shading | Fast, performant, fits theme |
| Patent safety | No nemesis system | Puppets learn from aggregate playstyle, not events |
| World structure | Hub + discrete missions | Scoped for solo dev |
| Progression | Survival count → Rank | Simple, clear, meaningful |

---

## Color Language

| Element | Colors | Meaning |
|---------|--------|---------|
| Player puppets | Blue, teal, cyan glow | Friendly |
| Enemy puppets | Red, orange, warm glow | Hostile |
| Environment | Gray, dark brown | Destroyed kingdom |
| Objectives/Items | Yellow, green | Interactive |

---

## Quick Links

**Learning**
- Brackeys (YouTube) - Unity basics
- CodeMonkey (YouTube) - Clean code patterns
- Unity Learn - Official tutorials

**Assets**
- Synty POLYGON packs - Low-poly characters/environments
- Kenney.nl - Free assets
- DOTween (free) - Animation/tweening

**Community**
- r/Unity3D
- Unity Discord
- r/gamedev
