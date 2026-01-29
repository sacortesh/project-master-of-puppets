# Project Master of Puppets - Technical Reference

Quick lookup for Unity patterns, data structures, and code snippets.

---

## Unity Lifecycle (Your New "Component Lifecycle")

```csharp
public class ExampleBehaviour : MonoBehaviour
{
    void Awake()      { /* Called once when object instantiated. Before Start. */ }
    void Start()      { /* Called once before first Update. Safe to find other objects. */ }
    void Update()     { /* Called every frame. Game logic here. */ }
    void FixedUpdate(){ /* Called on fixed interval. Physics here. */ }
    void OnDestroy()  { /* Cleanup. Like disconnectedCallback in Lit. */ }
    void OnEnable()   { /* When object/component enabled */ }
    void OnDisable()  { /* When object/component disabled */ }
}
```

**Mental model**: Like Lit's `connectedCallback`, `disconnectedCallback`, `updated`.

---

## Core Data Structures

### PuppetData (ScriptableObject)

```csharp
using UnityEngine;
using System.Collections.Generic;

[CreateAssetMenu(fileName = "NewPuppet", menuName = "Game/Puppet Data")]
public class PuppetData : ScriptableObject
{
    public string puppetId;
    public string puppetName;

    [Header("Progression")]
    public int survivalCount;
    public PuppetRank rank;

    [Header("Affinities")]
    public int stealthAffinity;
    public int meleeAffinity;
    public int rangedAffinity;
    public int magicAffinity;

    [Header("State")]
    public bool isAlive = true;
    public PuppetPersonality personality;

    public int GetDominantAffinity()
    {
        return Mathf.Max(stealthAffinity, meleeAffinity, rangedAffinity, magicAffinity);
    }

    public void AddSurvival()
    {
        survivalCount++;
        UpdateRank();
    }

    private void UpdateRank()
    {
        if (survivalCount >= 10) rank = PuppetRank.Champion;
        else if (survivalCount >= 6) rank = PuppetRank.Elite;
        else if (survivalCount >= 3) rank = PuppetRank.Veteran;
        else rank = PuppetRank.Recruit;
    }
}

public enum PuppetRank { Recruit, Veteran, Elite, Champion }
public enum PuppetPersonality { Cautious, Reckless, Curious, Loyal }
```

---

### MissionStats (Runtime Tracking)

```csharp
public class MissionStats : MonoBehaviour
{
    public static MissionStats Instance { get; private set; }

    public int stealthKills;
    public int meleeKills;
    public int rangedKills;
    public int magicCasts;
    public int damageTaken;

    void Awake()
    {
        Instance = this;
        ResetStats();
    }

    public void ResetStats()
    {
        stealthKills = 0;
        meleeKills = 0;
        rangedKills = 0;
        magicCasts = 0;
        damageTaken = 0;
    }

    public void RecordKill(KillType type)
    {
        switch (type)
        {
            case KillType.Stealth: stealthKills++; break;
            case KillType.Melee: meleeKills++; break;
            case KillType.Ranged: rangedKills++; break;
        }
    }

    public string GetDominantStyle()
    {
        int max = Mathf.Max(stealthKills, meleeKills, rangedKills, magicCasts);
        if (max == stealthKills) return "stealth";
        if (max == meleeKills) return "melee";
        if (max == rangedKills) return "ranged";
        return "magic";
    }
}

public enum KillType { Stealth, Melee, Ranged }
```

---

## Common Patterns

### Player Movement (CharacterController)

```csharp
public class PlayerMovement : MonoBehaviour
{
    public float moveSpeed = 5f;
    public float rotationSpeed = 10f;

    private CharacterController controller;
    private Vector3 moveDirection;

    void Start()
    {
        controller = GetComponent<CharacterController>();
    }

    void Update()
    {
        float h = Input.GetAxisRaw("Horizontal");
        float v = Input.GetAxisRaw("Vertical");

        Vector3 input = new Vector3(h, 0, v).normalized;

        if (input.magnitude > 0.1f)
        {
            // Rotate toward movement direction
            Quaternion targetRotation = Quaternion.LookRotation(input);
            transform.rotation = Quaternion.Slerp(
                transform.rotation,
                targetRotation,
                rotationSpeed * Time.deltaTime
            );
        }

        // Apply gravity
        moveDirection = input * moveSpeed;
        moveDirection.y -= 9.81f;

        controller.Move(moveDirection * Time.deltaTime);
    }
}
```

---

### Basic Melee Attack

```csharp
public class PlayerCombat : MonoBehaviour
{
    public float attackRange = 2f;
    public int attackDamage = 10;
    public float attackCooldown = 0.5f;
    public LayerMask enemyLayer;

    private float lastAttackTime;

    void Update()
    {
        if (Input.GetButtonDown("Fire1") && Time.time > lastAttackTime + attackCooldown)
        {
            Attack();
            lastAttackTime = Time.time;
        }
    }

    void Attack()
    {
        // Find enemies in range
        Collider[] hits = Physics.OverlapSphere(transform.position, attackRange, enemyLayer);

        foreach (Collider hit in hits)
        {
            // Check if in front of player (optional)
            Vector3 toEnemy = hit.transform.position - transform.position;
            if (Vector3.Dot(transform.forward, toEnemy.normalized) > 0.5f)
            {
                Health enemyHealth = hit.GetComponent<Health>();
                if (enemyHealth != null)
                {
                    enemyHealth.TakeDamage(attackDamage);
                    MissionStats.Instance?.RecordKill(KillType.Melee);
                }
            }
        }
    }
}
```

