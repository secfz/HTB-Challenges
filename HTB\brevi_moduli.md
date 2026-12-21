# HTB — Brevi Moduli

## Challenge information

- Category: Crypto
- Difficulty: Very Easy
- Target: `154.57.x.x:xxxxx`

## Objective

The server sends an RSA public key five times. Each time, we must factor its modulus into two prime numbers and submit both factors.

## Inspecting the files

```bash
ls -lh a12c73ad-a9b8-4dcb-93a4-582378d96937.zip
```

This confirms that the downloaded archive exists and shows its size.

```bash
unzip -l a12c73ad-a9b8-4dcb-93a4-582378d96937.zip
```

`unzip -l` lists the archive contents without extracting them. It reveals `crypto_brevi_moduli/server.py`.

```bash
unzip -p a12c73ad-a9b8-4dcb-93a4-582378d96937.zip crypto_brevi_moduli/server.py
```

`unzip -p` prints the source file directly to the terminal. The important code generates two 110-bit primes and multiplies them into an RSA modulus:

```python
pumpkin1 = getPrime(110)
pumpkin2 = getPrime(110)
n = pumpkin1 * pumpkin2
```

The server then checks that the submitted values are prime and that `p * q == n`. Since 110-bit primes are very small for RSA, the modulus can be factored quickly with SageMath.

## Solver

```python
#!/usr/bin/env python3
import re
import socket
import subprocess
import os
from Crypto.PublicKey import RSA

def factor(n):
    output = subprocess.check_output(
        ["sage", "-c", f"print(factor({n}, proof=False))"],
        text=True,
        env={**os.environ, "HOME": "/tmp", "SAGE_ROOT": "/tmp/brevi-sage", "TMPDIR": "/tmp"},
    )
    return [int(x) for x in re.findall(r"\d+", output)]

def recv_until(sock, marker):
    data = b""
    while marker not in data:
        chunk = sock.recv(4096)
        if not chunk:
            raise EOFError(data.decode(errors="replace"))
        data += chunk
    return data

host = "154.57.164.68"
port = 34479

with socket.create_connection((host, port)) as sock:
    for round_number in range(5):
        data = recv_until(sock, b"-----END PUBLIC KEY-----")
        pem = re.search(
            rb"-----BEGIN PUBLIC KEY-----.*?-----END PUBLIC KEY-----",
            data,
            re.S,
        ).group()

        key = RSA.import_key(pem)
        p, q = factor(key.n)
        print(f"Round {round_number + 1}: p={p}, q={q}")

        sock.sendall(f"{p}\n".encode())
        recv_until(sock, b"q = ")
        sock.sendall(f"{q}\n".encode())

    print(sock.recv(4096).decode(errors="replace"))
```

Run it with:

```bash
python3 brevi_solve.py 154.57.x.x xxxxx
```

This connects to the service, extracts each modulus from the public key, factors it, and submits the two prime factors for all five rounds.

## Flag

```text
HTB{cracking_pumpkins_and_small_rsa_moduli_for_a_living}
```
