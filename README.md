# Solana Searcher: Backrun-Only Execution (Harmonic Searcher Network)

Backrun-only trading on Solana for tokens on pump.fun and PumpSwap.

> This repository holds the overview and the conduct declaration for our application to the Harmonic Searcher Network. The service itself is proprietary and lives in a private repository. This page describes how we will use forwarded order flow. It does not describe our internal methods.

## What we do

We run automated, directional trades on newly active pump.fun and PumpSwap tokens. Each trade is triggered by a single user transaction and placed **directly behind it**, in the same bundle. The strategy families we plan to run fall within those the network lists:

| Strategy family | How we use it |
|---|---|
| **Copy trading** (primary) | When a wallet whose buys tend to draw in other buyers makes a buy, we place one buy of our own directly behind it. This is a bet on momentum. |
| **Sniping** (optional) | When a token is created or migrates, we place one buy directly behind the launch or migration transaction. This is a bet that demand will follow. |

We will enable only the families that each validator has opted into.

![How one backrun works](docs/flow.svg)

## Declaration of conduct

This table maps each published rule of the network to our commitment.

| Network rule | Our commitment |
|---|---|
| Trade only behind the user | Every trade we send through the network goes in a bundle whose first transaction is the unchanged user transaction that triggered it. Our transaction goes directly behind it. |
| No frontrunning | We never place a transaction ahead of a user's transaction. We do not use forwarded flow to trade ahead of the user through any other path, endpoint or leader. |
| No sandwiching | We never place transactions around a user's transaction. Our entry and our exit never bracket another user's trade, and our exit is never in the same bundle as the trigger. |
| No toxic MEV | Our value comes from competing to backrun, not from making users worse off. The user executes at the price they would have had without us. |
| Every backrun on record | Before each backrun we file a record with the Harmonic compliance server that names the transaction we trade behind. We keep our own matching log of trigger, bundle and outcome for reconciliation and review. |
| Open auction, no private lanes | We compete only through the auction. Our bids are paid inside the block as tips and priority fees, and we make no side deals. |
| Disputes and review | We accept the findings of monitoring and of the independent third-party review, share our records on request, and act on warnings. |
| dontfront / jitodontfront | We honour these markers. A flagged transaction always stays at index 0, which matches our design: the user's transaction always goes first. |

![Where our trade sits in the block](docs/ordering.svg)

## Use of forwarded order flow

- **Purpose.** We use forwarded transactions only to decide whether to backrun that same transaction inside the network's auction.
- **Confidentiality.** We do not resell, share, publish or relay forwarded flow. We do not use it for any other purpose, including signals, trading on other venues or trading ahead of the user.
- **One trigger, one bundle.** Each eligible trigger leads to at most one bundle. A trade triggered by forwarded flow goes only as a backrun bundle on the network and is never sent in parallel through other paths.
- **Retention.** We keep forwarded data only as long as compliance and reconciliation require.

## Submission discipline

- **Filter first.** Eligibility and profitability checks run on our side before submission, not after.
- **No spam.** We do not send speculative crank or arbitrage spam, and we do not rely on revert protection to absorb failed attempts.
- **Healthy landed rate.** We monitor landed rate and revert rate continuously and keep flow that consistently reverts off the network.
- **Low, curated volume.** We act only on a narrow, curated set of triggers.

## Position lifecycle

![Lifecycle of one position](docs/lifecycle.svg)

We enter directly behind the trigger and exit later, after a short holding period, in an ordinary, independent transaction. The exit does not use forwarded flow and is never placed ahead of, or around, any user transaction.

## Compliance and onboarding

- **Identity.** We will complete KYC/KYB and AML screening before receiving any flow.
- **Compliance server.** We will integrate with the Harmonic compliance server so that every backrun carries a record.
- **Pilot.** We will run the 7 to 14 day pilot on sandboxed Harmonic validators and share our records and metrics.
- **Keys.** Signing keys stay on our own servers. No third party holds them.

## Contact

Identity, entity and contact details are provided through the application and KYC/KYB process, not in this repository.
