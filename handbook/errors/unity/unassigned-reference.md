---
title: A field in the Unity Inspector is empty
match: 'UnassignedReferenceException: The variable \w+ of \w+ has not been assigned'
example: 'UnassignedReferenceException: The variable player of GameController has not been assigned.'
links: https://docs.unity3d.com/ScriptReference/SerializeField.html
---

## Cause
The script has a `public` or `[SerializeField]` field, but nothing was put into it.
The message names the field first, then the script: `player` in `GameController`.

## Fix
1. Select the object with this script, and drag the right object into the empty field
   in the Inspector.
2. Is the field already filled? Another object may have the same script. Type
   `t:GameController` (your script) in the Hierarchy search, and check each one.
3. Is it empty only in some scenes? Set the field on the prefab, or in code in `Awake()`:
   `player = GameObject.FindWithTag("Player");`
4. Don't only add `if (player != null)`. The error is gone, but the feature stays broken.
