# Frequently asked questions

## What does "verified" mean?

Verified means Claude found a current official registry entry or live certificate and matched the operator, certifier, scope, status, and validity period. A company website, search snippet, social post, or local directory alone is not verification.

## Can Claude verify every organic claim?

No. Some registries are inaccessible to live parsing, require interactive searches, do not publish complete operator data, or only update periodically. In that case, Claude should identify the official source and provide a direct check method instead of claiming verification.

## What is the difference between PGS and third-party certification?

A Participatory Guarantee System is a locally accountable, peer-based assurance system. It can be appropriate for local short supply chains, but it is not automatically equivalent to a statutory third-party certification or an export-standard certificate. Claude labels PGS evidence separately.

## Does a retailer carrying organic products count as a certified retailer?

Not automatically. The store may carry certified organic SKUs while the store itself is not a certified organic handler or restaurant. The skill reports the exact scope and clearly distinguishes partial retail from whole-operation certification.

## Does a certified organic farm cover every product it sells?

No. Certification scope matters. Crops, livestock, processing, handling, wild harvest, feed, and distribution may have separate scope entries or certificates.

## Can the skill verify organic textiles and cosmetics?

Yes, but it routes to sector standards such as GOTS and COSMOS instead of assuming food databases apply. It also distinguishes labels such as `COSMOS ORGANIC` and `COSMOS NATURAL`.

## How current is a search result?

Only as current as the source retrieved for that search. Claude should show the verification date and any certificate validity period. Certification databases and certificates can change after a record is found.

## What if no official record is found?

Claude should say plainly that verification could not be completed and show unverified leads separately. It should identify the registry or certifier that would need checking and avoid turning absence of a record into proof of non-compliance.

## What should I do if the location is unclear?

Provide a city or region and country. If the location is genuinely missing, the skill should ask before broadening the search.

## Does a name, organic-sounding brand, or green logo prove certification?

No. Brand names can contain "organic," "bio," "natural," or "eco" without certification. Logos, badges, and marketing copy must be matched to a verifiable certificate and scope.

## Can I use Search For Organics for legal or regulatory decisions?

Use it as an evidence-search aid, not as legal advice or an authoritative certification determination. Confirm high-stakes claims with the relevant certifier or statutory authority.

## Can I share or modify the skill?

The repository's license is CC0 1.0 Universal. Preserve source attribution and current evidence standards when creating derivatives. A derivative result should still verify current status rather than inherit a stale status from the package.
