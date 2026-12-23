# Usage guide

Search For Organics is a Claude Project skill for evidence-first discovery and verification of certified organic businesses and products.

## 1. Install the skill

1. Create or open a Claude Project.
2. Upload [`searchfororganics-certified-organic-search.skill`](../searchfororganics-certified-organic-search.skill).
3. Paste the instructions from the project README into the Project's instruction field.
4. Ask Claude to begin with a location and, when relevant, a product or sector.

Claude will search live sources; it does not treat the skill's bundled registries or previously seen results as a guarantee of current status.

## 2. Write an effective prompt

Include four details where possible:

- **Location:** city, region/state/province, country, and preferred search radius
- **Category:** crop, livestock, retail, processing, textile, cosmetic, input, or another sector
- **Role:** producer, processor, distributor, retailer, restaurant, or CSA
- **Threshold:** government certification only, recognized PGS accepted, or audit/discovery only

### Examples

```text
Find certified organic vegetable farms within 80 km of Halifax, Nova Scotia.
Use official or accredited sources and list certificate IDs and validity dates.
```

```text
Are these organic claims on example.com verifiable?
Check the named operator, product scope, certifier, and cancellation or suspension records.
```

```text
Find COSMOS ORGANIC cosmetic suppliers near Lyon, France.
Separate verified COSMOS records from shops that merely sell natural cosmetics.
```

If a request lacks both location and category, Claude should ask a brief clarifying question instead of running an overly broad search.

## 3. Understand the evidence tiers

| Tier | What it means | How to read it |
| --- | --- | --- |
| 1 | Official public registry or live official certificate | Strongest available evidence |
| 2 | Accredited certifier or recognized sector-standard directory | Strong evidence, with scope checked separately |
| 3 | Operational recognized PGS or official local participatory system | Valid participatory evidence, not necessarily third-party certification |
| 4 | Exemption, in-conversion status, or partial organic operation | Entity itself may not be fully certified |
| 5 | Marketing claim or red flag | Not evidence of certification |

Do not convert a Tier 4 or Tier 5 result into a verified list item.

## 4. Read a verification result

A useful verified result identifies:

- Operator name and supply-chain role
- Location
- Product or covered service
- Organic standard or label
- Certification body
- Certificate or operator ID
- Certificate scope
- Active status and verification date
- Direct source URL

For PGS results, Claude should identify the PGS name or record and clearly state that the guarantee is participatory rather than third-party.

## 5. Sectors covered

- Food crops and wild crops
- Livestock and dairy
- Honey and apiculture
- Aquaculture
- Processed food and beverages
- Retailers, markets, CSAs, restaurants, and food hubs
- Textiles and fibers
- Cosmetics and personal care
- Fertilizers and farm inputs
- Organic consulting and certification services

Food registries do not automatically cover textiles or cosmetics. The skill routes sector-specific searches to standards such as GOTS or COSMOS.

## 6. Jurisdiction checks

Organic rules vary by country and sometimes by province or state. The skill may need to check:

- A national statutory registry
- An accredited certification body's client list
- Equivalence arrangements for imported or exported goods
- Local organic sales rules
- Sector-specific standards
- Active, suspended, surrendered, revoked, or in-conversion status

For exact requirements, consult the certifying authority or competent authority for the jurisdiction.

## 7. Best practices

- Verify a named operator rather than relying on a farm-name keyword match.
- Check scope: certified crops are not automatically certified for processing or livestock.
- Verify the actual label or product, especially for retailers and restaurants.
- Check the current date; snapshots and annual lists can become stale.
- Cross-check a contradiction or enforcement notice if one appears.
- Save direct source URLs and certificate IDs for audit trails.

## 8. Package structure

```text
searchfororganics-certified-organic-search/
├── SKILL.md
├── README.md
└── references/
    ├── global-registries.md
    └── anti-greenwashing-rubric.md
```

The `global-registries.md` reference routes searches to statutory and sector databases. The `anti-greenwashing-rubric.md` reference defines evidence tiers and the result format.
