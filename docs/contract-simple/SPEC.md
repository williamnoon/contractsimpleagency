# Contract Simple

Specification for the product Will (williamnoon) described on 15 December 2026. This file is the source of truth for coding agents. It is a design, not a deployment.

Contract Simple makes a written contract the easy path, so commerce is pre-negotiated, fair (maʿrūf), and easy to audit. The stated ground is the Qur'anic command to write transactions down (al-Baqarah 2:282). This software does not issue a fatwa. A qualified person still reviews templates before they are offered as Shariah-compliant. Until that review, the software enforces the conservative rules in this spec and labels every template `review: pending`.

The build target is one Vercel Eve application with three parts:

1. A Contracts API whose money math is deterministic.
2. A chat UI where people draft, negotiate, and sign.
3. Hosting that can later use `contractsimple.chat`, after the domain situation in section 3 is resolved by a person. This spec does not change DNS and does not deploy.

The product is a new Eve app. It is not an Agency Swarm agency, and it is not a feature bolted onto Taʿaam or FAM.

## 1. Decisions

These are the choices an implementer should follow. Alternatives are named so a later change is deliberate.

| Topic | Choice |
| --- | --- |
| Runtime | One Next.js app on Vercel, with Eve mounted by `withEve`. The chat uses `useEveAgent` against `/eve/v1`. The Contracts API is Next route handlers under `/api/contracts`. |
| Why not Vite | Taʿaam already runs Eve beside Vite. Contract Simple needs a durable HTTP API with its own auth and an append-only ledger. Next route handlers keep that API in the same deployment as `/eve/v1`. A Vite port is allowed later if it serves the same API and the same Eve channel. |
| Why not Agency Swarm | This repository is an Agency Swarm template. Will asked for the current Vercel Eve framework. Leave `example_agent/` alone. |
| System of record | Postgres (Neon is already how Taʿaam and FAM store data). Eve session state may hold the active contract id. It does not hold balances. |
| Money | Integer bits. A bit is 1/8 of a dollar. No floats anywhere in amounts, shares, or votes. |
| Signatures | A party signs the SHA-256 of one immutable version. This is an audit consent, not a claim that the signature meets ESIGN, UETA, or state notary rules. |
| Chain | Off. An optional adapter may mirror unit holdings later. Default `enabled: false`. |
| Model arithmetic | Forbidden. Tools call `lib/bits` and `lib/contracts`. The model quotes stored figures and does not invent them. |

Eve references below were checked against eve.dev on 15 December 2026: `defineAgent` (`eve`), `defineTool` (`eve/tools`), skills under `agent/skills/`, the default HTTP channel at `/eve/v1` (`eve/channels/eve`), `useEveAgent` (`eve` frontend guide), and the Postgres workflow world (`@workflow/world-postgres`) for sessions that must survive more than one instance. Before writing Eve code, read `node_modules/eve/docs/` for the installed version and follow that when it differs from this paragraph.

## 2. What lives in this repository

`williamnoon/contractsimpleagency` is the Agency Swarm GitHub template (Docker, `agency.py`, `example_agent/`). It is the handoff point for this spec and for `ISSUES.md`. The Eve application is a new repository, named in issue 1. Do not turn the example agents into Contract Simple.

## 3. Research record (15 December 2026)

### 3.1 Domain

Checked from this environment with DNS queries, HTTPS, and the Identity Digital RDAP service. Nothing was changed.

**`contractsimple.chat` resolves. It does not serve Contract Simple.**

| Check | Result |
| --- | --- |
| Live NS | `ns1.lander.d.parity.domains`, `ns2.lander.d.parity.domains` |
| Live A (apex and `www`) | `104.219.250.37`, `203.161.32.252` |
| HTTPS | `200` from nginx. The HTML is a Namecheap parking page. The visible heading is "Domain registration has expired." It tells the owner to renew in a Namecheap account. The page loads `https://lander.parity.domains/js/pa-6FZUe2Iv3m6Yx_KBS2sv2.js`. |
| MX and TXT | No records returned |
| Registry RDAP | LDH `contractsimple.chat`. Status: `client transfer prohibited`, `auto renew period`. Registration `2025-11-18T01:38:05.91Z`. Expiration `2027-11-18T01:38:05.91Z`. Last changed `2026-11-18T01:39:31.654Z`. RDAP nameservers: `dns101.registrar-servers.com`, `dns102.registrar-servers.com`. Registrant fields are redacted. |
| Vercel | Not in the domain list for the team "William Nunn's projects". That team does include `fam.autos` (Vercel nameservers, renew enabled) and `taaam.shop` (external, verified). |

The registry record and the live site disagree. RDAP says the name is inside an auto-renew period and lists Namecheap registrar nameservers through 18 November 2027. Live DNS is delegated to a Parity lander, and that lander says the registration has expired. A person has to open the Namecheap account and see which of those is current before any Vercel nameserver change. This spec stops there.

Close variants checked the same day:

