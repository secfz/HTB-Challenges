# HTB — Follow The Money

## Challenge Information

- Category: Forensics / Blockchain Investigation
- Difficulty: Easy
- Target: `154.57.x.x:xxxxx`
- Application: CryptoTrace

## Scenario

Investigators discovered a coordinated fake-review campaign funded through cryptocurrency payments. Reddit activity suggested a recurring payment structure, so the objective was to trace the victim payments backward, identify the funding exchange, determine the mixing service, and attribute the wallet to a real person and location.

## Connecting to the challenge

The challenge exposes a web application. It can be opened in a browser or checked from the terminal:

```bash
curl -i http://154.57.x.x:xxxxx/
```

`curl` was used to confirm that the target was serving an HTTP application. The response returned the CryptoTrace frontend.

The JavaScript bundle can also be downloaded for inspection:

```bash
curl -s http://154.57.x.x:xxxxx/assets/index-CC8-MJEM.js -o follow.js
```

The bundle contains the challenge API routes:

```text
/api/start-challenge
/api/track-tool-usage
/api/submit-answer
/api/get-flag
```

## Starting the investigation

The frontend initializes a session with:

```bash
curl -c cookies.txt \
     -X POST http://154.57.x.x:xxxxx/api/start-challenge
```

The response returns a `session_id` and six investigation questions. The flags must be completed in order, from 1 to 6.

## Suspect wallet

The primary suspect wallet shown in the investigation data is:

```text
bc1q7x4a9m2k8j5p3r9s1t6u8v2w7x4z9a1b2c3d4e5
```

The tool workflow requires this address to be searched using the professional analysis tools before answers are accepted.

## Required investigation tools

### Chainalysis

Chainalysis provides entity attribution and identifies the funding exchange.

```bash
curl -b cookies.txt -c cookies.txt \
     -X POST http://154.57.x.x:xxxxx/api/track-tool-usage \
     -H 'Content-Type: application/json' \
     -d '{
       "tool_name": "chainalysis",
       "address_searched": "bc1q7x4a9m2k8j5p3r9s1t6u8v2w7x4z9a1b2c3d4e5"
     }'
```

The analysis identifies the primary funding source as Binance.

### Crystal

Crystal performs network clustering and links the wallet to a suspect identity and geographic pattern.

```bash
curl -b cookies.txt -c cookies.txt \
     -X POST http://154.57.x.x:xxxxx/api/track-tool-usage \
     -H 'Content-Type: application/json' \
     -d '{
       "tool_name": "crystal",
       "address_searched": "bc1q7x4a9m2k8j5p3r9s1t6u8v2w7x4z9a1b2c3d4e5"
     }'
```

Crystal returns a strong correlation with the name `James Mitchell Chen` and the San Francisco area.

### Arkham

Arkham provides additional identity and KYC fragments:

```bash
curl -b cookies.txt -c cookies.txt \
     -X POST http://154.57.x.x:xxxxx/api/track-tool-usage \
     -H 'Content-Type: application/json' \
     -d '{
       "tool_name": "arkham",
       "address_searched": "bc1q7x4a9m2k8j5p3r9s1t6u8v2w7x4z9a1b2c3d4e5"
     }'
```

### Blockscout

Blockscout is used to verify the payment transactions and the victim-payment evidence:

```bash
curl -b cookies.txt -c cookies.txt \
     -X POST http://154.57.x.x:xxxxx/api/track-tool-usage \
     -H 'Content-Type: application/json' \
     -d '{
       "tool_name": "blockscout",
       "address_searched": "bc1q7x4a9m2k8j5p3r9s1t6u8v2w7x4z9a1b2c3d4e5"
     }'
```

### OXT Advanced

OXT is used to identify the privacy/mixing protocol associated with the transaction flow:

```bash
curl -b cookies.txt -c cookies.txt \
     -X POST http://154.57.x.x:xxxxx/api/track-tool-usage \
     -H 'Content-Type: application/json' \
     -d '{
       "tool_name": "oxt",
       "address_searched": "bc1q7x4a9m2k8j5p3r9s1t6u8v2w7x4z9a1b2c3d4e5"
     }'
```

The transaction analysis identifies Wasabi as the mixing protocol.

## Calculating the victim payment total

The evidence terminal lists seven confirmed payments in Investigation Cluster Charlie:

| Transaction | Amount (BTC) |
|---|---:|
| T1-CHARLIE | 0.00234567 |
| T2-CHARLIE | 0.00189234 |
| T3-CHARLIE | 0.00345123 |
| T4-CHARLIE | 0.00278945 |
| T5-CHARLIE | 0.00156789 |
| T6-CHARLIE | 0.00298734 |
| T7-CHARLIE | 0.00387612 |

The total can be verified with Python:

```bash
python3 - <<'PY'
from decimal import Decimal

payments = [
    "0.00234567",
    "0.00189234",
    "0.00345123",
    "0.00278945",
    "0.00156789",
    "0.00298734",
    "0.00387612",
]

print(sum(Decimal(value) for value in payments))
PY
```

Output:

```text
0.01891004
```

`Decimal` was used instead of floating-point arithmetic to preserve the exact BTC precision.

## Investigation answers

After the required tools were used and the evidence was correlated, the six answers were submitted in order:

| Flag | Question | Answer |
|---:|---|---|
| 1 | Primary funding exchange | `Binance` |
| 2 | Total victim payment amount | `0.01891004` |
| 3 | Mixing protocol | `Wasabi` |
| 4 | KYC email | `james.crypto.2024@proton.me` |
| 5 | Real name | `James Mitchell Chen` |
| 6 | Operational coordinates | `37.774929, -122.419416` |

The answers must be submitted sequentially. Attempting to submit a later answer before completing the previous one results in an investigation sequence error.

## Flag

```text
HTB{binance_wasabi_jamesmitchellchen}
```

## Lessons learned

- Blockchain investigations require correlating multiple independent sources.
- Transaction totals should be calculated with exact decimal arithmetic.
- Tool usage was part of the challenge logic; knowing an answer was not enough unless the corresponding evidence tool had been used.
- The transaction flow was: Binance funding → suspect wallet → Wasabi mixing → victim payments/cash-out.
