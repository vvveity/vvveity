# Stock pad

[stock.vvveity.com](https://stock.vvveity.com) · [Full docs](https://stock.vvveity.com/docs) · [Back to the overview](../README.md)

![Stock pad](../assets/stock-pad.jpg)

## Chains and engines

| Chain | Engines for new launches | What you can pair with |
|---|---|---|
| Base | Bankr, B20, Clanker | Tokenized stocks from Coinbase and ST0x, ETH, USDC, $VVVEITY, $VVV, $DIEM |
| Ethereum | Doppler | Tokenized stocks, mostly from Ondo, plus ETH and USDC |
| Robinhood Chain | Bankr, Clanker | Robinhood's tokenized stocks and USDG |
| Arc | Bankr, Clanker | USDC and a few stock tokens |
| BNB Chain | Bankr, Clanker | The stock tokens on Bankr's and Clanker's lists |
| Monad | Clanker | Clanker's list for Monad |
| X Layer | Clanker | Clanker's list for X Layer |
| Elysium | vvveity launcher, Clanker | HYPE and a stock token |
| Solana | Not open yet | |

A token lives on the chain it was launched on. There is no bridging.

## Launching

![From an idea to a live pool: choose the chain, the engine and the pair, then sign. Buying is one transaction that goes from ETH to the tokenized stock to the new token.](../assets/launch-flow.jpg)

1. Pick a chain and connect a wallet.
2. Pick an engine, then a pair.
3. Enter a name and a ticker. An image, a description and links are optional. On B20 this is the only chance to add them, because nobody owns the token afterwards.
4. Read the risk checks and sign. Doppler asks for two signatures, B20 and Bankr for one.

The wallet that launches is the creator and receives the creator's part of the fee.

## What each engine promises

| Engine | What you get |
|---|---|
| **B20** | A token with no owner, and liquidity that is burned at launch |
| **Bankr** | Locked liquidity and a 2% wallet cap for the first day |
| **Clanker** | A long list of stock and crypto pairs |
| **Doppler** | A bonding curve that moves to a permanent pool |
| **vvveity launcher** | A token with no owner, and liquidity that is burned at launch |

## Who receives the fee

| Engine | Fee per trade | How it is split | How the creator gets paid |
|---|---|---|---|
| B20 | 1% | Fees on sells go to the creator, fees on buys go to vvveity | Automatically, on every trade |
| Bankr | 0.5% to 5%, default 1% | 10% to Bankr. The rest is half vvveity, half creator side | On the Claim page |
| Clanker | 1% to 10%, default 2% | Clanker takes its protocol fee. Of the rest, 33% to vvveity and 67% to the creator | On the Claim page |
| Doppler | 2% | 47.5% creator, 50% vvveity, 2.5% Doppler | On the Claim page |
| vvveity launcher | 1% | Taken by our hook on Elysium | See the [docs](https://stock.vvveity.com/docs) |

- On Bankr, part of the creator side can go to the token's holders or its liquidity.
- Doppler launches also have a one-time 0.003 ETH creation fee. The others cost only gas.
- On Doppler, a $VVVEITY pair is split differently. The docs have the details.
- The fee and the split are fixed when the token launches. Later changes to the pad do not touch tokens that already exist.

## Buying and selling

A token priced in a stock token can only be bought with that stock token. The pad does this for you in one transaction, for example ETH → stock token → new token, and shows the route before you sign. Before it asks for a signature, it compares the quote with the known market price and simulates the transaction.

You can also trade the same pools elsewhere, for example on Uniswap.

## The numbers

![Launchpad analytics on December 22, 2026: $1.28M total volume, 395 tokens launched, 14,258 trades, 2,247 unique traders.](../assets/stats.jpg)

<sub>Captured on December 22, 2026. [See today's numbers](https://stock.vvveity.com/stats).</sub>

## Risks to know first

- **Most new tokens lose their value.** Anyone can launch one, and a launch is not an endorsement by us.
- **Thin pairs move a lot.** Some stock tokens have little liquidity. A large trade moves both the stock token and the new token.
- **The path to the stock token can cost you.** Your ETH reaches the stock token through a market we do not control, and that market has its own fee.
- **Selling right after launch returns little.** Liquidity sits above the launch price at first. Some scanners report this as a sell tax.
- **Issuers keep control of their stock tokens.** Coinbase's stock tokens, for example, can be frozen by their issuer.
- **Prices drift when the stock market is closed.** Crypto trades all day, stocks do not.
- **Rules differ by country.** Tokenized stocks are securities. Check what applies to you.

## Our contracts

| Contract | Chain | Address |
|---|---|---|
| B20 launcher | Base | [`0xE7ae8221e37D5835A71F6624DdF270399eef6056`](https://basescan.org/address/0xE7ae8221e37D5835A71F6624DdF270399eef6056) |
| B20 fee hook | Base | [`0x4951d0E1CFB915F64aB19aEd153bd6305a244088`](https://basescan.org/address/0x4951d0E1CFB915F64aB19aEd153bd6305a244088) |
| Elysium launcher | Elysium | `0x4c85772f7De6F1488FC6F9f70b4c003803c8fAfF` |

Bankr, Clanker and Doppler launches use those teams' own contracts.