| Name | DNS | HTTP |
| --- | --- | --- |
| `contract-simple.chat` | NXDOMAIN | |
| `thecontractsimple.chat` | NXDOMAIN | |
| `simplecontract.chat` | NXDOMAIN | |
| `contractsimple.dev` | NXDOMAIN | |
| `contractsimple.com` | SERVFAIL. `1.1.1.1` reported no reachable authority (`EDE 22` at the delegation). | Not established |
| `contract-simple.com` | NXDOMAIN | |
| `contractsimple.app` | NS1 nameservers. A `18.208.88.157`, `98.84.224.111`. SOA mailbox `domains+netlify.netlify.com`. | `200` from Netlify. Not this product. |
| `contractsimple.io` | `ns55`/`ns56.domaincontrol.com`. A `3.33.130.190`, `15.197.148.33`. | No HTTP response in the check. |
| `contractsimple.ai` | Cloudflare nameservers. A `75.2.60.5`, `99.83.231.61`. | `200` from Netlify. Not this product. |
| `contracts.chat` | `ns1`/`ns2`/`ns3.websupport.sk`. A `92.60.51.126`. | Not inspected. Different operator. |
| `fam.autos` | `ns1`/`ns2.vercel-dns.com`. A `216.150.16.1`, `216.150.16.129`. | Will's Vercel team. The FAM funder app. |
| `taaam.shop` | A `216.150.16.1`, `216.150.1.1` (Vercel anycast). | Will's Vercel team, external DNS. |

`contractsimple.app`, `contractsimple.io`, `contractsimple.ai`, and `contracts.chat` answer for other sites. They are not candidates.

### 3.2 Repositories

GitHub access was the Cursor connection for `williamnoon` (user id 10051331). `GET /user/repos` with `per_page=100` returned 77 repositories, so that page is the full visible list. Private repos in that list were readable. GitHub code search returned `total_count: 0` and `incomplete_results: true` for targeted queries, so file trees and direct file reads were used instead of search.

There is no repository named `fam.autos`. The car product is `williamnoon/friendsandmore`. Its constitution maps `apps/fam` to fam.autos, `apps/funding` to funding.fam.autos, and `apps/dealers` to dealers.fam.autos.

**Read closely**

| Repo | Visibility | What it actually contains |
| --- | --- | --- |
| `williamnoon/contractsimpleagency` | public | This template. One commit. Not a contract product. |
| `williamnoon/baytulmaal` | private | Baitul Mal prototype on mock data. `README.md` (current) describes fractional ownership through ijarah, mudaraba, and lease-to-own. `types/contracts.ts` has `Ijaara`, `Mudaraba`, and `Ijaara Mumtahina`, with `expectedReturn: number` on mudaraba. `PROJECT.md` is an older ValueToken pitch: `$VT`, VT-Stake "up to 125% APY", yield farming. `Abadaa/projects/baytulmaal.html` says that APY document must not be treated as current truth. Nothing is live and no money is accepted. |
| `williamnoon/ta-aam` | private | Masjid market, two doors (family pickup, kitchen supply). Eve agent at `agent/agent.ts` (`defineAgent`, model `openai/gpt-5.4-mini`) and `agent/channels/eve.ts`. Money is integer cents in `src/lib/market/money.ts`. No contracts module. Branches on 15 December 2026: `main` and `cursor/ta-aam-v2-7f78` (same SHA `2b62a32`), plus two already-merged fix branches. Pull requests: #1 (Vercel build fix, merged) and #2 (missing photos, merged). No contracts pull request was visible. |
| `williamnoon/friendsandmore` | private | FAM car funding. Homepage `https://friendsandmore.vercel.app`. Gifts and "investments" with `ownership_percentage` stored as numeric. `packages/shared/src/types.ts` tokenizes each vehicle as `totalSupply: 1000` with `unitPrice = allInPrice / 1000` in `number`. `specs/004-algorand-gift-asa/spec.md` (draft, 2026-03-10) is diminishing musharaka on Algorand: 1,000 frozen ASA units, 5% sponsor reserve with zero capital, buyback burns, usage fee described as ijarah from a market lease rate, sale at 67% supermajority. `DealSnapshot.annualProfitRate` is a promised-rate field. Dealers sign through DocuSeal. Constitution principle: database access is server-side only. |
| `williamnoon/famdao` | private | Earlier whitepaper: FAMT / APT / PST / AT, staking, secondary markets, DEX listings. Superseded in tone by the friendsandmore spec. Do not implement this token set. |
| `williamnoon/contractsimple` | private | Gemini AI Studio app, last push 2026-01-21. Chat, contract viewer, variable locks, share token. `execution/templates.ts` has Wasiyyah, Nikah, Musharaka, Qard Hasan. `GEMINI.md` describes a DOE split: directives, an orchestrator, and deterministic execution. SCAF (an internal capital pool) is part of that pitch and is out of scope here. |
| `williamnoon/easycontracts` | private | Earlier ContractSimple.ai education site (Vite, Supabase, Stripe, Claude). `contract-types-reference.md` lists 18 types. `docs/contract-data-spec.md` stores amounts as JSON numbers. Pricing copy in that repo is not part of this product. |
| `williamnoon/Abadaa` | private | Forever / Abadaa Research shell. Forever is the company-building layer; Abadaa is the research lens. Portfolio pages include Contracts, FAM, and Baytulmaal. `content/research-economics-of-forever.md` is about a horizon longer than an exit. It does not offer an investment. Guardrail in the README: participation is not equity unless a specific project says so under the right structure. |

