# Contract Simple issues

Handoff list for a coding agent. Read `docs/contract-simple/SPEC.md` before starting any issue. The product is a new Eve app. It is not built inside the Agency Swarm example agents in this repository.

File these as separate issues. Each one is meant to be picked up cold: the context, the acceptance criteria, and the dependencies are here. Do not deploy. Do not change DNS. Do not add interest, APY, or a promised return.

Suggested order is the issue number. An agent may take two issues only when neither depends on the other.

---

## 1. Scaffold the Eve app

**Context.** Contract Simple is one Next.js app on Vercel with Eve's HTTP channel at `/eve/v1` and route handlers at `/api/contracts`. The design is in SPEC sections 1 and 4. Taʿaam (`williamnoon/ta-aam`, `agent/agent.ts`) is the precedent for Eve in this account. This repository (`contractsimpleagency`) stays a spec host.

**Acceptance criteria.**

- A new repository exists, created from `npx eve init` or the current Eve docs' equivalent, then given the Next.js integration in `node_modules/eve/docs` (`withEve`, `useEveAgent`).
- `agent/agent.ts` exports `defineAgent`. `agent/channels/eve.ts` exports `eveChannel` with `vercelOidc()` and `localDev()`.
- `agent/instructions.md` states the role in SPEC section 4.1 in a few sentences: the agent drafts and explains, tools write the ledger, the model does not compute money. Skills and tools can be empty stubs until issues 7 and 8.
- `GET /api/health` returns `{ "ok": true }` from a route handler.
- The README says to read SPEC.md (link to this file's path in `williamnoon/contractsimpleagency`) and points at `node_modules/eve/docs` before changing the agent.
- `npm test` or the documented check command exits 0. The health route is covered by one request-level test.
- No domain is added. No `vercel deploy` is run. No contract business logic is invented in the scaffold.

**Dependencies.** None.

---

## 2. Integer bits and ratios

**Context.** The base unit is the bit, 1/8 of a dollar. Two bits are a quarter. Amounts, shares, and votes are integers or ratios of integers. SPEC section 5. Taʿaam's cent helper (`src/lib/market/money.ts`) is the idea to keep (integers only) and the unit to stop using as the source of truth.

**Acceptance criteria.**

- `lib/bits` exports parse, add, subtract, and compare for bit-strings; a ratio type reduced by integer gcd; `formatBits` using the remainder table in SPEC section 5.1; `centsToBits` that succeeds only when `cents % 25 === 0`.
- Inputs that contain `.`, `e`, or a JSON number type are rejected at the library boundary.
- Tests cover the canonical strings: 1 bit is `$0.125`; 2 bits is `$0.250`; 8 bits is `$1`; 100 bits is `$12.500`; 96 bits is `$12`; `1250` cents becomes `100` bits; `1010` cents throws; profit ratios `1/2 + 1/2` sum to `1/1`; `1/2 + 1/3` does not.
- No test uses a float tolerance. No `number` field stores a bit amount.
- A denylist test fails if `lib/bits` source contains `apy`, `interest`, or `yield`.

**Dependencies.** Issue 1, so the library has a home. The library itself must not import Eve.

---

## 3. Postgres ledger for parties, versions, signatures, and events

**Context.** The system of record is Postgres. Versions, signatures, and events are append-only. SPEC section 6. FAM already keeps financial tables in Neon and forbids exposing `DATABASE_URL` to the browser. Follow that.

**Acceptance criteria.**

- `db/migrations/0001_contracts.sql` creates `contracts`, `parties`, `versions`, `signatures`, `events`, and `holdings` with the columns in SPEC section 6.
- Bit columns are integers (`numeric` scale 0 or `bigint`). Ratio columns are two integers. There is no `real`, `double precision`, or `numeric` with a non-zero scale on money.
- The database role used by tests cannot `UPDATE` or `DELETE` `versions`, `signatures`, or `events`. A migration test asserts those grants.
- A repository module can insert a contract, append a version, append a signature, and append an event, then rebuild holdings from `unit_transfer` events plus the initial allocation and match the holdings table.
- Tests run against a local Postgres or a disposable Neon branch. They do not print connection strings.

**Dependencies.** Issue 2.

---

## 4. Contracts HTTP API

**Context.** Route handlers are the only writers. SPEC section 7 lists the routes. The chat, Taʿaam, and FAM will call these. Handlers contain no pricing formula; they call `lib/contracts`, which calls `lib/bits` and the ledger.

**Acceptance criteria.**

- Every route in the SPEC section 7 table exists, including `POST /api/units/quote` as a pure function with no insert.
- A bit field sent as a JSON number returns 400. A bit field sent as `"100000"` is accepted. Response money, unit, and vote fields are digit strings, never JSON numbers.
- Creating a musharaka whose loss ratios do not match capital ratios returns 400 and writes nothing.
- Signing stores the hash of `canonical_json`. A second signature by the same party on the same version returns 409.
- Publishing a version moves status to `awaiting_signatures`. The last required signature moves it to `active` and appends `activated`.
- An unauthenticated request returns 401. A principal who is not a party returns 403.
- Tests use the bit-string examples from SPEC section 5. No snapshot contains a decimal amount.

**Dependencies.** Issues 1 and 3.

---

## 5. Template registry and the Shariah field lint

**Context.** Islamic contract types are modules, not prose the model invents. V1 keys are in SPEC section 8.1 except the two Taʿaam keys, which are issue 6. Rejected fields from older repos (`expectedReturn`, `annualProfitRate`, APY) must be unable to pass validation.

**Acceptance criteria.**

- Registry entries exist for `musharaka`, `diminishing_musharaka`, `mudaraba`, `ijarah`, `ijarah_muntahia`, `murabaha`, `qard_hasan`, `waqf`, and `bay`.
- Each module exports a Zod schema, a markdown skeleton, roles, who must sign, default horizon, and `review: "pending"`.
- `GET /api/templates` lists them. `POST /api/contracts` rejects an unknown key and rejects a mudaraba body that includes `expectedReturn` or any key not in the schema.
- A murabaha whose payment bit-strings do not sum to cost plus markup is rejected. A qard whose repayments do not sum to principal is rejected.
- The denylist test from SPEC section 8.3 passes over `lib/contracts/templates`, `agent/instructions.md`, and `agent/skills`.
- Skeletons use `{{placeholders}}` and do not contain a sample APY, interest rate, or float.

**Dependencies.** Issue 4.

---

## 6. Taʿaam supplier and distribution-point templates

**Context.** Taʿaam (`williamnoon/ta-aam`) is the first caller. It has a family door and a kitchen door, integer cents, and no contracts module as of 15 December 2026 (SPEC section 3.2). These two templates are how that work should write agreements. SPEC section 8.2.

**Acceptance criteria.**

- `taaam_supplier` requires supplier, goods, integer quantities, a bit price per quantity, a distribution point, and dates. Horizon default `dunya`. A price given in cents is accepted only through `centsToBits`.
- `taaam_distribution_point` requires host, place, dates, and a fee in bits. Fee `0` forces horizon `akhirah`. A positive fee forces horizon `dunya`.
- A fixture builds one supplier contract from a $12.50 line (1250 cents → 100 bits) and one zero-fee host contract.
- No Taʿaam order, membership, or cent ledger code is modified. The fixture lives in the Contract Simple repo.
- Copy does not mention runs, mortgages, or a penalty rate. Distribution days are dates.

**Dependencies.** Issue 5.

---

## 7. Eve tools, skills, and instructions

**Context.** The model routes. The library calculates. SPEC sections 4.1 and 7. Skills tell the agent when to load the procedure. Current Eve loads a skill by name from `agent/skills` and does not add tools by loading a skill, so the tools are always registered.

**Acceptance criteria.**

- Tools exist: `list_templates`, `create_draft`, `propose_revision`, `record_signature`, `record_event`, `export_audit`, `quote_units`. Each calls the same functions as the HTTP API. Zod money fields are strings.
- `agent/instructions.md` tells the agent to quote bit totals and hashes from tool results, to ask the person to confirm before every write, and to refuse a loan "plus a little extra" by offering qard hasan or murabaha.
- Skills `draft-contract`, `negotiate`, and `shariah-limits` exist as `SKILL.md` files with descriptions that match those three jobs.
- An eval or a scripted tool test creates a draft and asserts the returned whole-bits string equals the fixture. The test does not call a live model if the repo has no API key; in that case it calls the tool `execute` functions directly and documents that the model was not in the loop.
- The denylist test still passes.

**Dependencies.** Issues 1 and 5.

---

## 8. Chat UI to draft, negotiate, and sign

**Context.** SPEC section 9. The browser has a chat panel on `useEveAgent` and a contract panel that renders canonical markdown from the API. The Gemini app (`williamnoon/contractsimple`, `components/ChatInterface.tsx` and `ContractViewer.tsx`) is a UX ancestor only. Do not copy its storage or its SCAF balance.

**Acceptance criteria.**

- A person can, in the browser against a local server: start a chat, confirm a qard hasan or musharaka draft, see the markdown and the hash, propose one revision, publish, and sign as the creator.
- A second principal can be invited by email, join, and sign. When both required signatures exist, the panel shows `active`.
- The panel never formats money with `Number(bits) / 8` in floating point. It uses `formatBits` or displays the API's formatted string.
- Writes from the panel hit `/api/contracts`. The chat does not post ledger changes except by the agent tool path after a confirm control.
- The walkthrough is covered by an automated browser or request test of the API sequence, plus a short manual note in the PR of what was clicked. If a browser cannot run, the request test is required and the PR says the click-through was not run.
- No payment widget, no Stripe, no wallet connect.

**Dependencies.** Issues 4 and 7.

---

## 9. Auditor export

**Context.** SPEC section 10. Auditors get an immutable bundle: versions, hashes, signatures, events. They do not get a way to edit history.

**Acceptance criteria.**

- `GET /api/contracts/:id/export` returns the JSON shape in SPEC section 10 for a party and for a party whose role is `auditor`.
- An auditor cannot call signature, event, or revision routes (403).
- Re-hashing each version's `canonical_json` in the test matches `content_hash`.
- `Accept: text/markdown` returns the current contract, a signature table, and the event log.
- Export appends an `exported` event. A second export does not change prior events.
- A test that tries `UPDATE` on `events` as the app role fails at the database.

**Dependencies.** Issue 4. Issue 8 is not required, but the export should be linked from the contract panel if issue 8 has landed.

---

## 10. FAM car-deal unit fixture

**Context.** SPEC section 11 is the worked example: a vehicle at 100,000 bits, 1,000 units, 100 bits each, four holders, 10 ownership units per vote, sale at 67 of 100 votes, usage fee of 800 bits a month, buyback in whole units. It replaces the float math and the unpaid 5% reserve in `williamnoon/friendsandmore` `packages/shared/src/types.ts` and `specs/004-algorand-gift-asa/spec.md`. Those files stay where they are. This fixture lives in Contract Simple.

**Acceptance criteria.**

- A fixture builds the diminishing musharaka in SPEC section 11 through the API.
- `POST /api/units/quote` returns entitlements 40000, 20000, 20000, 20000 bits, remainders 0, votes 40, 20, 20, 20, supply 100.
- Against vote supply 100 and threshold `67/100`, 66 yes votes does not pass and 67 does. On this cap table, ballots that sum to 60 do not pass and ballots that sum to 80 do. A party may cast any integer of yes votes up to their own votes, once.
- A buyback event names Bilal as seller. Amina pays 250 bits for 2 units: Bilal is credited 200 bits, Amina's `bit_credit` is 50, Amina holds 402 units, Bilal holds 198, and the four holdings still sum to 1,000. Recomputed votes are 40, 19, 20, and 20.
- A usage-fee event of 800 bits does not change holdings or bit credit.
- The fixture contains no `annualProfitRate`, no sponsor reserve, and no ASA id.
- A holding that is not a multiple of 10 is covered by a smaller unit test: 15 units yield 1 vote.

**Dependencies.** Issues 2 and 5. The HTTP assertions also need issue 4.

---

## 11. Tokenization adapter, off by default

**Context.** SPEC section 12. FAM already has Algorand mint and burn code. Contract Simple does not call it. The seam exists so a later change is explicit. Default is local only.

**Acceptance criteria.**

- `lib/contracts/token-adapter.ts` exports the interface and `LocalOnlyAdapter` from SPEC section 12.
- Startup throws if `CONTRACTS_TOKEN_ADAPTER` is unset or set to anything other than `local`.
- After a unit transfer commits, the API calls `mirrorHolding`. The local adapter returns `{ externalRef: null }` and performs no network I/O. A test spies on `fetch` or the adapter and asserts no outbound URL.
- The adapter module and its tests contain no mnemonic, no Algorand SDK import, and no yield method.
- README states the adapter is off and names `williamnoon/friendsandmore` spec 004 as historical context, not as a dependency.

**Dependencies.** Issues 3 and 10.

---

## 12. Preview checklist, and a stop before the domain

**Context.** SPEC section 13. `contractsimple.chat` resolves to a Namecheap/Parity lander. Registry RDAP says the name is in an auto-renew period through 18 November 2027 and lists registrar nameservers that are not the live ones. Will's Vercel team does not have this domain attached. `fam.autos` is the pattern for a later nameserver move. A person has to look at Namecheap before any of that.

**Acceptance criteria.**

- The Eve app README contains the five steps from SPEC section 13, marked as human steps.
- The repo has the Vercel project config Eve's docs require for a preview deployment (`vercel.json` or the framework default the docs name). It does not contain a production domain alias.
- The issue's pull request does not run `vercel deploy`, `vercel domains`, or any DNS update. The PR description says the domain was not touched.
- A local `GET /api/health` test still passes.

**Dependencies.** Issue 1. Issues 4 and 8 should be in place before a person actually deploys a preview. This issue does not do that deploy.

---

## Backlog (do not file until a v1 issue needs them)

- Nikah, wasiyyah, istisna, salam, wakala, kafala, rahn, using the names already sketched in `williamnoon/easycontracts` and `williamnoon/contractsimple`.
- DocuSeal export for parties who already sign FAM dealer agreements.
- A real token adapter, only after a reviewed contract says what a remote failure means. Still no yield.
- Taʿaam calling `taaam_supplier` from its own server, after these templates exist.
- Pointing `contractsimple.chat` at the project, after Namecheap is checked.
