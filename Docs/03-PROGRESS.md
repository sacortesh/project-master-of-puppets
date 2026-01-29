# Project Master of Puppets - Progress & Next Steps

Your journey log. Check things off. Celebrate wins. Find your next step when lost.

---

## Current Phase: [x] Getting Started

**Last updated**: 2026-01-28

---

## Phase 0: Setup & First Contact

### Wins
- [x] Unity Hub installed
- [x] Unity LTS installed
- [x] Project created (3D URP template)
- [x] Editor opened without crashing
- [ ] Git repo initialized
- [ ] First commit pushed to GitHub

### First Steps in Editor
- [ ] Looked around the interface (Hierarchy, Scene, Game, Inspector, Project panels)
- [ ] Created a cube (GameObject > 3D Object > Cube)
- [ ] Moved the cube with the Move tool (W key)
- [ ] Rotated the cube with the Rotate tool (E key)
- [ ] Pressed Play and saw the cube just sitting there
- [ ] Created `Assets/Scripts` folder
- [ ] Created first script and attached it to the cube

**Celebration**: You have a Unity project. It exists. That's more than most people who "want to make a game."

### If stuck, try:
- YouTube: "Unity interface tutorial 2024" (5 min overview)
- Just click around. Break things. You can always Ctrl+Z.

---

## Phase 1: Player Moves & Hits Things

### Wins
- [ ] Player GameObject exists
- [ ] Player moves with WASD
- [ ] Camera follows player (or is child of player)
- [ ] Player can "attack" (press button, something happens)
- [ ] Enemy GameObject exists
- [ ] Enemy has Health script
- [ ] Enemy takes damage when attacked
- [ ] Enemy dies (disappears or ragdolls)
- [ ] Can kill 5 enemies in a row

**Celebration**: You made a game. It's ugly. It's basic. But you made something INTERACTIVE. Most tutorial-followers never get here with their own code.

### If stuck, try:
| Problem | Try This |
|---------|----------|
| Player won't move | Check if script is attached. Check Console for errors (red text). |
| Movement feels weird | Adjust `moveSpeed` in Inspector. Try values 3-10. |
| Attack does nothing | Add `Debug.Log("Attack!")` in attack function. Does it print? |
| Can't hit enemies | Check LayerMask. Is enemy on "Enemy" layer? |
| Enemy won't die | Check Health script. Is `TakeDamage()` being called? |

### Next step ideas:
1. Make enemy health visible (UI or scale shrinking)
2. Add attack cooldown so you can't spam
3. Add a second enemy type (just duplicate and change color)
4. Make enemies walk toward you (NavMeshAgent)

---

## Phase 2: Squad Follows You

### Wins
- [ ] NavMesh baked on floor (Window > AI > Navigation)
- [ ] Puppet prefab created
- [ ] Puppet has NavMeshAgent component
- [ ] Puppet follows player around
- [ ] Puppet stops at comfortable distance (not inside you)
- [ ] Puppet detects nearby enemies
- [ ] Puppet attacks enemies
- [ ] Puppet can die
- [ ] 2 puppets follow you simultaneously

**Celebration**: You have a SQUAD. They follow you. They fight for you. This is the core of your game working.

### If stuck, try:
| Problem | Try This |
|---------|----------|
| Puppet doesn't move | Is NavMesh baked? (blue overlay in Scene view) |
| Puppet vibrates/jitters | Increase stopping distance on NavMeshAgent |
| Puppet ignores enemies | Check detection range. Check enemy layer. Add Debug.DrawWireSphere to visualize. |
| Puppets bunch up | Add small random offset to follow position |

### Next step ideas:
1. Different puppet colors
2. Puppet health bars floating above them
3. Command system (press key to make puppets hold position)
4. Death effect (particle burst, ragdoll, fade out)

---

## Phase 3: The Game Watches You

### Wins
- [ ] MissionStats script exists
- [ ] Kills are being counted (check with Debug.Log)
- [ ] Different kill types tracked (stealth vs melee)
- [ ] End-of-mission summary shows stats
- [ ] Stats reset when mission starts

**Celebration**: Your game has MEMORY. It knows how you play. This is the foundation of your unique mechanic.

### If stuck, try:
| Problem | Try This |
|---------|----------|
| Stats not incrementing | Is MissionStats.Instance set? Check Awake(). |
| Can't tell kill types apart | Start simple: all kills are "melee". Add types later. |
| Stats persist wrongly | Make sure ResetStats() called on mission start |