**Seen in the account list, not read file by file.** They are real repos. They were not needed once the sources above were open: `lingual`, `bookmoney-ibrahim`, `Will`, `stuck.builders`, `dumai`, `netrep-xyz`, `power-os`, `mock-google-business-profile-api`, `cumulative-quranic-lexicon`, `netrep.xyz`, `prize-printer`, `harun-robosim`, `chulocoin`, `Yahya.gold`, `Moringa4u`, `carrto` ("car rto"), `Yahya-s-gold`, `amerit-ai-solutions-case-study`, `Salawaat`, `musa-HMF`, `viralcar`, `aj-is-ai`, `hustle-ai`, `braingang`, `even-an-ayah-bolt`, `cryptobots`, `evenanayah2`, `ptahstreams`, `Livewebinar`, `sb1-g1mgh95m`, `evenanayah`, `deeni`, `agent-Adam-mcp`, `masjidOS`, `futureself`, `gobee`, `multi-product-funnel`, `inventoryanywhere`, `carpools`, `moneyhouse`, `viralcars`, `artydms`, `project`, `chulobot-fastapi`, `ghl-dms`, `Flowise`, `commandrto`, `streamlit-example`, `gatsby-starter-default`, `CarRTO-gatsby`, `kanen-v0.5`, `backoffice`, `AssetManager`, `TMS`, `CarRTO-dms-meteor-react`, `gatsby-starter-netlify-cms`, `svelte-starter`, `svelteapp`, `kanen`, `carrtosite`, `carrto-blog`, `imageclassifier`, `whistlebit-meteor`, `whistlebits`, `dealerSites`, `whistleBit`, plus `dynamous-community/archon-software-factory`, `dynamous-community/.github`, and `whistlebots/kanen`.

`carrto`, `CarRTO-*`, `viralcar` / `viralcars`, `artydms`, `commandrto`, `dealerSites`, and `TMS` are older car-dealer or rent-to-own projects. The current car-deal model to unitize is friendsandmore, not those trees.

**Not visible**

- A repo named `fam.autos`, `fam-autos`, or `friends-and-more` other than `friendsandmore`.
- A Taʿaam contracts branch or pull request. If a parallel agent has not pushed, it was not in the remote on this date.
- File contents of the "seen, not read" list, except names and descriptions returned by the repo API.
- Code-search hits. The search index answered empty and incomplete.
- RDAP registrant identity (redacted).
- A working `contractsimple.com` delegation.

### 3.3 Keep, and do not copy

Keep:

- The job: write the deal down before money or goods move.
- Eve as the durable conversational runtime, already used by Taʿaam (`agent/agent.ts`, `/eve` channel).
- Integer money, which Taʿaam already does in cents. Contract Simple uses bits, with the cent bridge in section 5.
- FAM's split of one vehicle into 1,000 units, frozen (non-transferable unless the contract says so), and a coarser vote than the ownership unit.
- FAM's separation of a usage fee from a buyback of units, and the rule that a usage fee is written as an amount, not as a rate on capital (`specs/004` FR-021).
- The old Contract Simple idea that clause text and money math are code, while the model only routes (`GEMINI.md` execution layer; `execution/templates.ts`).
- Islamic contract names as templates, not as free-form essays.
- DocuSeal as a later export for people who already sign FAM dealer paper. It is not the v1 signature store.
- Abadaa's split between a thing that is used up now and a thing that is meant to keep giving.

Do not copy:

- ValueToken, `$VT`, staking, 125% APY, yield farming (`baytulmaal/PROJECT.md`).
- `expectedReturn` on mudaraba (`baytulmaal/types/contracts.ts`).
- `annualProfitRate`, float `unitPrice`, and `allInPrice / 1000` (`friendsandmore` types).
- The 5% sponsor reserve taken with zero capital (FAM ASA spec FR-005). A share of the asset follows capital actually paid, in units. A manager's reward, if any, is a ratio of actual profit or a fixed fee in bits. It is not equity printed for free.
- FAM DAO's staking tokens and DEX roadmap.
- JSON numbers for money (`easycontracts/docs/contract-data-spec.md`).
- Late fees that grow with the balance. Hardship on a qard is a delay or a forgiveness, in the spirit of 2:280, recorded as an event. It is not a charge.
- Any field, template sentence, or API example that says interest, APY, yield, guaranteed return, or promised profit.

## 4. Architecture

```text
Browser
  chat panel ---- useEveAgent ---- /eve/v1 ---- Eve session
  contract panel -- fetch -------- /api/contracts ---- lib/contracts
                                                     |-- lib/bits
                                                     |-- Postgres ledger
                                                     |-- template registry

Eve tools call lib/contracts. They do not open their own SQL for money.
```

Suggested tree for the new app (issue 1 creates it; this repo only documents it):

```text
agent/agent.ts
agent/instructions.md
agent/channels/eve.ts
agent/tools/create_draft.ts
agent/tools/propose_revision.ts
agent/tools/record_signature.ts
agent/tools/record_event.ts
agent/tools/export_audit.ts
agent/skills/draft-contract/SKILL.md
agent/skills/negotiate/SKILL.md
agent/skills/shariah-limits/SKILL.md
lib/bits/bits.ts
lib/bits/ratio.ts
lib/contracts/model.ts
lib/contracts/templates/
lib/contracts/ledger.ts
lib/contracts/export.ts
lib/contracts/token-adapter.ts
app/api/contracts/...
app/(chat)/page.tsx
db/migrations/0001_contracts.sql
```

`agent/channels/eve.ts` uses `eveChannel` with `vercelOidc()` and `localDev()`, matching the current Eve HTTP channel guide. The Contracts API accepts the same signed-in principal. A party who has only been invited is a row with `status: invited` and cannot sign until they authenticate as that party.

Eve session durability: for a single local process the default world is enough. Before more than one server handles sessions, set `experimental.workflow.world` to `@workflow/world-postgres` and `WORKFLOW_POSTGRES_URL`, and run that package's bootstrap, as in the Eve workflow-worlds guide. The contract ledger uses the application `DATABASE_URL` and its own migrations. It does not share tables with the workflow world.

