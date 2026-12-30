# The `check` control and unscheduled code

Some original functions are in plain source order, yet their branch delay slots are filled. None of the recorded profiles produces that. Adding `-Xcheck=divide` to the `gp` flags does.

Tested with stock SNC 1.2.7503.0 (`pspsnc.exe` SHA-256 `b02e70f0319f1309171deeac730e6b821a0a91afb536e65ee61e2a85962621c2`) under Wine 11.21 on macOS. Native Windows was not tested for this note.

## Reproduce with a small function

Save as `order.cpp`. It was written for this example and is not from the game.

```cpp
extern "C" int order(int *p, int a, int b)
{
    int x = p[0] * a;
    int y = p[1] + b;
    p[2] = y;
    return x + y;
}
```

```sh
pspsnc.exe -O2 -c order.cpp -o order.o
pspsnc.exe -O2 -Xsched=0 -c order.cpp -o order.o
pspsnc.exe -O2 -Xcheck=divide -c order.cpp -o order.o
```

| `-O2` | `-O2 -Xsched=0` | `-O2 -Xcheck=divide` |
| --- | --- | --- |
| `lw $7, 0($4)` | `lw $7, 0($4)` | `lw $7, 0($4)` |
| `lw $8, 4($4)` | `mult $7, $5` | `mult $7, $5` |
| `mult $7, $5` | `mflo $5` | `mflo $2` |
| `addu $2, $8, $6` | `lw $7, 4($4)` | `lw $5, 4($4)` |
| `sw $2, 8($4)` | `addu $7, $7, $6` | `addu $5, $5, $6` |
| `mflo $4` | `sw $7, 8($4)` | `sw $5, 8($4)` |
| `jr $ra` | `addu $2, $5, $7` | `jr $ra` |
| `addu $2, $4, $2` | `jr $ra` | `addu $2, $2, $5` |
| | `nop` | |

With `-Xcheck=divide` the instructions follow the source, as with `-Xsched=0`, but the final add sits in the return's delay slot and the function is one instruction shorter. `-Xsched=1` gave the same object as plain `-O2` for this function. `-Xcheck=array` gave the same object as `-Xcheck=divide`.

## Evidence from the game

Two unpublished candidates pass the object comparison in `tools/candidate.py` (`inspect_body`, two builds each) with `-O2 -g -G8 -Xcheck=divide`, and fail it with `gp` and with `-O2 -g -G8 -Xsched=1`:

| Address | Bytes | `gp` | `-Xsched=1` | `-Xcheck=divide` |
| --- | ---: | --- | --- | --- |
| `0x08a1ebf8` | 56 | mismatch | mismatch | object match |
| `0x08b2d9b0` | 276 | mismatch | mismatch | object match |

As a control, `0x08abbdc8` (132 bytes) matches with `gp` and does not match with `-Xcheck=divide`. The setting therefore applies per file or per function, like the existing profiles.

## Relation to the `-Xsched=1` profiles

The 37 published files on `stream`, `stream16`, `stream_alias`, `stream_constp1` and `ns_sched1` were each compiled twice: once with the recorded flags, and once with `-Xsched=1` replaced by `-Xcheck=divide`. Of the 156 functions they emit, 154 have identical bytes and relocation records. The two that differ are out-of-line copies of the inline helpers `connected` and `model`, which are not entries in `progress.csv`.

So for every published function on those profiles, `-Xcheck=divide` gives the same result, and it also matches functions that `-Xsched=1` cannot.

## The pragma form

`#pragma control check=divide` as the first line of the source, compiled with plain `gp` flags, gave the same function bytes and relocations as the command-line flag for `0x08a1ebf8`.

## Limits

- Why `check` has this effect was not established here. Other values of `check` were not examined.
- Whether the original build used the flag, the pragma, or something else with the same effect is unknown.
- The two game functions were compared as objects under Wine. They were not linked or run.
- A new profile is a maintainer decision. No profile, checksum or total is changed by this note.
