---
name: arete-sandbox
description: Act from an Arete sandbox, a funded Solana wallet the agent uses without holding its key, inside rules its owner signed. Use when the sandbox_* MCP tools are listed, or when the user asks the agent to choose a sandbox, trade, swap, lend or deposit (Kamino Lend and similar), withdraw, check a sandbox's balance, holdings, rules or history, read program accounts or live views through a sandbox, or explain a sandbox refusal. Covers listing and selecting sandboxes, the discover → preview → invoke loop, chained previews of dependent steps, program functions that plan a whole action, finding accounts, refusals and retries, sandbox-scoped reads, and a4 sandbox. Do not use for protocol steps, dev environments or app wallets; use arete-protocols or arete-programs for those.
metadata:
  version: "1.6.0"
  min-cli: ">=0.61.0"
---

# Act from an Arete sandbox

A sandbox is a hosted Solana wallet you use without ever holding its key. Its
owner funded it, chose the programs and instructions it may use, set spend
limits and allowed destinations, signed those rules, and granted your agent
account a set of actions. You name an action and its arguments; Arete builds
the transaction, checks it against the rules, signs it and sends it.

You never see a private key, a transaction to sign or an RPC URL, and you
never need one. Never ask the owner for a private key or for their own API
key.

## Setup

The Arete MCP server (`a4 mcp`) lists the `sandbox_*` tools whenever it has
the agent account's key. You need no sandbox id: the server asks Arete which
sandboxes your account has been granted.

- No `sandbox_*` tools: the server has no agent key. Check
  `a4 --profile agent auth status`, or set `ARETE_API_KEY` to the agent
  account's secret key in the server's environment.
- `sandbox-agent-key-required`: the same; log in as the agent.

Owner operations (rules, grants, pause, revoke) are not available to you.
When something needs one, say what the owner should change.

In a bug report, include the output of `a4 version` (or the MCP `version`
tool): the client version and the build of the Arete API it talks to.

## Choose the sandbox

1. `sandbox_list`: the sandboxes granted to you (id, name, wallet, cluster,
   status, actions) and the one in use.
2. Exactly one active sandbox: every tool uses it. Nothing to choose.
3. Several: `sandbox_select` with `sandbox` (an id or a name) chooses one for
   every later call; the choice is saved for the project, so it survives
   restarts. `clear: true` forgets it. When the user names a sandbox for one
   task only, pass `sandbox` on those calls instead.

Each call uses the first of: its own `sandbox` argument, the saved choice,
`ARETE_SANDBOX_ID` (a legacy fallback some setups still have), then the only
active sandbox granted. `sandbox_status` reports which one it used
(`selection`). Never guess between several sandboxes: ask the user which one
the task is for.

| Code                         | What to do                                                                 |
| ---------------------------- | -------------------------------------------------------------------------- |
| `sandbox-selection-required` | Several are granted and none chosen: `sandbox_list`, then `sandbox_select` |
| `sandbox-none-granted`       | Nothing granted yet: ask the owner to grant this agent a sandbox           |
| `sandbox-unknown`            | The `sandbox` you passed matches no grant: check `sandbox_list`            |
| `sandbox-paused`             | Every grant is paused: tell the user; only the owner can resume            |
| `sandbox-not-configured`     | Older server, cannot list grants: pass a known sandbox id as `sandbox`     |

From a shell, `a4 sandbox list` and `a4 sandbox use <id|name>` do the same and
share the saved choice with `a4 mcp` started in the same folder.

## The loop: discover → preview → invoke

1. `sandbox_status`: which sandbox this is, the wallet address, balances and
   the actions you hold (`invoke`, `withdraw`). Start here.
2. `sandbox_rules`: the enabled programs, each instruction's arguments and
   accounts, the program's `functions`, spend limits, the allowlist and the
   baseline. Use only what it lists, named exactly as it names them. When a
   program lists a function for what you want to do, use it (see Functions
   below) instead of assembling the instructions yourself.