The model is chosen at scaffold time from the AI Gateway catalog and recorded in `agent/agent.ts`. Taʿaam currently pins `openai/gpt-5.4-mini`. That pin is a precedent, not a requirement. Money results must be identical under any model because the tools compute them.

### 4.1 What the agent is allowed to do

The agent helps people name the contract type, fill parties, explain a stored term in plain language, and ask for a signature. Every write is a tool call that the person confirms. The tool rejects the call unless the principal is a party to that contract (or the creator of a draft).

The agent reads amounts from tool results. If a tool fails, it says so. It does not estimate a price, a share, or a vote.

### 4.2 What the API is

The API is the only writer of the ledger. The chat panel and a future Taʿaam or FAM server call the same routes. FAM's constitution still applies on the FAM side: the browser does not receive `DATABASE_URL`.

## 5. Bits, units, and ratios

### 5.1 The bit

A bit is one eighth of a dollar. Two bits are a quarter.

| Bits | Canonical display | Everyday reading |
| ---: | --- | --- |
| 1 | `$0.125` | one bit |
| 2 | `$0.250` | a quarter ("two bits") |
| 8 | `$1` | one dollar |
| 96 | `$12` | twelve dollars |
| 100 | `$12.500` | twelve dollars and fifty cents |

Store bits as an integer (`bigint` in TypeScript, `numeric` with scale 0 in Postgres, or `bigint`). JSON fields that are bits are strings of digits, optional leading minus, no decimal point (`"100000"`). A JSON number is a 400 error on any money, unit, or vote field. This avoids the JavaScript safe-integer limit and forbids `12.5`.

Display without floating point. Divide by 8 with integer division. When the remainder is 0, the canonical string is `$` plus the dollar count (`$12`, `$1`). When the remainder is 1 through 7, append a dot and three digits from this table:

```text
remainder 1   2   3   4   5   6   7
digits    125 250 375 500 625 750 875
```

So 2 bits is `$0.250` and 100 bits is `$12.500`. Tests assert these strings. The renderer must not divide by 8 in floating point.

Negative bits are allowed only on a reversing event (a correction). A price, a capital contribution, and a unit count are zero or positive.

### 5.2 Cents, and Taʿaam

Taʿaam stores integer cents. One bit is 12.5 cents, which is not an integer cent. The smallest amount that is both an integer bit-count and an integer cent-count is 2 bits, which is 25 cents.

An integer-cent amount converts to bits only when `cents % 25 === 0`. Then `bits = cents * 2 / 25`, and the division is exact. Equivalently, whole dollars are `dollars * 8` bits, and each extra quarter is 2 bits.

| Cents | Bits | Allowed |
| ---: | ---: | --- |
| 100 ($1) | 8 | yes |
| 1250 ($12.50) | 100 | yes |
| 1050 ($10.50) | 84 | yes |
| 1010 ($10.10) | | no, restated before a contract stores it |
| 1 | | no |

Taʿaam catalog rows stay in cents until a contract is cut. The contract stores bits. A price that fails the rule is rejected with the offending cent amount, not rounded.

### 5.3 Ratios

A ratio is `{ "n": "<bigint>", "d": "<bigint>" }` in lowest terms, `d > 0`. Build it with integer gcd. Never store a percentage as a number.

Profit ratios on a mudaraba or musharaka must sum to `1/1` across the parties who share profit. Loss ratios on a musharaka must equal each party's capital ratio (units contributed over units outstanding, or bits contributed over bits of capital). The API checks both before a version can be signed. Loss does not follow the profit ratio when the two were negotiated apart, which is the usual musharaka rule this product encodes.

A mudaraba has no expected, target, or indicative profit field.

### 5.4 Units of a deal

A deal may be split into `N` units (`N >= 1`, integer). Each unit is the fraction `1/N` of the whole. `N` is not a token supply until the adapter in section 12 is turned on. Until then, units are rows.

```text
whole_bits           integer bits for 100% of the deal
unit_count           N
unit_price_bits      whole_bits / N    only stored when the division is exact
unit_price_ratio     { n: whole_bits, d: N } reduced, always stored
```

If `whole_bits` is not divisible by `N`, the product still accepts the deal. Holdings are integer unit counts. A party's bit entitlement is the integer division `(whole_bits * units) / N`, and the remainder `(whole_bits * units) % N` stays attributed to that holding as an undistributed-bit remainder. Summing entitlements plus remainders must equal `whole_bits`. Remainders are not given to the platform to "round it off." FAM's old rule that a leftover token goes to the platform is rejected.

A holding of `u` units is worth the rational `(u/N)` of the asset. That identity is exact even when the bit price per unit is not an integer.

### 5.5 Governance units

Ownership units and voting units are different integers. A contract sets `units_per_vote` (`>= 1`). A holding's votes are `floor(units_held / units_per_vote)`. Leftover ownership units stay on the holding and start to vote only when further units make another full vote. Votes are recomputed from the holding. They are not a second token that can drift.

A proposal stores a threshold as a ratio, default `67/100` for a sale or dissolution (the FAM supermajority, written as a ratio). A party casts one ballot per proposal: an integer `yesVotes` with `0 <= yesVotes <=` that party's current votes. Anything they do not cast as yes is an abstention. A second ballot by the same party on the same proposal is a 409. The proposal passes when:

```text
yes_votes * threshold.d >= threshold.n * vote_supply
```

