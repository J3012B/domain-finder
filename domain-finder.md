---
description: Generate creative project name ideas around a topic and check domain availability using api-ninjas.com
argument-hint: <topic>
allowed-tools: [Bash]
---

# Domain Finder

Generate creative project/startup name ideas for the topic: **$ARGUMENTS**

## Instructions

Follow these steps precisely:

### Step 1: Brainstorm Name Ideas

Generate 15 diverse, catchy project/startup name ideas for "$ARGUMENTS". Consider:
- Single invented words (portmanteaus, clipped words)
- Descriptive combos (verb+noun, adj+noun)
- Metaphor-based names (evocative, memorable)
- Action-based names (what the product does)
- Abstract/aspirational names
- Names with common startup suffixes (ly, ify, io, hub, lab, hq)

For each idea, note a 1-sentence description of what it evokes.

### Step 2: Generate Domain Combinations

For each of the 15 names, create these domain variations to check:
- `name.com`
- `get[name].com`
- `[name]app.com`
- `try[name].com`
- `[name]hq.com`

That gives roughly 75 domains total. Keep all lowercase, no hyphens unless truly needed.

### Step 3: Check Domain Availability

For each domain, run this curl command:

```
curl -s "https://api.api-ninjas.com/v1/domain?domain=DOMAIN_HERE" -H "X-Api-Key: YOUR_API_NINJAS_KEY"
```

Check ALL domains. Run them in batches. Extract the `available` field from each JSON response.

Example:
!`curl -s "https://api.api-ninjas.com/v1/domain?domain=example.com" -H "X-Api-Key: YOUR_API_NINJAS_KEY"`

For efficiency, check multiple domains in parallel using a loop, e.g.:
!`for domain in domain1.com domain2.com domain3.com; do echo -n "$domain: "; curl -s "https://api.api-ninjas.com/v1/domain?domain=$domain" -H "X-Api-Key: YOUR_API_NINJAS_KEY" | python3 -c "import sys,json; d=json.load(sys.stdin); print('AVAILABLE' if d.get('available') else f'taken (registered {d.get(\"registrar\",\"unknown\")})')"; done`

### Step 4: Present Report

Format the results as a clear report with two sections:

**AVAILABLE DOMAINS** ✅
List all available domains grouped by base name, with the name's description.

**TAKEN DOMAINS** ❌
List taken domains briefly (just the domain, no details needed).

Highlight the top 5 most promising available domains with a ⭐ and explain why they stand out (memorable, short, clear, brandable).
