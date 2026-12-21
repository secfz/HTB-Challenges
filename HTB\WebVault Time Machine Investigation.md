# HTB — WebVault Time Machine Investigation

## Challenge Information

- Category: OSINT
- Difficulty: Easy
- Target: `154.57.x.x:xxxxx`
- Website: `alexmorgan-reviews.net`

## Scenario

TechCorp's XyloPhone products were receiving consistently negative reviews from `alexmorgan-reviews.net`. The reviews looked legitimate, but the repeated negative sentiment suggested a possible conflict of interest.

The goal was to investigate the website's history using the WebVault Internet Archive and identify Alex Morgan's previous company and position.

## Initial reconnaissance

I first checked the target:

```bash
curl -i http://154.57.x.x:xxxxx/
```

The response showed a React/Vite application titled `WebVault - Internet Time Machine`. The HTML referenced the frontend entry point:

```html
<script type="module" src="/src/main.tsx"></script>
```

I downloaded the entry point and inspected it:

```bash
curl -s http://154.57.x.x:xxxxx/src/main.tsx -o main.tsx
sed -n '1,200p' main.tsx
```

The entry point imported `App.tsx`, so I downloaded that file too:

```bash
curl -s http://154.57.x.x:xxxxx/src/App.tsx -o App.tsx
sed -n '1,200p' App.tsx
```

`App.tsx` imported a component called `FakeArchive`, which contained the archive interface.

## Inspecting the archive component

```bash
curl -s \
  http://154.57.x.x:xxxxx/src/components/FakeArchive.tsx \
  -o FakeArchive.tsx
```

I searched it for archive and snapshot references:

```bash
rg -ni 'snapshot|archive|alexmorgan|timeline' FakeArchive.tsx
```

The component revealed that:

- The default URL was `alexmorgan-reviews.net`.
- Four historical snapshots were available.
- Snapshots could be selected by index.
- The page content was stored in separate `Snapshot` components.

I also downloaded the snapshot metadata:

```bash
curl -s \
  http://154.57.x.x:xxxxx/src/data/archiveData.ts \
  -o archiveData.ts

sed -n '1,220p' archiveData.ts
```

The snapshots were dated:

1. August 15, 2023
2. December 3, 2023
3. January 25, 2024
4. March 18, 2024

The oldest snapshot was the most interesting because it represented the earliest version of the website.

## Downloading all snapshots

```bash
for n in 1 2 3 4; do
    curl -s \
      http://154.57.x.x:xxxxx/src/components/snapshots/Snapshot$n.tsx \
      -o Snapshot$n.tsx
done
```

The loop downloaded all four historical snapshot components.

I then searched them for employment, company, and marketing-related information:

```bash
rg -ni 'former|company|position|marketing|RivalTech|TechCorp' Snapshot*.tsx
```

The first snapshot contained the key text:

```text
Hi! I'm Alex Morgan, former RivalTech Marketing Specialist.
```

Another paragraph explained that Alex had spent three years in RivalTech's marketing department and had disagreed with how the company positioned products against competitors.

## Connecting the evidence

The later snapshots presented Alex as a technology reviewer and eventually as the owner of a professional review service. The current website claimed that the reviews were honest and unbiased.

However, the oldest snapshot preserved Alex's original biography. It clearly identified:

- Former company: `RivalTech`
- Former position: `Marketing Specialist`

This provided a plausible explanation for the consistently negative reviews of TechCorp products: Alex had previously worked for a competing technology company in a marketing role.

## Flag format

The challenge expects the answer in this format:

```text
HTB{Former_Company_Position}
```

Replacing the placeholders with the information found in Snapshot 1 gives:

```text
HTB{Former_RivalTech_Marketing_Specialist}
```

## Flag

```text
HTB{Former_RivalTech_Marketing_Specialist}
```

## Command summary

```bash
# Check the target application
curl -i http://154.57.x.x:xxxxx/

# Download the React entry point
curl -s http://154.57.x.x:xxxxx/src/main.tsx -o main.tsx

# Inspect the application structure
curl -s http://154.57.x.x:xxxxx/src/App.tsx -o App.tsx

# Download the archive component
curl -s http://154.57.x.x:xxxxx/src/components/FakeArchive.tsx \
     -o FakeArchive.tsx

# Download snapshot metadata
curl -s http://154.57.x.x:xxxxx/src/data/archiveData.ts \
     -o archiveData.ts

# Download all historical snapshots
for n in 1 2 3 4; do
    curl -s http://154.57.x.x:xxxxx/src/components/snapshots/Snapshot$n.tsx \
         -o Snapshot$n.tsx
done

# Search for the relevant historical information
rg -ni 'former|company|position|marketing|RivalTech|TechCorp' Snapshot*.tsx
```

## Lessons learned

- Historical website snapshots can reveal information removed from the current version.
- Frontend source files often expose the data used by a challenge interface.
- In OSINT investigations, the oldest snapshot is frequently the most valuable.
- A person's former employer and job title can explain otherwise suspicious review patterns.