`yes_votes` is the sum of the ballots. `vote_supply` is `floor(unit_count / units_per_vote)` for the whole deal, not the number of votes cast. Abstaining does not lower the bar. There is no separate no-vote that changes the inequality. All of this is integer arithmetic. With a supply of 100 and a threshold of `67/100`, the test is `yes_votes >= 67`.

Use a coarse `units_per_vote` so people are not asked to vote one car-slice at a time. The worked example uses 10 ownership units per vote.

## 6. Data model

Identifiers are ULIDs or UUIDs. Timestamps are `timestamptz`. There is no `UPDATE` and no `DELETE` on `versions`, `signatures`, or `events`. A mistake is a new event of type `correction` that names the earlier event id. Application roles used by the API should not have update or delete on those three tables.

### 6.1 `contracts`

| Column | Meaning |
| --- | --- |
| `id` | |
| `template` | Registry key, section 8 |
| `horizon` | `dunya` or `akhirah` |
| `status` | `draft`, `negotiating`, `awaiting_signatures`, `active`, `completed`, `cancelled` |
| `title` | Plain language |
| `created_by` | Principal id |
| `created_at` | |
| `current_version_id` | Nullable until the first version |

### 6.2 `parties`

| Column | Meaning |
| --- | --- |
| `id` | |
| `contract_id` | |
| `role` | Template-defined (`capital_partner`, `manager`, `lessor`, `lessee`, `seller`, `buyer`, `lender`, `borrower`, `supplier`, `host`, `supporter`, …) |
| `display_name` | |
| `email` | Invite target |
| `principal_id` | Null until they authenticate |
| `status` | `invited`, `joined`, `removed` |
| `must_sign` | Boolean |

Removing a party after any signature is a new version plus a `party_removed` event, not a silent edit.

### 6.3 `versions`

Immutable snapshot.

| Column | Meaning |
| --- | --- |
| `id` | |
| `contract_id` | |
| `parent_version_id` | Null on the first |
| `number` | 1, 2, 3, … per contract |
| `canonical_json` | The bytes that were hashed. UTF-8, object keys sorted, no insignificant whitespace |
| `canonical_markdown` | Human rendering of that same snapshot |
| `content_hash` | Lowercase hex SHA-256 of `canonical_json` |
| `whole_bits` | Nullable when the template has no price yet |
| `unit_count` | Null when the deal is not unitized |
| `units_per_vote` | Null when there is no vote |
| `created_by` | |
| `created_at` | |

`canonical_json` includes template, horizon, parties, terms, unitization, and the list of profit and loss ratios. It excludes signatures and events. Those bind to the hash from the outside.

A version that fails the ratio checks, the bit parser, or the template's required terms is not stored.

### 6.4 `terms`

Terms live inside `canonical_json` under `terms`, validated by the template's schema. Common shapes:

- Money: bit-string.
- Count: integer string (goods, months, units).
- Date: `YYYY-MM-DD`.
- Ratio: `{n, d}` strings.
- Asset: `{ name, kind, identifier }` where identifier is a VIN, an address, or a catalog sku. No float appraisal.

Templates list required keys. Unknown keys are rejected in v1 so a model cannot smuggle `apy`.

### 6.5 `signatures`

| Column | Meaning |
| --- | --- |
| `id` | |
| `version_id` | |
| `party_id` | |
| `principal_id` | |
| `content_hash` | Must equal the version hash |
| `statement` | Fixed sentence: "I agree to version `<id>` with hash `<hash>`." |
| `signed_at` | |

One signature per `(version_id, party_id)`. Signing an older version after a newer one exists is rejected. When every party with `must_sign` has signed the current version, status becomes `active` if it was `awaiting_signatures`. A later amendment is a new version. The contract returns to `negotiating` until that version is signed. The old version and its signatures remain.

### 6.6 `events`

Append-only performance log.

| Column | Meaning |
| --- | --- |
| `id` | |
| `contract_id` | |
| `version_id` | The version that authorized the event |
| `type` | See below |
| `payload` | JSON. Bit amounts are strings |
| `actor_principal_id` | |
| `created_at` | |
| `corrects_event_id` | Null, or the event this row corrects |

Event types in v1: `draft_created`, `version_proposed`, `party_invited`, `signature_recorded`, `activated`, `payment` (bits), `delivery` (integer quantity), `unit_transfer` (integer units, bits paid), `usage_fee` (bits, for a named period), `vote_opened`, `vote_cast` (integer votes), `vote_closed`, `hardship_delay`, `forgiveness` (bits of principal forgiven), `completed`, `cancelled`, `correction`, `exported`.

A `payment` or `unit_transfer` on a contract that is not `active` is rejected. Vote math uses section 5.5 and writes the integer result into `vote_closed`.

### 6.7 Holdings

Materialized from `unit_transfer` events plus the initial allocation on the activating version. Rebuilding from the log must match the table. Each row is `(contract_id, party_id, units, bit_credit)` where `bit_credit` is an integer of bits paid toward the next unit and not yet converted. `bit_credit` is always `< unit_price_bits` when the unit price is an integer. When the unit price is only a ratio, credit is stored as bits and a unit moves only when `bit_credit * unit_price_ratio.d >= unit_price_ratio.n`.

## 7. HTTP API

All routes require an authenticated principal except `GET /api/templates` and `GET /api/health`. Responses are JSON. Errors are `{ "error": { "code": string, "message": string } }` with 400 for validation, 401 for auth, 403 for a principal who is not a party, 404 for a missing id, 409 for a conflict (double sign, edit of a signed hash).