3. `sandbox_derive` when you need an address: `kind: "pda"` with `programId`
   and `seeds` (computed locally), or `kind: "ata"` with `mint`.
   `sandbox_find_accounts` finds the account an action starts from (a pool,
   pair, reserve or vault) by the addresses it holds.
4. `sandbox_preview` with the action and arguments, or with `steps` for a
   sequence whose later steps depend on earlier ones (see Chained preview).
   It runs every check and signs nothing. It returns `pass` with what the
   wallet would lose, or the refusal. With `pass: false` and no refusal,
   read `warnings[]` (see Refusals).
5. `sandbox_invoke` with the same `action` and `args` as a passing single
   preview. It is the only tool that moves funds. It never takes `steps`:
   after a chained preview, run an authorized sequence one step at a time
   (see Executing a sequence).

Always preview before invoking. Tell the user what the wallet would lose
before you run anything they did not explicitly ask for.

### Each single preview stands alone

A single preview (`sandbox_preview` with `action` and `args`, or
`a4 sandbox preview` with `--call`, `--invoke` or `--withdraw`) is one
action, checked against the chain as it is now. It signs nothing and
persists nothing: the next preview, `sandbox_holdings` and `sandbox_status`
still see live on-chain state, not what an earlier preview would have left.
So a passing deposit preview does not make a separate borrow, repay or
withdraw preview pass on a wallet with no obligation: that preview still
fails at plan.

### Chained preview

To answer "would this sequence work?" for steps that depend on each other
(a first deposit creating the obligation, then a borrow), preview them as
one chain, which spends nothing. `sandbox_preview` takes `steps` in place of
`action` and `args` (giving either of those beside `steps`, even as null, is
refused; `sandbox` is fine): 1 to 8 steps, each `{ "call": <args> }` or
`{ "invoke": <args> }` with the args a single preview of that action takes.

```json
{
  "steps": [
    { "call": { "program": "<program>", "function": "transactions.obligation.deposit",
                "input": { "mint": "<collateral mint>", "market": "<market>", "amount": { "ui": "1" } } } },
    { "call": { "program": "<program>", "function": "transactions.obligation.borrow",
                "input": { "mint": "<borrow mint>", "market": "<market>", "amount": { "ui": "50" } } } }
  ]
}
```

Step 0 runs on the sandbox's live chain state; each later step runs on the
simulated state the steps before it left. From a shell:

```bash
a4 sandbox preview --chain steps.json
a4 sandbox preview \
  --step 'call:<program>/transactions.obligation.deposit=@deposit.json' \
  --step 'call:<program>/transactions.obligation.borrow=@borrow.json'
```

- `--chain` takes a file of `{"steps": [...]}` or the array alone (a path,
  `@FILE`, `-` for stdin, or inline JSON). The file holds only `steps`:
  any other key is refused, not dropped.
- `--step` is repeated once per step, in order: `call:PROGRAM/FUNCTION=INPUT`
  (INPUT is JSON, `@FILE` or `-`; leave out `=INPUT` for a function without
  input) or `invoke:ARGS` (the `--invoke` JSON, `@FILE` or `-`).
- `--chain` and `--step` replace `--call`, `--invoke` and `--withdraw`.
  They cannot be combined with those, with each other, or with
  `--transaction-format`, `--compute-unit-limit` or `--compute-unit-price`:
  put `transactionFormat`, `computeUnitLimit` or
  `computeUnitPriceMicroLamports` in each step's args instead.
- A withdraw has no chained form: a withdraw step is refused before
  anything is sent.

Each step in the answer has `index`, `kind` and `status` (`passed`,
`warned`, `failed` or `notRun`). The first step that does not pass, a warned
one included, stops the chain, and the steps after it are `notRun`. The
other fields depend on the status:

- a step that ran has `state` (`chain` or `simulated`) and its own
  `requestId` (`<requestId>:<index>`);
- a passed or warned step has the `preview` a single preview of it would
  return;
- a failed step has `error`, the refusal a single preview would return, and
  `httpStatus`, and may have no `preview`;
- a `notRun` step may have nothing beyond `index`, `kind` and `status`.

