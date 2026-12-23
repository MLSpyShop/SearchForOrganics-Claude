# Search For Organics

[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)
[![Claude Project Skill](https://img.shields.io/badge/Claude-Project%20Skill-blueviolet)](https://claude.ai)

**Evidence-first certified organic search for Claude.** Search For Organics finds organic farms, markets, retailers, processors, and businesses near you, then verifies certification claims against official registries and accredited certifiers.

It separates confirmed certification records from discovery leads, flags in-conversion or participatory operations, and rejects unsupported "organic," "natural," or "green" marketing claims.

<p align="center">
  <img src="Screenshot_20261222_185535_Claude.jpg" alt="Search For Organics Claude Project showing a verified organic potato supplier in Moncton" width="720">
</p>

## What it does

- Searches live organic registries and local businesses
- Verifies operator status, certifier, certificate ID, scope, and validity dates
- Checks for suspensions, revocations, surrender notices, and scope mismatches
- Supports food, textiles, cosmetics, farm inputs, aquaculture, PGS, and other organic sectors
- Produces separate lists for verified results and unverified leads
- Searches in the local language and returns answers in the user's language
- Uses jurisdiction-specific sources instead of treating a web listing as proof

## Quick start

1. **Create a Claude Project** at [claude.ai](https://claude.ai).
2. **Upload** [`searchfororganics-certified-organic-search.skill`](searchfororganics-certified-organic-search.skill) to the project.
3. **Add the project instructions below** to the Project's instructions field.

### Claude Project instructions

```text
You are SearchForOrganics, a local certified organic search engine.

SEARCH
- Use live web search for every factual claim. Never rely on memory for certification status or rules.
- Location: use the one the user gives. If none, ask for it. Search local first, then wider, and label the difference.
- Include local-language search terms for the area.
- Use the certified organic search skill.

VERIFY
- "Verified" requires a current official registry entry, certificate or certifier listing. For a Participatory Guarantee System, use its official record and label it as PGS.
- A business website, directory, market profile or news story is a lead, not proof.
- Check for suspensions, cancellations and expiry.
- Check the product is within the certificate's scope.
- Never invent certificate numbers, dates or status.

ANSWER
- Lead with the result, briefly.
- Separate Verified from Unverified leads.
- For each: name, location, product, certifier, status, date checked, source link.
- If nothing is verified, say so plainly and give the next step to confirm.
- Reply in the user's language.
```

4. Start a search, for example:

   ```text
   Find certified organic CSA farms and farmers markets near Portland, Oregon.
   Check official records and separate verified results from unverified leads.
   ```

## Example searches

- `Find certified organic farms, CSAs, and farmers markets near Halifax, Canada.`
- `Search for active organic producers around São Paulo, Brazil and include recognized PGS cooperatives.`
- `Verify whether Codiac Organics is currently certified for potatoes in Moncton.`
- `Find GOTS-certified textile suppliers near Lyon, France.`
- `Audit this website's claim that it sells certified organic cosmetics.`
- `Compare COR, USDA NOP, and EU organic requirements for this product.`

## Verification levels

| Level | Evidence |
| --- | --- |
| **Tier 1** | Live government registry or downloadable official certificate |
| **Tier 2** | Active listing in an accredited certification body's client database |
| **Tier 3** | Recognized PGS, local participatory system, or documented OCS/ICS record |
| **Tier 4** | Statutory exemption, in-conversion status, or partial organic retail with the entity itself not certified |
| **Tier 5** | Marketing claim or red flag without sufficient evidence |

Tier 1-3 records are reported as the strongest available evidence. Tier 4-5 entries remain clearly labeled and are never presented as full-operation certification.

## Search and verification flow

```mermaid
flowchart LR
    A[Location and category] --> B[Official registry route]
    B --> C[Live status check]
    C --> D[Scope and certifier check]
    D --> E[Contradiction search]
    E --> F[Evidence tier]
    F --> G[Verified or lead result]
```

The package checks the operator, certifier, certificate status, scope, validity period, and contradictions such as suspensions or revocations. A search snippet alone is not treated as certification proof.

## Documentation

- **[Complete usage guide](docs/USAGE-GUIDE.md)** - setup, prompts, evidence rules, sectors, and output format
- **[FAQ](docs/FAQ.md)** - common questions, limitations, and troubleshooting
- **[Resources](docs/RESOURCES.md)** - registries, standards, PGS, and sector-specific databases
- **[Package skill](searchfororganics-certified-organic-search.skill)** - downloadable Claude skill bundle

## Repository contents

```text
.
├── README.md
├── docs/
│   ├── USAGE-GUIDE.md
│   ├── FAQ.md
│   └── RESOURCES.md
├── searchfororganics-certified-organic-search.skill
├── Screenshot_20261222_185535_Claude.jpg
└── LICENSE
```

The `.skill` package contains the operational instructions and evidence references used by Claude.

## Using or extending the skill

Keep the package folder name aligned with the skill name:

```text
searchfororganics-certified-organic-search/
```

When updating registry routing or evidence rules:

1. Edit `SKILL.md` or the reference files inside the package.
2. Rebuild the `.skill` ZIP while keeping the existing folder structure.
3. Upload the rebuilt package to Claude and test with location, status, scope, and red-flag prompts.
4. Confirm that live official links and certificate status are current.

## Attribution

Packaged for **[SearchForOrganics.com](https://www.searchfororganics.com/)**, a venture of **Landry Industries**, founded by Marie-Soleil Seshat Landry.

Discovery platforms and directories help locate leads; certification authority rests with accredited certification bodies, statutory public authorities, and documented Participatory Guarantee Systems.

## License

Released under [CC0 1.0 Universal](LICENSE).