Bit inputs are strings. The server never coerces `100.0`.

| Method and path | Behavior |
| --- | --- |
| `GET /api/health` | `{ "ok": true }`. Does not touch the ledger. |
| `GET /api/templates` | The registry: key, title, horizon default, required term keys, review status. |
| `GET /api/templates/:key` | One template, including the markdown skeleton with `{{placeholders}}`. |
| `POST /api/contracts` | Body: `template`, `title`, `horizon`, `parties[]`, `terms`, optional `unitization`. Creates the contract, first version, and `draft_created` plus `version_proposed` events. Status `draft`. |
| `GET /api/contracts` | Contracts where the principal is a party. |
| `GET /api/contracts/:id` | Contract, parties, current version summary, status. |
| `GET /api/contracts/:id/versions` | Metadata list, oldest first. |
| `GET /api/contracts/:id/versions/:versionId` | Full canonical JSON, markdown, hash. |
| `POST /api/contracts/:id/versions` | Propose the next version. Allowed in `draft` or `negotiating`. Moves status to `negotiating`. Does not change older rows. |
| `POST /api/contracts/:id/versions/:versionId/publish` | Only the current version. Status becomes `awaiting_signatures`. |
| `POST /api/contracts/:id/versions/:versionId/signatures` | Body: `{ "partyId", "statement" }`. Statement must match the fixed sentence for that hash. |
| `GET /api/contracts/:id/events` | Oldest first. Query `after` is an event id for paging. |
| `POST /api/contracts/:id/events` | Append one performance event. |
| `GET /api/contracts/:id/holdings` | Integer units and bit credit per party. |
| `POST /api/contracts/:id/votes` | Open or cast or close, discriminated by `action`. |
| `GET /api/contracts/:id/export` | The audit bundle, section 10. `Accept: text/markdown` returns the markdown rendering. Default is JSON. |
| `POST /api/units/quote` | Pure function, no write. Body: `wholeBits`, `unitCount`, `unitsPerVote`, `holdings: [{ partyId, units }]`. Returns integer entitlements, remainders, and votes, or a 400 if holdings do not sum to `unitCount`. |

Route handlers call `lib/contracts`. They contain no pricing formulas of their own.

Eve tools are thin wrappers over the same functions, with Zod inputs that are strings for bits. Tool names match the files: `create_draft`, `propose_revision`, `record_signature`, `record_event`, `export_audit`. Add `quote_units` and `list_templates` the same way.

## 8. Contract types

Each template is a versioned module in `lib/contracts/templates`. It exports a Zod schema for `terms`, a markdown skeleton, the default horizon, which party roles exist, who must sign, and which event types are legal after activation. Adding a type is a new module plus a registry entry. The agent does not invent a type that is not registered.

`review` is `pending` on every template until a named reviewer changes it. The chat says that in one sentence when a draft is created.

### 8.1 V1 registry

| Key | Plain name | Horizon default | What the terms must include | What they must not include |
| --- | --- | --- | --- | --- |
| `musharaka` | Partnership | `dunya` | Parties, capital in bits or units, profit ratios, loss ratios equal to capital, purpose | A return figure, a rate |
| `diminishing_musharaka` | Shared purchase, units bought back over time | `dunya` | As musharaka, plus integer unit count, buyback price as bits per unit or the unit-price ratio, who may buy | A rent that is computed as a percentage of outstanding capital |
| `mudaraba` | Capital from one side, work from the other | `dunya` | Capital bits, profit ratio for the manager and for capital, loss of capital on the capital side only | `expectedReturn`, a target profit, a fee that scales with profit unless it is the agreed profit ratio |
| `ijarah` | Use of a named asset for a fee | `dunya` | Asset, lessor, lessee, fee in bits per period, period length, who maintains | Any link from the fee to a capital balance |
| `ijarah_muntahia` | Use, then a written transfer of ownership | `dunya` | Ijarah terms plus the transfer: either a final bit amount or a unit schedule | A floating "market rate" |
| `murabaha` | Cost-plus sale | `dunya` | Seller already owns the good, cost bits, markup bits, sale price bits equal to cost plus markup, schedule of bit payments that sum to the sale price | A markup that can change, a fee for paying late |
| `qard_hasan` | Principal only | `dunya` | Principal bits, due date, repayment bits that sum to the principal | Any addition, including a required "gift" |
| `waqf` | Set-aside that keeps giving | `akhirah` | What is set aside, who benefits, who looks after it | A return to the giver |
| `bay` | Sale of a named thing | `dunya` | Thing, price bits, when ownership moves | |
| `taaam_supplier` | Kitchen supplies the market | `dunya` | Supplier, goods, integer quantities, bit price per quantity, which distribution point, which days | A penalty rate |
| `taaam_distribution_point` | A place hosts pickup | `akhirah` if the host takes no fee, otherwise `dunya` | Host, place, days, fee bits (zero allowed) | A share of sales described as interest |

Later, not in v1: nikah, wasiyyah, istisna, salam, wakala, kafala, rahn, and the rest of the 18 names in `easycontracts/contract-types-reference.md`. Sukuk is out. The old Gemini musharaka and qard skeletons can be mined for headings, then rewritten so every number is a bit-string or a ratio.

### 8.2 Taʿaam's early use

Taʿaam today has a family door and a business door. The family membership and the meat prices stay in the Taʿaam app, in cents. When Taʿaam needs a written agreement, it calls this API.

