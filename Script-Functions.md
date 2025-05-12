## Overview

On top of standard Amnesia: The Dark Descent script functions, we implement a number of custom functions to allow for more advanced interaction with the game.

> [!warning]
> Due to the unavailability for Amnesia 1.5 source code, functions added in that release are not available. We are working on first mocking the functions to prevent crashes, and eventually adding feature parity by re-implementing them.

## Script Functions

> [!note]
> Script functions are currently not defined well and will very likely change in future versions

- `void SetMessageExact(string &in message, float afTime)`

```cpp
// Shows the exact string as message on screen. 0.0f afTime value = auto-calculated
SetMessageExact("Hello, World!", 0.0f);
```

---

- extended `SetDeathHint("StreamnesiaLiteral", string &in message)`

```cpp
// Shows the exact string as the next death message
SetMessageExact("StreamnesiaLiteral", "My death message literal");

// When the first parameter of SetMessageExact is exactly "StreamnesiaLiteral",
// the string provided as a second parameter will be used as is (no extra_english lookup)
```

---

- `void CreateEntityAtFirstArea(string &in asEntityName, string &in asEntityFile, bool abFullGameSave)`

```cpp
// creates a barrel named MyBarrel at position 0, 0, 0 in the world
CreateEntityAtFirstArea("MyBarrel", "barrel01.ent", true);
```

---

- `void CreateEntityInFrontOfPlayer(string &in asEntityName, string &in asEntityFile, float afDistance, float afHeight, bool abFullGameSave)`

```cpp
// creates a barrel and an enemy on top of it (2 meters in front of the player)
CreateEntityInFrontOfPlayer("myBarrel", "barrel01.ent", 1.0f, 0.0f, false); // distance 1.0f means default distance of 1 meter + 1.0f (resulting in 2)
CreateEntityInFrontOfPlayer("myEnemy", "servant_grunt.ent", 1.0f, 0.9f, false); // height of 0.9f is about player's eye-level
```
