# HTB — SokobanHTB

## Challenge Information

- Category: GamePwn / Reverse Engineering
- Difficulty: Easy
- Archive password: `hackthebox`

## Objective

The challenge provides a Sokoban game, but one box is placed outside the playable map. Therefore, the puzzle cannot be completed normally. The intended solution is to reverse engineer the executable and decrypt the flag.

## Extracting the files

```bash
unzip -l a12c73a3-f9b4-4665-8b99-9d0320dc157e.zip
```

This lists the archive contents without extracting them.

```bash
unzip -P hackthebox a12c73a3-f9b4-4665-8b99-9d0320dc157e.zip -d sokoban
```

The `-P` option supplies the ZIP password and `-d` extracts the files into the `sokoban` directory.

The main executable is:

```text
sokoban/gamepwn_sokobanhtb/out/build/x64-release/SokobanHTB/SokobanHTB.exe
```

## Initial analysis

```bash
file SokobanHTB.exe
```

The executable is a 64-bit Windows PE file.

```bash
strings SokobanHTB.exe | grep -Ei 'sokoban|player|box|flag|font'
```

`strings` reveals the game title, the SFML asset names, and the font path. The flag is not present in plaintext, so it is generated or decrypted at runtime.

## Reconstructed game map

Reverse engineering the map initialization reveals a `7 x 8` grid. The tile values are:

| Value | Meaning |
|---:|---|
| `0` | Empty space |
| `1` | Wall |
| `2` | Target (`X`) |
| `3` | Box |
| `4` | Player |

The map is:

```text
      x: 0 1 2 3 4 5 6
y = 0: . # # # # . .
y = 1: # # P X # . .
y = 2: # . B . # . .
y = 3: # . B . # # #
y = 4: # . B # . . #
y = 5: # X . . . X #
y = 6: # # . . # # #
y = 7: . # # # # . .
```

There are three boxes and three targets. One box is then moved to `(1024, 410)`, far outside the board, which makes normal gameplay impossible.

## Finding the encrypted flag

The win-condition block contains a 40-byte ciphertext:

```text
ea0109d5 c8ee03d2
553f3fc8 a8b34cd9
3631ad3e 98689219
4e883f78 082e3c84
9a6a6cc0 5ab5c6a4
```

The decryption routine uses `0x9E3779B9`, the standard TEA delta constant, and performs 32 rounds of TEA decryption.

## Deriving the key

The game uses a tile size of `64` pixels and an offset of `(320, 90)`:

```text
x = column * 64 + 320
y = row * 64 + 90
```

The target cells are `(3,1)`, `(1,5)`, and `(5,5)`. The key values are:

```text
Y of (3,1) = 1 * 64 + 90  = 154
X of (3,1) = 3 * 64 + 320 = 512
X of (1,5) = 1 * 64 + 320 = 384
X of (5,5) = 5 * 64 + 320 = 640
```

Therefore:

```python
key = [154, 512, 384, 640]
```

## TEA decryption script

```python
import struct

MASK = 0xffffffff
DELTA = 0x9e3779b9

def tea_decrypt(v0, v1, key):
    k0, k1, k2, k3 = key
    total = (DELTA * 32) & MASK

    for _ in range(32):
        v1 = (v1 - (((v0 << 4) + k2) ^ (v0 + total) ^ ((v0 >> 5) + k3))) & MASK
        v0 = (v0 - (((v1 << 4) + k0) ^ (v1 + total) ^ ((v1 >> 5) + k1))) & MASK
        total = (total - DELTA) & MASK

    return v0, v1

ciphertext = [
    0xea0109d5, 0xc8ee03d2,
    0x553f3fc8, 0xa8b34cd9,
    0x3631ad3e, 0x98689219,
    0x4e883f78, 0x082e3c84,
    0x9a6a6cc0, 0x5ab5c6a4,
]

key = [154, 512, 384, 640]
plaintext = b""

for i in range(0, len(ciphertext), 2):
    v0, v1 = tea_decrypt(ciphertext[i], ciphertext[i + 1], key)
    plaintext += struct.pack("<II", v0, v1)

print(plaintext.rstrip(b"\x00").decode())
```

Output:

```text
HTB{H4ck_0r_50k084n_7h3_80x_a34fbe06}
```

## Flag

```text
HTB{H4ck_0r_50k084n_7h3_80x_a34fbe06}
```

## Lessons learned

- An intentionally unsolvable game state is often a hint to inspect the binary.
- `0x9E3779B9` is a strong indicator of TEA.
- Game coordinates can be reused as cryptographic key material.
- A flag may be absent from `strings` output when it is decrypted only at runtime.