- A kitchen that pledges supply gets a `taaam_supplier` contract. Prices cross the cent bridge in section 5.2 or they are restated in bits. Distribution days are dates on the contract, matching the way the Taʿaam assistant already speaks about distribution days rather than internal run ids.
- A masjid or other site that hosts pickup gets a `taaam_distribution_point` contract. A zero fee is an `akhirah` contribution of the place. A non-zero fee is an ordinary ijarah-style hosting fee in bits, written down, not a percentage of turnover.

This spec does not change Taʿaam's order, membership, or ledger code. The parallel contracts work, when it exists, should call these two templates instead of storing a second money type.

### 8.3 Shariah lint

A unit test scans template source, markdown skeletons, API examples, and agent instructions for these substrings, case-insensitive: `apy`, `apr`, `interest`, `yield`, `guaranteed return`, `promised return`, `expectedReturn`, `annualProfitRate`, `profit rate`. The test fails on a hit. The words may appear in this spec's "do not copy" section and in a denylist fixture. They may not appear in the Eve app.

The lint is not a scholar. It stops the regressions this history is full of.

## 9. Chat flows

One session can cover many contracts. The session stores `activeContractId` in Eve state (`defineState`), not the document body.

### 9.1 Draft

1. The person describes the deal in the chat.
2. The agent loads the `draft-contract` skill and calls `list_templates` (or already knows the registry from the skill).
3. It proposes one template key and says the review is pending.
4. It asks for the missing required terms, one gap at a time.
5. On confirmation it calls `create_draft`.
6. The contract panel renders `canonical_markdown` from the response. The chat quotes the hash and the bit total from that response.

If the person describes a loan "plus a little extra," the agent loads `shariah-limits` and offers qard hasan (principal only) or murabaha (disclosed markup on a thing the seller owns). It does not draft the extra.

### 9.2 Negotiate

1. Status moves to `negotiating` on the first revision, or stays in `draft` while only the creator is present.
2. A counterparty opens the same contract (invite link carries the contract id, not a bearer token that authorizes writes). They join, then authenticate.
3. Either party asks for a change. The agent calls `propose_revision` with the full next terms, not a patch the model applies itself. The library diffs for the panel.
4. The panel shows version `n` and version `n+1` and the hash of each.
5. Either party may publish the current version, which freezes it for signature. Further talk creates `n+2`.

Field locks from the Gemini app (`ContractVariable.isLocked`) are not a separate mechanism. A published version is the lock.

### 9.3 Sign

1. The agent asks each `must_sign` party to sign, and names the hash.
2. The panel asks the person to confirm. Confirmation calls `record_signature`.
3. When the last required signature lands, the API emits `activated` and status is `active`.
4. The chat reads that event and stops offering edits to the signed version.

### 9.4 Perform

After activation the chat can record a delivery, a bit payment, a unit buyback, a usage fee, a hardship delay, or completion. Each one is `record_event` after the person confirms the bit-string the tool is about to write.

### 9.5 Two horizons in the same conversation

A contract has one horizon. A relationship can have two contracts. Buying food together is `dunya`. Setting a share of a vehicle aside so a masjid's pickup keeps happening, with no return to the giver, is `waqf` or a zero-fee distribution-point contract on the `akhirah` horizon. The agent may suggest the pair. It does not merge them into one document with a blended return.

Acquire together: musharaka or diminishing musharaka, holdings in units. Consume together: ijarah, bayʿ, or a Taʿaam supplier delivery. Plan consumption: dated events (distribution days, usage periods), written before the date arrives.

## 10. Auditors

An auditor is any party, plus a principal with an `auditor` grant on that contract. The grant is a party role that can read and export and cannot sign or pay. V1 has no public explorer.

`GET /api/contracts/:id/export` returns:

```json
{
  "exportedAt": "2026-12-15T00:00:00.000Z",
  "contract": {},
  "parties": [],
  "versions": [],
  "signatures": [],
  "events": [],
  "holdings": []
}
```

`versions` include canonical JSON, markdown, and hash. A verifier recomputes SHA-256 over `canonical_json` and checks each signature's hash. The export records an `exported` event. Markdown export is the concatenation of the current markdown, then a table of signatures (party, time, hash), then the event log. No figures in the export are computed in floating point.

There is no admin route that rewrites history.

## 11. Worked example: a FAM car, in units

This is the fixture in issue 10. It uses FAM's 1,000-unit vehicle and FAM's 67/100 sale vote. It does not use FAM's float unit price or the unpaid 5% reserve.

**The car.** One used vehicle, identified by a VIN in the terms. All-in price written on the contract: 100,000 bits, which is $12,500. That figure is the whole. It already includes whatever costs the parties agreed to capitalize. Those costs are itemized as bit-strings in the terms (vehicle, one-time filing, and so on) and they sum to 100,000. The software checks the sum.

**Units.** `unit_count = 1000`. Each unit is `1/1000` of the vehicle. `100000 / 1000 = 100`, so each unit is exactly 100 bits, which is $12.50. `unit_price_ratio` is `{ n: "100", d: "1" }` after reduction.

**Who pays, who holds.** Everyone who holds units has paid `units * 100` bits. No leftover remainder.

| Party | Role | Units | Bits paid | Votes (`units_per_vote = 10`) |
| --- | --- | ---: | ---: | ---: |
| Amina | creator, driver | 400 | 40,000 | 40 |
| Bilal | supporter | 200 | 20,000 | 20 |
| Cara | supporter | 200 | 20,000 | 20 |
| Daoud | supporter | 200 | 20,000 | 20 |
| Total | | 1,000 | 100,000 | 100 |