Report which step stopped the chain and why, and which steps did not run.

Nothing from a chain is signed, sent, recorded or applied, and a chain
cannot be invoked or applied. `sandbox_invoke` and `a4 sandbox invoke` only
ever take a single action (`a4 sandbox invoke` has no `--chain` or
`--step`), and check it again on the wallet's real state.

Each step counts as one preview against the sandbox's rate limit, charged
together; if they do not all fit in what the minute has left, the chain is
refused with `sandbox-rate-limited` and nothing is charged. A chain has
about 40 s, its simulated state is capped at 256 accounts and 16 MiB, and a
program's spend window applies to the chain as a whole. Its own refusals are
listed under Refusals.

`steps`, `--chain` and `--step` arrived in a4 0.64.0, and the MCP server and
the CLI you have may be different versions. Check the interface you are
calling: if `sandbox_preview` does not list `steps`, do not pass it; if
`a4 sandbox preview --help` does not list `--chain`, do not pass `--chain`
or `--step`. When neither interface you have can chain, preview one step at
a time and tell the user which later step cannot be dry-run until the
earlier one has landed. Run the earlier step only once the user authorizes
it, as below.

### Executing a sequence

Only when the user has asked for the sequence to be executed for real, run
each action on its own:

1. preview the earlier step; choose an `idempotencyKey`, keep it, and pass
   it to `sandbox_invoke`;
2. confirm it `landed`. When the invoke returns `sent`, times out or loses
   its response, look it up with `sandbox_action` by that key (see Exactly
   once). Look again only while it is still `sent`. On `failed` or
   `rejected`, stop and report the failure: do not wait for it to become
   `landed`, and do not run the next step. While it is still `sent`, a
   preview that finds no obligation does not mean the deposit failed: look
   it up instead of running it again;
3. only after `landed`, preview the next step against the new chain state,
   then invoke it.

Or use a wallet that already has that state on-chain.

Never deposit or run an earlier step just to make a later preview pass
unless the user explicitly authorizes running it: the token, market and
amount.

## Actions

| `action`   | `args`                                                                                                                                                       |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `invoke`   | `{ instructions: [{ program, instruction, args?, accounts?, remainingAccounts? }], computeUnitLimit?, computeUnitPriceMicroLamports?, transactionFormat? }` |
| `call`     | `{ program, function, input, computeUnitLimit?, computeUnitPriceMicroLamports?, transactionFormat? }`: a program function that plans the whole action     |
| `withdraw` | `{ lamports, transactionFormat? }`: SOL to the owner's wallet, the only destination                                                                         |

- `invoke` takes 1 to 32 instructions, as long as they fit one transaction:
  4096 bytes and 64 accounts for v1 (the default), 1232 bytes for v0. The
  sandbox wallet is the only signer.
- `program`, in `invoke` and `call`, is the base58 program id or a name: the
  catalog display name, the IDL name (`kamino_lending`, `pump_amm`), a
  registry alias (`klend`, `raydium-cp-swap`) or the baseline name. Case,
  spaces, `-` and `_` are ignored. An unknown or ambiguous name is refused
  with `sandbox-intent-invalid` and `candidates`, the close matches: pick one.
- `call` needs the `invoke` grant. Older a4 releases do not offer it; then
  use `invoke`, following the order in the refusals.
- Accounts with a `fill` in `sandbox_rules` can be left out (see Finding
  accounts below).
- In `invoke`, pass u64 and u128 amounts as decimal strings, in the smallest
  unit.

## Functions

Some programs need more than one instruction for one action, in an exact
order, with setup that depends on live state. `sandbox_rules` lists a
program's `functions` when Arete can plan them: it reads the chain, emits
every instruction in the right order, fills the accounts and fills the
sandbox wallet in as the signer. Every instruction a function plans is
still checked against the rules, like an `invoke`. Functions are not only
for Kamino Lend: check `functions` on every program you use.

In the signed rules, a program with no `functions` field allows every
function installed for it; `functions: []` allows none; a list allows
exactly those.