---

### Health Component (Reusable)

```csharp
using UnityEngine;
using UnityEngine.Events;

public class Health : MonoBehaviour
{
    public int maxHealth = 100;
    public int currentHealth;

    public UnityEvent onDeath;
    public UnityEvent<int> onDamage;

    void Start()
    {
        currentHealth = maxHealth;
    }

    public void TakeDamage(int amount)
    {
        currentHealth -= amount;
        onDamage?.Invoke(amount);

        if (currentHealth <= 0)
        {
            Die();
        }
    }

    void Die()
    {
        onDeath?.Invoke();
        // For enemies: Destroy(gameObject);
        // For puppets: puppet.isAlive = false; then disable
    }
}
```

---

### Puppet AI (Simple State Machine)

```csharp
public class PuppetAI : MonoBehaviour
{
    public Transform player;
    public float followDistance = 3f;
    public float attackRange = 2f;
    public float detectionRange = 10f;
    public LayerMask enemyLayer;

    private NavMeshAgent agent;
    private Transform currentTarget;
    private PuppetState state = PuppetState.Follow;

    void Start()
    {
        agent = GetComponent<NavMeshAgent>();
        player = GameObject.FindWithTag("Player").transform;
    }

    void Update()
    {
        switch (state)
        {
            case PuppetState.Follow:
                FollowPlayer();
                CheckForEnemies();
                break;

            case PuppetState.Combat:
                if (currentTarget == null || !currentTarget.gameObject.activeInHierarchy)
                {
                    state = PuppetState.Follow;
                    return;
                }
                AttackTarget();
                break;
        }
    }

    void FollowPlayer()
    {
        float distanceToPlayer = Vector3.Distance(transform.position, player.position);
        if (distanceToPlayer > followDistance)
        {
            agent.SetDestination(player.position);
        }
        else
        {
            agent.ResetPath();
        }
    }

    void CheckForEnemies()
    {
        Collider[] enemies = Physics.OverlapSphere(transform.position, detectionRange, enemyLayer);
        if (enemies.Length > 0)
        {
            currentTarget = enemies[0].transform;
            state = PuppetState.Combat;
        }
    }

    void AttackTarget()
    {
        float distance = Vector3.Distance(transform.position, currentTarget.position);

        if (distance > attackRange)
        {
            agent.SetDestination(currentTarget.position);
        }
        else
        {
            agent.ResetPath();
            // Attack logic here
        }
    }
}

public enum PuppetState { Follow, Combat, Idle }
```

---

### Scene Management

```csharp
using UnityEngine.SceneManagement;

public class GameManager : MonoBehaviour
{
    public static GameManager Instance { get; private set; }

    void Awake()
    {
        if (Instance == null)
        {
            Instance = this;
            DontDestroyOnLoad(gameObject);
        }
        else
        {
            Destroy(gameObject);
        }
    }

    public void LoadMission(string missionName)
    {
        SceneManager.LoadScene(missionName);
    }

    public void ReturnToHub()
    {
        // Process mission results first
        ProcessMissionEnd();
        SceneManager.LoadScene("Hub");
    }

    private void ProcessMissionEnd()
    {
        // Award affinity XP to surviving puppets based on playstyle
        string style = MissionStats.Instance.GetDominantStyle();
        // ... distribute to puppets
    }
}
```

---

## Unity Quick Reference

### Finding Objects

```csharp
// By tag (fast, use for player)
GameObject player = GameObject.FindWithTag("Player");

// By type (slower, use sparingly)
Health[] allHealth = FindObjectsOfType<Health>();

// By name (avoid in production)
GameObject obj = GameObject.Find("ObjectName");

// Child by name
Transform child = transform.Find("ChildName");

// Component on same object
Health health = GetComponent<Health>();

// Component on children
Health[] childHealth = GetComponentsInChildren<Health>();
```

### Instantiate & Destroy

```csharp
// Spawn from prefab
GameObject enemy = Instantiate(enemyPrefab, spawnPoint.position, Quaternion.identity);

// Destroy
Destroy(gameObject);        // Destroy this object
Destroy(gameObject, 2f);    // Destroy after 2 seconds
Destroy(component);         // Remove just the component
```

### Input

```csharp
// Old input system (simpler, fine for learning)
float h = Input.GetAxis("Horizontal");      // -1 to 1, smoothed
float v = Input.GetAxisRaw("Vertical");     // -1, 0, or 1, instant
bool fire = Input.GetButtonDown("Fire1");   // True on frame pressed
bool holding = Input.GetButton("Fire1");    // True while held
Vector3 mouse = Input.mousePosition;        // Screen coordinates
```