Loss ratios equal capital: `400/1000`, `200/1000`, `200/1000`, `200/1000`. Profit ratios are negotiated and stored separately; they must sum to `1/1`. They are not a promise that profit will exist.

**Governance.** Selling the car or ending the contract early needs `67/100` of the vote supply: `yes_votes >= 67`. A holding of 15 units would have 1 vote and 5 silent units. This fixture has no silent units because every holding is a multiple of 10. Supporters do not vote one unit at a time.

**Use, separate from ownership.** While others still own units, Amina's use is a `usage_fee` event on this contract. The diminishing-musharaka template allows that term: a written integer, 800 bits for a named month (canonical display `$100`). A linked `ijarah` contract is a later option and is not part of this fixture. The 800 is not 800/100000 and it is not an APR. A missed month is a `hardship_delay` or simply the absence of the event. It does not accrue a second charge. The usage fee does not move units.

**Buyback.** The event names the seller and the integer unit count. It does not spread a purchase across sellers by itself. Amina buys 2 units from Bilal. The price of those 2 units is 200 bits. She pays 250 bits in one event: 200 bits are the price credited to Bilal, and 50 bits stay on Amina as `bit_credit` toward a later unit. They are not paid to Bilal twice. After the event Amina holds 402 units and Bilal holds 198. Holdings still sum to 1,000. Votes recompute: Amina `floor(402 / 10) = 40` (2 units silent), Bilal `floor(198 / 10) = 19` (8 units silent). Cara and Daoud stay at 20. Vote supply stays 100. The 10 silent ownership units are exactly the one vote that is not currently castable (40 + 19 + 20 + 20 = 99). Units move only as integers. When Amina holds 1,000 units, a `completed` event can be recorded. Title work stays outside the software.

**What this example refuses from the older FAM spec.** It does not mint an ASA. It does not give FAM 50 units for putting in no bits. It does not store `annualProfitRate`. It does not divide `allInPrice / 1000` in floating point. A platform fee, if a later reviewed contract adds one, is a fixed bit amount or a profit ratio on actual profit, and it shows up as its own term.

**Quote check.** `POST /api/units/quote` with this table returns entitlements of 40,000, 20,000, 20,000, and 20,000 bits, remainders 0, votes 40, 20, 20, 20, supply 100, sale threshold 67.

## 12. Tokenization adapter

`lib/contracts/token-adapter.ts` exports one interface:

```ts
export interface UnitLedgerAdapter {
  readonly name: string;
  readonly enabled: boolean;
  mirrorHolding(input: {
    contractId: string;
    partyId: string;
    units: bigint;
  }): Promise<{ externalRef: string | null }>;
}
```

The default implementation is `LocalOnlyAdapter` with `enabled: false` and `name: "local"`. `mirrorHolding` returns `{ externalRef: null }` and does not make a network call.

The API calls the adapter after a local holding change commits. If `enabled` is false, the call is the no-op above. If a future adapter is enabled and the remote call fails, the local ledger still stands and an event `correction` is not invented; a `token_mirror_failed` payload is out of v1. V1 does not add that event. Enabling an adapter is a later issue that must define failure behavior. Until then the flag cannot be set true in configuration. The module reads `CONTRACTS_TOKEN_ADAPTER=local` and rejects any other value at startup.

The adapter does not pay, stake, or quote a return. FAM's Algorand ASA (`apps/fam/api/algorand-mint.ts` and spec 004) is the historical reason the interface exists. Wiring it is not part of v1.

## 13. Domain and deploy plan

Do this only after a person confirms the Namecheap registration. Do not do it as part of implementing the issues blindly.

1. In Namecheap, confirm whether `contractsimple.chat` is active through 18 November 2027 or actually expired. The RDAP record and the parking page disagree (section 3.1).
2. If it is expired, renew it. If the lander is stale, remove the Parity lander nameservers.
3. Create a Vercel project on the team "William Nunn's projects" from the new Eve repository. Deploy a preview. Confirm `GET /api/health` and a local signature walkthrough on the preview URL.
4. Add `contractsimple.chat` to that project. Prefer Vercel nameservers, which is how `fam.autos` and `forever.builders` are already set up, or the CNAME / A records Vercel shows for an external zone. Apex and `www` both.
5. Leave Taʿaam on `taaam.shop` and FAM on `fam.autos`. Contract Simple is a service they call, not a new route on those hosts.

Until step 1 is done, the only URL is the Vercel preview or production `*.vercel.app` hostname. Issue 12 stops before step 1.

Local development uses Eve's documented dev path (`npx eve dev` or the Next dev server with `withEve`, whichever `node_modules/eve/docs` says for the installed version) and a local Postgres. No production secrets are required to run the bit tests or the ledger tests.

## 14. Non-goals

- Changing DNS, renewing the domain, or deploying.
- Moving dollars. Recording that a party said bits were paid is not a payment processor.
- Replacing Taʿaam checkout or the FAM campaign engine.
- ESIGN/UETA legal sign-off, DocuSeal, and notaries.
- Clerk, Stripe, Algorand, and SCAF.
- Nikah, wasiyyah, and the other deferred templates.
- A public marketplace of contracts.
- Treating this spec as a fatwa or as legal advice.

## 15. How to read the issues

`docs/contract-simple/ISSUES.md` is the build order for other agents. Implement an issue only when its dependencies are merged. The acceptance tests are part of the issue. If a test would require a float, the design is wrong; change the code, not the test's tolerance.
