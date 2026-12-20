# Cross-chain integration plan

Status: planned integration for MyWallet. No live swap or provider affiliation is claimed.

## Initial scope

- Evaluate buy and sell directions across Ethereum, BNB Smart Chain, Bitcoin, Solana, and TRON. Network coverage is not a promise that every token pair is supported.
- Evaluate Relay for quotes and transaction status. Where appropriate, compare independent routes using minimum received, total fees, and estimated completion time.
- Distinguish assets by network and contract or mint, not ticker alone. For example, native BTC is not WBTC, and USDC on Ethereum is not USDC on Solana.

## Intended user flow

1. Select the payment asset and network, the receive asset and network, and a destination address.
2. Request a quote. Show the provider, minimum receive amount, total fees, and expiry. A quote does not transfer funds.
3. For eligible routes, recheck the transaction against those terms before presenting a signing confirmation on the device.
4. Track source and destination separately. A confirmed source transaction is not proof of delivery. Show pending, delivered, refunded, and unknown outcomes distinctly; do not automatically retry an unknown payment.

## Integration and release checks

- Keep provider API keys on the server; never put them in the Android bundle or public repository. Never send wallet keys or recovery phrases to the quote provider.
- Verify route eligibility, amounts, addresses, authorization scope, and expiry. Do not submit instructions the wallet cannot verify.
- Start with local fixtures, read-only quotes using public test addresses, and isolated test wallets. Verify destination settlement and refund handling before offering any route to users.
