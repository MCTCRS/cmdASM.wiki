# CMD ASM Cheat Sheet

## Headers

| Header                  | Description                         |
|-------------------------|-------------------------------------|
| `.head SB_OBJ <name>`    | Runtime scoreboard objective        |
| `.head SB_PREFIX <prefix>` | Optional scoreboard prefix         |
| `.head SB_SUFFIX <suffix>` | Optional scoreboard suffix         |
| `.head STORAGE <namespace>` | Required storage namespace        |
| `.head STORAGE_PATH <path>` | Storage path                      |
| `.head ENTITY <uuid|RANDOM>` | Required entity                  |
| `.head EVAL_ENTITY <uuid>` | Entity for `.eval`                |

## Labels

| Label      | Description               |
|------------|---------------------------|
| `@label`    | Define a label            |

## Flow

| Command                   | Description |
|----------------------------|-------------|
| `.jump <label> [condition]` | Jump to label (optional condition) |
| `.call <label>`             | Call label (use `.ret` to return) |
| `.ret`                      | Return from `.call` |
| `.sleep <ticks>`            | Wait a number of ticks |
| `.sleep (command)`          | Wait for ticks returned from a command |
| `.eval '<json>'`            | Flatten JSON text into a command |

## Notes

- Lines **not starting with `.`** are raw Minecraft commands  
- Leading whitespace is allowed