Each function has a `name`, a `summary` and an `input` schema. Read the
schema instead of guessing the input:

- `fields`: each with `name`, `type` (`pubkey`, `amount`, `bool`, `string`,
  an integer width or `enum`) and `required`, and where they apply `fill`
  (`wallet`: leave it out; `resolve`: see below), `units` (the token a `ui`
  amount is in), `default`, `values` (literals besides the type, such as
  `"max"`) and `variants` (the strings an `enum` takes).
- `unknownFields`: `refused` (a field the schema does not list is an error)
  or `ignored`.

A field with `fill: "resolve"` (`required: false`) can be left out: Arete
finds the account (pool, market, reserve, bank, vault, farm or launch) from
the mints you give, deepest liquidity first. An account you give is used as
is, but checked. The choice is echoed in `plan.resolved.<field>`: `address`,
`kind`, `source` (`"agent"` or `"auto"`) and `why`. Many functions start
from just a mint and an amount.

A mint can have several such accounts (one reserve per Kamino market), and
the ranking can change between calls. When the user names a market, pool,
reserve or vault, pass it. Check `plan.resolved` in a passing preview; when
the resolved account is part of what the user authorized, put its address
in the input and preview again, so the invoke cannot pick another.

An `amount` is `{ "ui": "0.1" }` in whole units of the field's `units`
token, `{ "raw": "100000000" }` in base units, or a bare integer in base
units. A bare decimal string such as `"0.1"` is refused, like any input that
does not match the schema (`sandbox-function-input-invalid`).

Kamino Lend (`KLend2g3cP87fffoy8q1mQqGKjrxjC8boSyAYavgmjD`) deposit:

```json
{
  "action": "call",
  "args": {
    "program": "KLend2g3cP87fffoy8q1mQqGKjrxjC8boSyAYavgmjD",
    "function": "transactions.obligation.deposit",
    "input": { "mint": "<token mint>", "amount": { "ui": "0.1" } }
  }
}
```

- `transactions.obligation.deposit`, `.withdraw`, `.borrow`, `.repay` take
  `mint` and `amount` (`units`: that token); `reserve` (still accepted) and
  `market` are optional: add one when the user names the market.
  `withdraw` and `repay` also take `"max"`.
- Kamino Vault `transactions.vault.*` take `mint` (`vault` optional); Kamino
  Farms `transactions.rewards.harvest` takes no input or a `mint`.
- A deposit's planned transaction creates the obligation, the user
  metadata and the reserve's farm state when they are missing, refreshes
  the reserves and the obligation, and wraps SOL from the wallet for a SOL
  reserve. It works for reserves with and without farms. Those accounts
  exist only once the deposit lands: a single preview creates nothing (see
  Each single preview stands alone); a chain carries them to its later
  steps.
- Preview with `action: "call"` first, as with any action. The preview's
  `plan` names the function and the slot it read.

A function needs every instruction it builds, inner instructions (CPIs)
included, to be allowed by the rules. `sandbox_rules` adds
`missingInstructions` to a function that needs one they do not allow, and a
call to it is refused with `sandbox-function-instruction-not-allowlisted`
before anything is planned. Only the owner can allow it; until then use
another function or an `invoke` of allowed instructions.

If you must use `invoke` for Kamino Lend, prefer the `...V2` instructions
(`depositReserveLiquidityAndObligationCollateralV2`,
`withdrawObligationCollateralAndRedeemReserveCollateralV2`): they refresh the
farm themselves. The v1 instructions only run when the instructions right
before and after them are the exact refreshes Kamino checks, and a preview
refuses a wrong order with `sandbox-kamino-refresh-sequence`, naming the
missing instruction and where it goes.

## Finding accounts

You need no SDK to fill an instruction's accounts. Arete fills every account
with a `fill` in `sandbox_rules`:

- `fixed`: the IDL's address, a sysvar, a native program or the program
  itself;
- `wallet`: the sandbox wallet;
- `derived`: the spec's PDAs, the event authority, a mint's token program
  (`base_token_program` from `base_mint`), and your associated token account
  for a mint (`user_base_token_account`);
