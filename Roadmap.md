Please **do not** modify the name of this page ('Roadmap'). SFTI's GitHub infrastructure automations for API versioning releases rely on the structre of this page and its name. For more details see [SFTI GitHub Actions](https://github.com/swissfintechinnovations/.github/wiki/Github-Actions).

---


## 2026

- v4.1.0 - 25. June 26 : minor release adding the new schema PsPensionAndLumpSum.

### Release v4.1.0

This release adds a new schema for a minimal financial analysis concerning pension and lump sum.

- Adding schema PsPensionAndLumpSum
- Extract some definitions in separated schemas to avoid redundant definitions
- Clarify RegularPurchaseMaxAmount description


##

- v4.0.0 - 27. May 26 : major release with breaking changes in Psc and new schemas Psmicro, Psc3A and PscVb.

### Release v4.0.0

This release is taking up inputs from field pilots. It introduces a new pension statement micro schema for special use cases like direct links to pension dashboards. It is also introducing the new schemas for pension statements 3a and vested benefits elaborated together with VVS. And it introduces a first version of AGENTS.md.

- Changes to existing compact statement pension: removing PersonId, adding BirthYearMonth, EmployerInternalId and ProviderId. Improving description for benefit projections.
- Adding schema for pension statement micro. A temporary and highly reduced pension statement containing only key attributes for an anonymous and quick overview. This schema is strictly temporary and not part of the target architecture.
- Adding new compact statements for vested benefits & 3a.
- Added an AI agent instruction .md file.


## 2025

- v3.0.0 - 12. May 25 : major release with small but breaking fixes and updated contributing guidelines

### Release v3.0.0

This release is taking up inputs from field pilots. It also updates the contributing guidelines to be in line with the other common APIs.

- Some changes in required vs. optional
- Get statements as get not post
- Fixed typo in schema definition homeOwnershipWithdrawals
- Updating contributing guidelines
- And some small fixes and additional description texts


##

- v2.0.0 - 31. Mar 25 : second major release with streamlined scope

### Release v2.0.0

This release restructures and streamlines the pension API. It introduces a discovery endpoint for insured persons and removes unused and sensitive endpoints.

- Removed definitions of Directory API and Consent API
- Removed purchase endpoints
- Removed sensitive components disabilityDegree and healthReservations
- Security changed to OAuth2
- Introduced the insured-persons discovery endpoint
- Renamed PensionStatementBasic to PensionStatement
- Added plan endpoint
- Added a contractType field for pension plans
- Added details about the previous year’s retirement capital development
- Added a field for the total amount available to pledge as collateral
- Aligned simulations with PensionStatements
- Introduced common sub‐schema PersonalPensionDetails for both PensionStatement and Policy
- Simplified structure for PensionStatementCompact properties and shortened its name to Psc
- Complied with SFTI naming conventions 2.0 and introduction of source file split redocly bundle


## 2024

- v1.1.0 - 6. Dec 24 : minor release with improvements on compact pension statement

### Release v1.1.0

This release is taking up inputs from field pilots of qr code use cases. The change proposals to the compact statement were reviewed by bvg-digital.

- Adding creation timestamps to pension statement objects
- Reclassification of required/optional attributes
- Removal of all optional attributes from the compact pension statement
- Renaming resource statement-for-qr-code to compact-statements
- Moving definition of PensionStatementCompact from paths to components
- Adding contributing guidelines


##

- v1.0.0 - 4. Jun 24 : first major release

### Release v1.0.0

This is the first major release of the SFTI pension API. It brings several new objects including a pension statement response optimized for QR code wrapping. Note that the simplified structure of the API and adherence to the new SFTI naming conventions come at the cost of several breaking changes.

- Added pensions statement object pensionStatementBasic
- Introducing new endpoint for compact JSON of pensionStatementBasic for QR code wrapping
- Adding employer object to insuredPerson
- Adding object pensionProvider
- Extending interestRates object to also include rates for purchase calculations
- Improving structure of riskBenefits regarding lump sum benefits
- Merging policies.yaml, purchases.yaml and transactions.yaml into pension.yaml
- Adding example values
- Adopted new SFTI naming convention
- Migrating from OpenAPI specification v3.0.1 to v3.1.0


## 2023

- v0.8.0 - 21. Nov 23 : initial release

### Release v0.8.0

We are excited to announce the first release of the SFTI Common API - Open Pension API, Version 0.8.0, marking a significant milestone in our journey towards enhancing digital pension data accessibility in Switzerland. This release builds upon the foundational work of SFTI’s OpenPK working group and the initial API definition by the SFTI member company Acrea. With this release, the initial API definition is fully transitioned to SFTI Common API. As we launch this new chapter on our dedicated GitHub repository, please note that the original OpenPK repository will be decommissioned. The new version does not introduce new features, it incorporates minor adjustments adhering to the SFTI Common API formatting and coding standards (i.e. only minor and no breaking changes). We look forward to your valuable feedback and collaboration in shaping the future of Open Pension in Switzerland.

- add specifications
- add lint workflow
- align specifications to SFTI style guides
- adjust api contact infos
- Apache-2.0 license
- add release workflow


---