### Next step ideas:
1. UI showing live kill count during mission
2. Different ways to kill (backstab = stealth, frontal = melee)
3. Track other actions (damage taken, abilities used)

---

## Phase 4: Two Places To Be

### Wins
- [ ] Hub scene created
- [ ] Mission scene created
- [ ] Button in Hub loads Mission
- [ ] Button/trigger in Mission returns to Hub
- [ ] Game doesn't crash on scene transition
- [ ] Some data survives the transition (even just a number)
- [ ] Puppet roster persists between scenes

**Celebration**: You have a GAME LOOP. Hub > Mission > Hub. This is a real game structure.

### If stuck, try:
| Problem | Try This |
|---------|----------|
| Scene won't load | Is scene added to Build Settings? (File > Build Settings, drag scene in) |
| Data lost on load | Use DontDestroyOnLoad on GameManager, or save to PlayerPrefs/file |
| Errors on scene load | Something references an object that doesn't exist in new scene. Check Console. |

### Next step ideas:
1. Show mission results screen before returning to Hub
2. Puppet selection screen before mission
3. Simple hub environment (just a room with buttons is fine)

---

## Phase 5: Puppets Level Up

### Wins
- [ ] PuppetData ScriptableObject created
- [ ] At least one puppet asset created (Right-click > Create > Game > Puppet Data)
- [ ] Puppet survival count increments after mission
- [ ] Puppet affinity increases based on playstyle
- [ ] Training menu shows puppet list
- [ ] Can click puppet to see stats
- [ ] Training button increments affinity

**Celebration**: Your puppets GROW. They learn from you. This is your core innovation working.

### If stuck, try:
| Problem | Try This |
|---------|----------|
| ScriptableObject not saving | In editor it saves. In build, you need a real save system. |
| UI not showing data | Check bindings. Debug.Log the data you're trying to display. |
| Training does nothing | Is the button hooked up? Check OnClick in Inspector. |

### Next step ideas:
1. Rank display (Recruit/Veteran/Elite/Champion)
2. Affinity bars (visual progress)
3. Unlock abilities at thresholds
4. Training mini-game (even just a "click 10 times" game)

---

## Phase 6: It's a Real Game

### Wins
- [ ] Sound effects exist (even placeholder beeps)
- [ ] Hit feedback (screen shake, flash, particles)
- [ ] Main menu scene
- [ ] Pause menu
- [ ] Can build and run standalone (.exe / Linux build)
- [ ] Someone else played it
- [ ] They understood what to do (mostly)

**Celebration**: YOU MADE A GAME. It's playable. It's yours. Most people never finish anything. You did.

---

## Quick "What Do I Do Now?" Guide

**Feeling lost?** Pick based on your mood:

| Mood | Do This |
|------|---------|
| Want to CODE | Add a new feature to player (dash, heavy attack, dodge) |
| Want to SEE progress | Add UI element (health bar, kill counter, puppet portrait) |
| Want EASY win | Tweak a number (move speed, damage, range) and feel the difference |
| Want to CREATE | Make a new puppet type or enemy variant |
| Frustrated with bug | Take a break. Bugs are easier after 10 min away. |
| No motivation | Play your build. Even broken, it's YOUR game. |
| Overwhelmed | Pick the smallest unchecked box above. Just that one thing. |

---

## The Rule of Next

When you don't know what to do:

1. **What's the smallest thing that would make the game better?**
2. **What's broken that annoys you most?**
3. **What checkbox above isn't checked yet?**

Pick ONE. Do it. Check it off. Repeat.

---

## Milestone Rewards (Optional, For Fun)

Treat yourself when you hit these:

| Milestone | Suggested Reward |
|-----------|------------------|
| First kill | Coffee/tea break |
| Squad working | Show someone (anyone) |
| Scene transitions work | Commit with proud message |
| First playable loop | Post screenshot somewhere |
| Someone else plays it | You're a game developer now |

---

## Notes & Observations

_Use this space to jot down ideas, bugs to fix later, or things you learned_

```
Date       | Note
-----------|-------------------------------------------------------------
           |
           |
           |
           |
```

---

## Remember

- Finished is better than perfect
- Ugly but working beats beautiful but broken
- Every big game started as a cube moving around
- You're not behind. You're on your own path.
- The goal is to learn and finish something. Everything else is bonus.

---

*Started: January 2026*
*Current phase: 0*
