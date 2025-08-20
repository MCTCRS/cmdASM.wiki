# CMD ASM Cheat Sheet

Structured Minecraft command system using command blocks. Supports **scoreboards, storage, entities, labels, flow, sleeps, and JSON evaluation**.

---

## Headers

| Header                     | Required                  | Description |
|-----------------------------|--------------------------|-------------|
| `.head SB_OBJ <name>`        | ✅ Yes                   | Runtime scoreboard (removed after execution) |
| `.head SB_PREFIX <prefix>`   | ❌ No                    | Optional scoreboard prefix |
| `.head SB_SUFFIX <suffix>`   | ❌ No                    | Optional scoreboard suffix |
| `.head STORAGE <namespace>`  | ✅ Yes                   | Storage namespace |
| `.head STORAGE_PATH <path>`  | ❌ No                    | Storage path for data |
| `.head ENTITY <uuid|RANDOM>` | ✅ Yes                   | Entity UUID used in commands |
| `.head EVAL_ENTITY <uuid>`   | ✅ If using `.eval`      | Entity used to flatten JSON |

**Examples:**

```mcfunction
.head SB_OBJ objectiveName
.head SB_PREFIX prefix
.head SB_SUFFIX suffix

.head STORAGE myNamespace
.head STORAGE_PATH data.path

.head ENTITY RANDOM
.head EVAL_ENTITY RANDOM
```

---

## Labels

- Labels **start with `@`** and **cannot contain spaces**.
- Used with `.call` and `.jump`.

**Example:**

```mcfunction
@startLabel
.call startLabel
.jump startLabel
```

---

## Flow Control

| Command                       | Description |
|--------------------------------|-------------|
| `.jump <label> [condition]`     | Jump to a label (optional condition is like `execute [condition] run`) |
| `.call <label>`                 | Call a subroutine. Return with `.ret` |
| `.ret`                          | Return from last `.call` |

**Examples:**

```mcfunction
.jump startLabel
.jump startLabel if entity @a[distance=..3]

.call mySubroutine
@test
.ret
```

---

## Sleep

| Command             | Description |
|--------------------|-------------|
| `.sleep <ticks>`     | Wait a fixed number of ticks |
| `.sleep (<command>)` | Wait ticks returned by a command |

**Examples:**

```mcfunction
.sleep 20           # Wait 20 ticks
.sleep (return 10)  # Wait 10 ticks returned from command
```

---

## JSON Evaluation

Flatten JSON text and execute:

```mcfunction
.eval '[{"text":"say Hello, "},{"selector":"@p"}]'
```

---

## Notes

- Leading whitespace is allowed.
- Lines **not starting with `.`** run as raw Minecraft commands.
- Use `.head` headers **before starting commands**.
- Combine labels, flow, and sleeps to create complex sequences with minimal command blocks.

