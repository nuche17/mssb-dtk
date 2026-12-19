# game/game/animation/scene_effects  (.text 99.99%, 56/57 functions matched)
| function | status | pct | what is left (one line) |
|---|---|---|---|
| fn_3_BD80C | pending | 99.37 | Saved register holds the rotation pointer (g+0x3F4), target holds the marker (g+0x3E4) |

## fn_3_BD80C
kept: `VecXYZ* rot = &star->rot;`, used for the rotation call (97.63 -> 99.37). A pointer made as `&star->member` from the propagated `&g_SceneEffects.starMarker` is not folded into the g_SceneEffects base; the marker pointer itself always is.
left: target keeps the marker (`addi r30, r5, 0x3e4`) and reads position and rotation at 0x4..0x18(r30); ours keeps rot in r30 and reads position at 0x3E8(r5). Also `lwz r4, 0x70(r31)` where the target reuses r3 for the second actor table load.
dead ends:
- Marker pointer forms, all folded onto one g_SceneEffects base (96.45 on the variant tool): the flag read through the global or a SceneFx pointer; a SceneFx pointer local in every declaration order with either test; `&fx->starMarker` with fx from a cast of the first member, `&(&g_SceneEffects)[0]` or an inline returning `&g_SceneEffects`; an inline taking the SceneFx pointer (also with a local assigned in it); `(SceneStarMarker*)((u8*)&g_SceneEffects + 0x3E4)`, `(u8*)&g_SceneEffects.sunActive + 4` or from sunPos; `&g_SceneEffects.starMarker + 0`; a copy of the marker pointer, declared outside or inside the `if`.
- The marker assigned inside the `if`, or the two pointer declarations swapped: 94.78. An inline taking the marker pointer: 74.37, or 49.43 with only the marker passed.
- `VecXYZ* pos = &star->pos;` alone 94.35; pos and rot pointers 97.31 (two registers).
- Permuter, 5 minutes from each form: only uninitialised-variable junk.
next: find what makes MWCC treat the marker pointer like `&star->rot`. A probe from a pointer at a nonzero offset typed as a struct (not u8 arithmetic) would show whether a parent struct holding the marker is the cause; only keep it if a real parent struct is found.

## Open questions
- In the contact word effect table, identify the file role for each index. The table has 44 offsets. The model table has seven entries. The loader assigns six model slots and ten effect entries.
- The star hit overlay uses the first actor in slots 0 through 8 with a matching pitcher character ID. Check the actor order when two slots share an ID. A matching model with both draw flag bits 0 and 3 clear makes the overlay transparent.
- The batter trail checks slots 0 through 12. At game.rel .text+0xC017C the loop selects the first actor whose character byte at +0x252 matches the batter ID. The trail uses part 25 from .data+0x11614. The halfword at actor +0x162 + 2 × part is a bone index. Index 0xFFFF skips the sample.