- `read`: a field of another account you give (`pool.base_mint`).

Fills chain: give the account an action starts from (a pool, a pair, a
reserve) and Arete reads and derives the rest. Leave filled accounts out,
and check `instructions[].filled` in the preview.

An account with no `fill` has a `lookup`. Use it in this order:

1. `docs`: what the IDL says, such as a PDA's seeds. Derive a PDA with
   `sandbox_derive`.
2. `tokenAccountFor`: it is your token account for one of those mints,
   usually the associated token account (`sandbox_derive` with
   `kind: "ata"`). Create it with the baseline `createIdempotent` in the same
   action if it doesn't exist.
3. `heldBy`: read an account of that type with `program_read_account` and
   take the address from the named field.
4. `search`: the account can be searched for. Call `sandbox_find_accounts`
   with `program`, the search's `type` and `fields` holding the addresses
   you know (`a4 sandbox accounts <program> <Type> --field k=v [--any-order]`).
   It finds the account an action starts from (a pool, pair, reserve or
   vault) by the addresses it holds, using the sandbox's chain. Pools with
   zero liquidity come last, and size-ranked types such as Kamino vaults
   come largest first. Pass `anyOrder: true` when either field may hold
   either address (a DLMM pair's two mints).
5. `accountType`: an account of that type. Take it from what you already
   know (a quote, an API, an earlier transaction), from a stack you can read
   through the sandbox, or, as a fallback, search the program with your own
   RPC: `getProgramAccounts` with a memcmp for `discriminator` at offset 0
   and one for each `findBy` field you know (for a PumpSwap `Pool`,
   `base_mint` at offset 43).
6. Otherwise follow `how`: the protocol's docs, SDK or API.

`unlocks` lists what Arete fills once you give the account, so give the ones
that unlock the most first.

A preview missing accounts is refused with `sandbox-intent-invalid`. The
message leads with what you must find, then what Arete fills once those are
given. `accountGuidance` has one entry per missing account: its `lookup`, or
`waitingOn` for an account Arete will fill. Give the first group and preview
again.

Arete resolves Orca Whirlpool and Raydium CLMM tick arrays and Meteora DLMM
bin arrays itself, from live state, at preview and at invoke: leave them
out. Other accounts that depend on live state or on the direction of a trade
(which vault is the input) stay yours. Take them from the venue's quote or
API just before you act, or use a function that plans them (see Swaps).

## Swaps

There is no swap action: swap through the venue itself.

1. Prefer a `call` of a swap function the venue's program lists in
   `sandbox_rules` without `missingInstructions`. Arete plans it, wrapping
   SOL and account setup included. Jupiter lists `transactions.swap.exactIn`
   and `transactions.swap.exactOut`: `inputMint`, `outputMint`, `amount` (in
   the input mint for `exactIn`, the output mint for `exactOut`) and optional
   `slippageBps` (default 50). Arete fetches the route itself, limited to the
   venues the rules allow; never pass venues or a route.
2. Only when no swap function is callable and the rules allow the venue's own
   instructions, send one `invoke` of them, such as PumpSwap (pump-amm)
   `buy`/`sell` for a coin that has left its bonding curve.
3. Preview first, then invoke with the same arguments.

The venue, and any other program beyond the baseline, must be enabled. The
baseline already covers creating your own token accounts and wrapping or
unwrapping SOL. If a preview refuses a venue's program or instruction, try a
venue the rules allow, or tell the owner what to enable.

## Token accounts

SPL Token and Token-2022 list `transactions.tokenAccount.createAssociated`,
`transactions.tokenAccount.createWithSeed` and
`transactions.tokenAccount.transferToOwner`. Read each one's `input` in
`sandbox_rules` before calling it.

- `transactions.tokenAccount.createAssociated`: the wallet's usual
  associated token account. Give `mint`; `owner` and `payer` are the wallet
  and can be left out. Prefer it unless a seeded address is required. For a
  Token-2022 mint, the associated token program sizes the account from the
  mint and initializes ImmutableOwner itself: there is nothing to add.
- `transactions.tokenAccount.createWithSeed`: only when the user needs a
  second wallet-owned token account beside the associated one. Give `seed`
  (at most 32 bytes, not yet used for that token program) and `mint`.
  `payer` and `owner` are the wallet and can be left out. Leave
  `rentLamports` out: Arete reads the rent-exempt minimum from the chain.
  For Token-2022, leave `space` out, and leave `immutableOwner` out (it adds
  `initializeImmutableOwner`, refused unless the owner's rules name that
  instruction). For a mint that needs room in each account, such as a
  transfer-fee mint, pass `reserveExtensions: ["TransferFeeAmount"]`.

The baseline lists these programs so their instructions can run, but grants
none of their functions until the owner's rules name the function. A
function the rules do not list is refused with
`sandbox-function-not-allowlisted`.

## Exactly once

Every `sandbox_invoke` runs under an idempotency key: pass your own
(`idempotencyKey`, 1 to 128 characters) or use the generated one it returns.
A key never runs twice. Pass your own, and keep it, whenever you will need
to know whether the action ran: a generated key is lost with a lost
response.

After a timeout or a `retryable: true` error on `sandbox_invoke`, the action
may have run. Before anything else, call `sandbox_action` with the
`idempotencyKey`:

- it ran: do not repeat it;
- it was refused: fix the request and retry with a new key;
- no action has the key: retry with the same key.

From a shell, `a4 sandbox action --idempotency-key <key>` looks it up.

## Refusals

Every `sandbox_*` error has `code`, `retryable` and a `hint`; a refusal also
names the `rule` and what triggered it (`program`, `instruction`, `mint`,
`attempted`, `cap`, `remaining`). Follow the hint.

- `retryable: false`: the same call fails again. Change the request first.
- `retryable: true` on a read or `sandbox_preview`: retry the same call after
  `retryAfterSeconds`.
- `sandbox-guard-insufficient-funds`: the wallet cannot pay. Report
  `balanceLamports` and `shortfallLamports`; spend less or ask the owner to
  fund it.
- Over a spend limit: use at most `remaining`.
- `sandbox-program-not-allowlisted`, `sandbox-instruction-not-allowlisted`,
  `sandbox-action-not-granted`: only the owner can change these. Do not try to
  route around them.
- `sandbox-kamino-refresh-sequence`: a Kamino Lend v1 instruction is missing
  a refresh right before or after it. The message names the instruction and
  its position. Use the program's function (`call`) or the v2 instruction.
- `sandbox-function-not-allowlisted`: the owner's rules name other functions
  for that program; use those, or `invoke`.
- `sandbox-function-instruction-not-allowlisted`: the function needs an
  instruction the rules do not allow (`missingInstructions`); use another
  function or `invoke` until the owner allows it.
- `sandbox-guard-trial-failed`: the transaction fails when run; check
  accounts and amounts against `sandbox_rules` and `sandbox_holdings`.
- `sandbox-paused`: stop and tell the user; only the owner can resume.
- `sandbox-signer-refused`: the signing policy refused it. `policyRule` names
  the rule, with `observed`, `limit` and `hint`; `policyUpdatePending: true`
  means the owner must sign a policy update. Tell the owner.
- A preview whose guard passes but whose signer would not sign has
  `pass: false` and `warnings[]` (`sandbox-signer-policy-would-refuse`,
  `sandbox-signer-removed`, `sandbox-signer-policy-unknown`): do not invoke;
  tell the owner.
- `sandbox-instruction-refused`, `sandbox-guard-instruction-refused`: refused
  whatever the rules say, such as a raw Stake `Initialize`, `Authorize` or
  `SetLockup` naming anyone but the wallet (use the Stake functions), or a
  Kamino Lend repay of an obligation the wallet does not own.
- `sandbox-close-destination-refused`, `sandbox-guard-close-destination`: a
  token account close may only pay out to the sandbox wallet.
- `sandbox-signing-paused` (retryable, HTTP 503 with `Retry-After`): Arete
  paused all signing. Reads and previews still work; wait, then retry as in
  Exactly once.
- `sandbox-guard-lease-timeout`, `sandbox-guard-fork-unavailable`,
  `sandbox-chain-unavailable`: retryable; wait `retryAfterSeconds`.

A refused `call` reports `stages` (each stage it passed, then the one that
refused it), `failedStage` and `plan` (as far as it got). Follow its `hint`:
it names the a4 command or MCP tool to run. Before anything is built, the
`plan` stage checks the chain and refuses:

| Code                                      | What to do                                    |
| ----------------------------------------- | --------------------------------------------- |
| `sandbox-plan-insufficient-token-balance` | Fund or wrap the token first                  |
| `sandbox-plan-account-not-initialized`    | Chain what `createdBy` names before it        |
| `sandbox-plan-pool-no-liquidity`          | Pick another pool                             |
| `sandbox-plan-seat-not-claimed`           | Chain `transactions.market.setUpTrader` first |
| `sandbox-plan-amount-below-minimum`       | Raise the amount to at least `minimumAmount`  |
| `sandbox-plan-resolve-account-missing`    | Fix the account you passed                    |
| `sandbox-plan-resolve-wrong-program`      | Fix the account you passed                    |
| `sandbox-plan-resolve-wrong-type`         | Fix the account you passed                    |
| `sandbox-plan-resolve-mints-mismatch`     | Fix the account you passed                    |
| `sandbox-plan-resolve-mint-missing`       | Give the mint                                 |
| `sandbox-plan-no-<kind>-for-mints`        | Nothing of that kind exists for those mints   |
| `sandbox-plan-resolve-ambiguous`          | Pick one of the candidates and pass it        |
| `sandbox-plan-jupiter-unavailable`        | Retry                                         |
| `sandbox-plan-program-read-rate-limited`  | Wait, then retry, only if `retryable`         |

`sandbox-plan-program-read-rate-limited`: a Program Read during plan was
rate limited. With `retryable: true`, wait `retryAfterSeconds` (typically
60) and retry the same preview. With `retryable: false`, do not retry the
same call; report the refusal.

`sandbox-plan-account-not-initialized` and `sandbox-plan-seat-not-claimed`
name a step that must come first. To check the action without running that
step, preview both as a chain; run the step only when the user authorizes
it.

A Kamino Lend withdraw, borrow or repay previewed on its own is refused when
the wallet has no obligation in that market, even right after a passing
single deposit preview (a single preview creates nothing). Check that you
named the intended market and look for the obligation in
`sandbox_holdings`. To check the deposit and the borrow together, preview
them as a chain. Never deposit to make it pass unless the user explicitly
authorizes the token, market and amount.

A chained preview can be refused as a whole, or stop at one step, whose
`error` is the refusal a single preview of it would return:

| Code                                      | What to do                                                    |
| ----------------------------------------- | ------------------------------------------------------------- |
| `sandbox-preview-chain-invalid`           | Send 1 to 8 steps, each `{ call }` or `{ invoke }`            |
| `sandbox-preview-chain-timeout`           | Retry after `retryAfterSeconds`, or send fewer steps          |
| `sandbox-preview-chain-busy`              | Retry after `retryAfterSeconds`; nothing was charged          |
| `sandbox-preview-chain-state-too-large`   | Send fewer or smaller steps                                   |
| `sandbox-preview-chain-guard-unsupported` | This sandbox cannot chain: preview the steps one at a time    |
| `sandbox-preview-chain-state-unsupported` | Preview that step on its own                                  |
| `sandbox-preview-chain-cleanup-pending`   | Retry after `retryAfterSeconds`                               |
| `sandbox-rate-limited`                    | The steps did not all fit in this minute; nothing was charged |

`sandbox-intent-invalid` with reason
`sandbox-preview-chain-fill-unsupported`: Arete cannot fill an account an
earlier step creates in the same transaction; give that account in the
step.

Never try to get funds to an address the rules do not allow, change an
authority or delegate, or split an action to slip under a limit.

## What the rules do not decide

The rules decide where funds may go, not whether a trade is good. Price,
slippage within what the owner allowed, and losses are yours to manage.

Exits depend on the current rules. The rules builder turns a program's way
out on with its way in, but an owner's custom rules can leave it out. Before
opening a position, check in `sandbox_rules` that its exit (a sell,
withdraw or close) is allowed, and say so if it is not. MetaDAO redeem is
off by default and is not split's way out: while a proposal is pending,
merge is the exit; after it resolves, redeem needs the owner to turn it on.

## Reading through the sandbox

The sandbox's rules decide what you can read as well as what you can do.
`sandbox_reads` lists the programs you can read: exactly the programs the
rules enable. Then read through the sandbox:

- `program_read_account` with `address` (and optional `program`, `account`)
  decodes one account of a program in the rules.
- `read_view`, or `connect` then `subscribe`, reads a stack's live views; a
  stack opens only when every program it decodes is in the rules.

Each takes `sandbox` like the sandbox tools. If your account can only read
through sandboxes, they use the selected sandbox even without it, and are
refused with the selection codes above when none resolves; they never fall
back to your own key. A program outside the rules is refused with
`sandbox-program-not-allowlisted`, naming the `programs` left out; only the
owner can add them. A followed view stops within about a minute when the
owner changes the rules, pauses the sandbox or revokes your access.

From a shell:

```bash
a4 sandbox reads --json
a4 program account decode <address> --sandbox <id|name> --json
a4 get <Entity>/<view> --stack <stack> --sandbox <id|name> --limit 1
a4 stream <Entity>/<view> --stack <stack> --sandbox <id|name>
```

## History, holdings and the shell

`sandbox_history` and `sandbox_holdings` are read-only. Without a stdio MCP
server, the same loop runs in one-shot commands that send the same actions
and return the same results and refusals (`--json` prints them as the tools
do):

```bash
a4 sandbox list                            # granted sandboxes; * marks the one in use
a4 sandbox history --json                  # newest first, 20 per page
a4 sandbox history --status landed --since 24h --json
a4 sandbox holdings --json
a4 sandbox rules show --json
a4 sandbox accounts <program> <Type> --field <field>=<address> [--any-order]
a4 sandbox preview --call <program> <function> --input <json|@file>
a4 sandbox preview --invoke <json|@file>
a4 sandbox preview --withdraw <lamports>
a4 sandbox preview --chain <file>          # dependent steps; or repeated --step (a4 0.64.0+)
a4 sandbox invoke --call <program> <function> --input <json|@file>   # same flags as preview
a4 sandbox action --idempotency-key <key>
a4 version                                 # client version and API build, for bug reports
```

Each `a4 sandbox` command takes `--sandbox <id|name>` for that command
alone. A grant or permission refusal exits 77 (with `--json` the body is
unchanged). Selection problems exit 1:

- `sandbox-selection-required`: run `a4 sandbox list`, then
  `a4 sandbox use <id|name>`, or pass `--sandbox <id|name>`.
- `sandbox-not-configured`: the server cannot list grants, so listing and
  names do not help. Pass `--sandbox <id>` with the sandbox id you were
  given; if you have none, ask the owner for it.

Holdings list SOL, tokens and program positions: decoded Kamino and Save
obligations, volume accumulators and Kamino vault shares (`shareOf`).
`reclaimableRent` says which instruction returns an account's rent, and
appears only where the rules can allow that instruction.

Each history item has its status, decoded instructions, the Anchor events the
programs emitted, SOL and token changes and the accounts touched. Refusals
are recorded too. Use history to answer "what did you do" questions, and cite
the signature for landed actions.

`a4 sandbox rules validate <file>` checks a Rules v3 document locally, for an
owner drafting rules by hand. Nothing is sent.

## Docs

- https://docs.arete.run/sandboxes/overview/
- https://docs.arete.run/sandboxes/actions/
- https://docs.arete.run/sandboxes/accounts/
- https://docs.arete.run/sandboxes/errors/
- https://docs.arete.run/sandboxes/read-scope/
