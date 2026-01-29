# Project Master of Puppets - Planning & Roadmap

## Your Advantages (Adjusted for Your Background)

### What You Already Know
| Skill | How It Transfers |
|-------|------------------|
| **C# / .NET / WinForms** | Unity uses C#. You know the language. No learning curve here. |
| **Lit Element (Web Components)** | Component-based thinking. Unity = GameObjects with Components. Same mental model. |
| **UI Development** | You understand state, events, layout. Unity UI will feel familiar. |
| **Previous Unity exposure** | The editor won't be completely foreign. |
| **Bash scripting** | Automation mindset. Build scripts, editor tools later. |

### What's Actually New
- 3D transforms (position, rotation, scale in X/Y/Z)
- Game loop (`Update()` runs every frame, not event-driven)
- Physics, colliders, raycasting
- NavMesh pathfinding
- Unity Editor workflow

**Estimated ramp-up**: 1-2 weeks to feel comfortable, not months.

---

## Hardware Reality Check

Your Pentium 4415U + integrated graphics means:

**Do This:**
- Keep scene complexity low (target 20-30 enemies max)
- Use URP with minimal quality settings
- Disable real-time shadows or use simple blob shadows
- Test frequently on your actual hardware
- Profile early (Window > Analysis > Profiler)

**Avoid This:**
- Complex particle systems
- Real-time lighting everywhere
- Post-processing heavy effects
- Large open environments

**Good news**: Low-poly aesthetic naturally aligns with these constraints.

---

## Adjusted Roadmap

### Phase 0: Editor Familiarity (3-5 days)
**Goal**: Navigate Unity without friction

You're not learning to code, just learning where things are.

- [ ] Create empty project, explore panels (Hierarchy, Inspector, Scene, Game, Project)
- [ ] Create a cube, move it, rotate it, scale it
- [ ] Create a script, attach to cube, make it spin in `Update()`
- [ ] Understand Prefabs (like web components - reusable templates)
- [ ] Import a free asset pack, drag something into scene

**Skip**: Long tutorial series. You don't need "learn C#" content.

---

### Phase 1: Player Movement & Combat (Week 1-2)
**Goal**: Character that moves and hits things

- [ ] Player GameObject with CharacterController or Rigidbody
- [ ] WASD movement, mouse look (or use Invector/Starter Assets)
- [ ] Basic attack (press button → play animation → deal damage)
- [ ] Enemy with health, dies when health = 0
- [ ] 5-10 enemies standing around to kill

**Test checkpoint**: Can you run around and kill things? Fun yet? No? Iterate.

**Your advantage**: Combat logic is just C# classes and methods. You know this.

---

### Phase 2: Puppet Squad Following (Week 3)
**Goal**: NPCs that follow you and fight

- [ ] NavMeshAgent setup (bake NavMesh on floor)
- [ ] Puppet follows player when no enemies nearby
- [ ] Puppet attacks nearest enemy when in range
- [ ] Puppet can die (disable GameObject or destroy)

```
State machine (simple):
IDLE → enemy nearby? → COMBAT
COMBAT → enemy dead? → FOLLOW
FOLLOW → enemy nearby? → COMBAT
```

**Your advantage**: State machines are just switch statements or enums. Familiar territory.

---

### Phase 3: Playstyle Tracking (Week 4)
**Goal**: The game watches how you play

- [ ] MissionStats ScriptableObject or static class
- [ ] Increment counters on player actions:
  - `OnEnemyKilled(bool wasStealth)` → stealthKills++ or meleeKills++
  - `OnAbilityUsed(AbilityType type)` → magicCasts++ etc.
- [ ] End-of-mission summary: dominant style = highest counter
- [ ] Deployed puppets gain affinity XP based on your style

**Your advantage**: This is just data tracking and events. Like analytics in web dev.

---

### Phase 4: Hub + Mission Loop (Week 5-6)
**Goal**: Two scenes that connect

- [ ] Hub scene: static room, UI buttons
- [ ] Mission scene: arena with enemies
- [ ] SceneManager.LoadScene() to transition
- [ ] Puppet roster persists between scenes (DontDestroyOnLoad or save system)
- [ ] "Start Mission" → load mission → kill enemies → "Return to Hub"

**Your advantage**: Scene management is like routing in web apps. State persistence is like localStorage/session.

---

### Phase 5: Training & Progression UI (Week 7-8)
**Goal**: Menus that show puppet data and let you train

- [ ] Puppet list UI (ScrollView with puppet entries)
- [ ] Click puppet → show stats (survival count, affinities)
- [ ] "Train" button → increment affinity (placeholder for mini-game)
- [ ] Rank display based on survival count

**Your advantage**: This is literally UI development. Your wheelhouse.

---

### Phase 6: Polish & First Playable (Week 9-12)
**Goal**: Something you can show someone

- [ ] Sound effects (BFXR for placeholder sounds)
- [ ] Basic juice (screen shake, hit feedback)
- [ ] Bug fixing
- [ ] Balance pass (enemy health, damage numbers)
- [ ] Build and test standalone

---

## Weekly Rhythm

```
Monday:    Plan week's tasks, review what's blocked
Tue-Thu:   Build features
Friday:    Playtest, note what feels wrong
Weekend:   Fix issues or rest (burnout is real)
```

---

## Milestone Checkpoints

| Week | Checkpoint | If Not Met |
|------|------------|------------|
| 2 | Player kills enemies | Scope down. Use asset store controller. |
| 4 | Squad follows and fights | Simplify AI. Just "move toward, attack" |
| 6 | Can go Hub → Mission → Hub | Debug scene loading. Common gotcha area. |
| 8 | Training menu works | UI is your strength. Should be easy. |
| 12 | Friend can play it | You did it. Celebrate. |

---

## Scope Creep Defense

When you think "what if I also added..."

**Ask yourself:**
1. Does the MVP need this to be fun?
2. Can I add this AFTER the core loop works?
3. Am I avoiding a harder problem by working on this?

**Default answer**: Add it to a "post-MVP" list, keep moving.

---

## If You Get Stuck

| Problem | Solution |
|---------|----------|
| Unity concept confusing | YouTube search "[concept] Unity tutorial" |
| C# question | You know C#. Check Unity docs for Unity-specific APIs. |
| Performance issues | Profile first. Don't guess. Window > Analysis > Profiler |
| Motivation dip | Play your build. Even broken, it's YOUR game. |
| Feature feels impossible | Simplify. What's the dumbest version that works? |

---

## Next Action

After Unity Editor opens with your new project:
1. Delete the sample scene content (or keep for reference)
2. Create folder structure: `Assets/Scripts`, `Assets/Prefabs`, `Assets/Scenes`
3. Create a `Player` empty GameObject
4. Attach a new script `PlayerController.cs`
5. Make it move with WASD

That's it. Don't plan further until that works.
