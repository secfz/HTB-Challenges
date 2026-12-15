# HTB Challenge — Treecrypt

**Category:** Reversing  
**Difficulty:** Easy  
**Author:** fuzzyf10w

## 1. Challenge overview

The challenge provides a small Linux ELF binary. It asks for a licence key, rebuilds a 32-byte key from the supplied input, decrypts an embedded licence string and only prints it when the decrypted text starts with `HTB{`.

The interesting part is that the decryption key is not stored directly. The program derives it from the bits of the input and then uses that derived key in a ChaCha-like routine.

## 2. Extracting the challenge

The downloaded archive was password protected. The password supplied by HTB is `hackthebox`.

    mkdir -p treecrypt
    unzip -P hackthebox -o a34cbb96-ac0c-450d-8b0f-ba095a1bad0a.zip -d treecrypt

`-P` supplies the archive password, `-o` overwrites existing files without asking, and `-d` selects the extraction directory.

After extraction:

    find treecrypt -type f -maxdepth 3 -print

The important file is the `treecrypt` executable.

## 3. Initial enumeration

First I checked the file type and security properties:

    file treecrypt/rev_treecrypt/treecrypt
    checksec --file=treecrypt/rev_treecrypt/treecrypt

The binary is a 64-bit x86 ELF. It is statically linked and stripped, so normal function names are mostly unavailable. This means I used string references and instruction-level analysis instead of relying on symbols.

Running it confirms the expected behaviour:

    printf 'test\n' | ./treecrypt/rev_treecrypt/treecrypt

    Licence key: Invalid licence key.

The input must be at least eight characters long. The program processes at most twelve input bytes.

## 4. Useful strings

    strings -tx treecrypt/rev_treecrypt/treecrypt | grep -Ei 'licence|expand|invalid|HTB'

The relevant strings are:

    Licence key:
    Invalid licence key.
    Licence: %s
    expand 32-byte k

The last string is the ChaCha constant. The presence of `expand 32-byte k` is a strong indication that the final encryption stage is ChaCha20 or a close implementation of it.

## 5. Disassembling the main function

I used radare2 for static analysis:

    r2 -A treecrypt/rev_treecrypt/treecrypt

Inside radare2, the important commands were:

    afl
    pdf @ main
    izz

`-A` performs automatic analysis. `afl` lists discovered functions, `pdf` prints the disassembly of a function, and `izz` lists strings with their virtual addresses.

The main routine shows the following input checks:

1. Read a line from stdin.
2. Remove the newline.
3. Reject input shorter than eight bytes.
4. Clamp the processing length to twelve bytes.
5. Use every bit from the twelve-byte working buffer to walk a table.

The relevant loop is the one that increments a counter until `0x60` (96 decimal):

    cmp esi, 0x60
    jne 0x401880

Therefore, the key-generation phase consumes 96 bits.

## 6. Reversing the tree-based key derivation

The table starts at virtual address `0x47b1e0`. Each entry is eight bytes:

    struct node {
        uint32_t value;
        uint16_t child_zero;
        uint16_t child_one;
    };

The two root indexes are stored near the end of the table at offset `0xf6c`. The first input bit selects one of these roots.

The initial state is calculated like this:

    state = node.value ^ 0x5eed7ee5
    state = rol32(state, 7)
    state = state - 0x61c88647

For every following input bit, the program selects either `child_zero` or `child_one`, XORs the selected node value into the state, rotates left by seven and subtracts `0x61c88647` again.

The result is XORed into one of eight 32-bit words. The destination word is selected with `bit_position & 7`, producing a total 32-byte derived key.

In pseudocode, the important logic is:

    node = roots[input[0] & 1]
    x = transform(table[node].value ^ 0x5eed7ee5)
    key[0] = x

    for bit_position in range(1, 96):
        bit = (input[bit_position // 8] >> (bit_position & 7)) & 1
        node = table[node].child[bit]
        x = transform(x ^ table[node].value)
        key[bit_position & 7] ^= x

This is why simply searching the binary for a plaintext key does not work: the user input is not used directly as the encryption key.

## 7. Identifying the encryption routine

The binary initializes the ChaCha constants and copies the derived key into the state. The helper at `0x401e50` is a quarter-round implementation.

Its operations match the standard ChaCha quarter round:

    a += b; d ^= a; d = rol32(d, 16)
    c += d; b ^= c; b = rol32(b, 12)
    a += b; d ^= a; d = rol32(d, 8)
    c += d; b ^= c; b = rol32(b, 7)

The calls are made in the normal ChaCha column and diagonal order, and the round loop runs ten times. The state is then added to the original state, producing a ChaCha20 block.

The encrypted licence data is stored at `0x47b1a0` and is 48 bytes long. The generated block is XORed with those bytes. Finally, the program checks the first four plaintext bytes against:

    0x7b425448

Because the value is little endian, this corresponds to the ASCII string `HTB{`.

## 8. Reproducing the validation

The final validation can be reproduced by passing the recovered key to the executable:

    printf '%s\n' '<recovered-licence-key>' | ./treecrypt/rev_treecrypt/treecrypt

The success path prints the decrypted licence text instead of `Invalid licence key.`. The important observation is that the program is checking the decrypted result, not merely comparing the supplied key with a hard-coded string.

The recovered licence key is:

    d3pth_f1rst!

Running it against the binary gives:

    $ printf 'd3pth_f1rst!\n' | ./treecrypt
    Licence key: Licence: HTB{tr33_cr4wl1ng_4nd_k3y_hunt1ng_ftw}

## 9. Result

The decrypted licence text contains the challenge flag:

    HTB{tr33_cr4wl1ng_4nd_k3y_hunt1ng_ftw}

## 10. Lessons learned

- A stripped binary can still be analysed effectively using string references and constants.
- The `expand 32-byte k` constant is a useful indicator for ChaCha-family code.
- Looking at loop bounds quickly revealed that the input is processed bit-by-bit for 96 bits.
- The table layout and child-selection instructions were enough to reconstruct the custom key derivation.
- The final `HTB{` comparison provided a reliable validation condition for the recovered key.

## Flag

    HTB{tr33_cr4wl1ng_4nd_k3y_hunt1ng_ftw}