### Physics

```csharp
// Raycast
if (Physics.Raycast(origin, direction, out RaycastHit hit, maxDistance, layerMask))
{
    Debug.Log("Hit: " + hit.collider.name);
}

// Overlap sphere (find objects in radius)
Collider[] hits = Physics.OverlapSphere(center, radius, layerMask);

// Layers
int enemyLayer = LayerMask.NameToLayer("Enemy");
LayerMask enemyMask = LayerMask.GetMask("Enemy");
```

### Coroutines (Async-ish)

```csharp
// Like setTimeout / setInterval but Unity-native

IEnumerator AttackSequence()
{
    // Wait 1 second
    yield return new WaitForSeconds(1f);

    // Do attack
    DealDamage();

    // Wait for end of frame
    yield return null;

    // Wait until condition
    yield return new WaitUntil(() => animationFinished);
}

// Start it
StartCoroutine(AttackSequence());

// Stop it
StopCoroutine(AttackSequence());
StopAllCoroutines();
```

---

## Folder Structure

```
Assets/
├── Scenes/
│   ├── Hub.unity
│   └── Mission01.unity
├── Scripts/
│   ├── Player/
│   │   ├── PlayerMovement.cs
│   │   └── PlayerCombat.cs
│   ├── Puppet/
│   │   ├── PuppetAI.cs
│   │   └── PuppetData.cs
│   ├── Enemy/
│   │   └── EnemyAI.cs
│   ├── Core/
│   │   ├── GameManager.cs
│   │   ├── MissionStats.cs
│   │   └── Health.cs
│   └── UI/
│       └── HubUI.cs
├── Prefabs/
│   ├── Player.prefab
│   ├── Puppet.prefab
│   └── Enemy.prefab
├── ScriptableObjects/
│   └── Puppets/
│       ├── Puppet001.asset
│       └── Puppet002.asset
└── Art/
    ├── Models/
    ├── Materials/
    └── Textures/
```

---

## Performance Tips (For Your Hardware)

```csharp
// Cache component references in Start, not Update
private Transform cachedTransform;
void Start() { cachedTransform = transform; }

// Use CompareTag instead of == for tags
if (other.CompareTag("Enemy")) // Good
if (other.tag == "Enemy")      // Slower

// Object pooling for frequently spawned objects
// (Don't Instantiate/Destroy every frame)

// Use FixedUpdate for physics, Update for input/logic
void FixedUpdate() { /* Physics calculations */ }
void Update() { /* Input, UI, game logic */ }
```

### Quality Settings for Low-End Hardware

In Edit > Project Settings > Quality:
- Shadows: Disable or Hard Shadows Only
- Shadow Resolution: Low
- Anti-Aliasing: Disabled or 2x
- VSync: Every V Blank (prevents tearing, caps framerate)

In URP Asset (find in Project > Settings):
- Render Scale: 0.75 - 1.0
- Main Light Shadow Resolution: 256-512
- Additional Lights: Per Vertex or Disabled

---

## Debugging

```csharp
// Console output
Debug.Log("Message");
Debug.LogWarning("Warning");
Debug.LogError("Error");

// Visual debugging (Scene view only)
Debug.DrawRay(origin, direction * length, Color.red);
Debug.DrawLine(start, end, Color.green, duration);

// Gizmos (in OnDrawGizmos)
void OnDrawGizmos()
{
    Gizmos.color = Color.yellow;
    Gizmos.DrawWireSphere(transform.position, attackRange);
}
```

---

## Events Pattern (Familiar from Web Dev)

```csharp
using UnityEngine.Events;

public class GameEvents : MonoBehaviour
{
    public static GameEvents Instance;

    public UnityEvent<int> OnEnemyKilled;
    public UnityEvent OnMissionComplete;
    public UnityEvent<PuppetData> OnPuppetRecruited;

    void Awake() { Instance = this; }
}

// Invoke from anywhere
GameEvents.Instance.OnEnemyKilled?.Invoke(enemyId);

// Subscribe (like addEventListener)
void Start()
{
    GameEvents.Instance.OnEnemyKilled.AddListener(HandleEnemyKilled);
}

void HandleEnemyKilled(int id)
{
    // React to event
}

// Unsubscribe (like removeEventListener)
void OnDestroy()
{
    GameEvents.Instance.OnEnemyKilled.RemoveListener(HandleEnemyKilled);
}
```

---

## Patent-Safe Reminder

**Your system**: Puppets learn from aggregate player playstyle stats
**NOT**: NPCs remember specific events and change relationships

```csharp
// SAFE: Track totals, distribute to squad
missionStats.meleeKills += 1;
// End of mission: all deployed puppets get meleeAffinity += missionStats.meleeKills / 10

// AVOID: Specific event memory
// puppet.remembers("Player killed enemy X with backstab")
// puppet.relationship["EnemyX"] = "revenge"
```

Keep it simple. Aggregate stats in, affinity XP out.
