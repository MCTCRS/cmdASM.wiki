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
