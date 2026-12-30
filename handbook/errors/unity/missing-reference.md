---
title: Unity code uses an object that was already destroyed
match: 'MissingReferenceException: The object of type ''[^'']+'' has been destroyed'
example: 'MissingReferenceException: The object of type ''GameObject'' has been destroyed but you are still trying to access it.'
links: https://docs.unity3d.com/ScriptReference/Object.Destroy.html
---

## Cause
A variable, list or event still points to an object that no longer exists.
It was removed by `Destroy()`, or because a new scene was loaded.

## Fix
1. Check it before you use it: `if (target != null)`. Don't use `target?.` here, because
   `?.` doesn't notice destroyed Unity objects.
2. Is it in a list? Remove it before you destroy it: `enemies.Remove(enemy);`
3. Does the script listen to an event? Stop in `OnDestroy()`: `Game.Over -= ShowScore;`
4. Must it survive a scene change? Call `DontDestroyOnLoad(gameObject);` in `Awake()`.
   This only works for objects without a parent.
