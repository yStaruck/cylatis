<div align="center">

# Cylatis

**A crypto trading desk run by agents on your PC: real prices, controlled risk and results reported as they are.**

Today the desk trades with fictitious money.

<sub>[Português](README.md) · **English**</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/inicio-escuro.webp">
  <img src="docs/img/inicio-claro.webp" alt="Home screen: a ring with the 72 most traded coins live, the fictitious balance at the center and what is missing for the desk to buy" width="100%">
</picture>

<sub>The app's interface is in Portuguese.</sub>

</div>

## What it does

- **Live market:** about 390 cryptocurrencies, memecoins included, with search, strength and the reason behind each decision.
- **Two fictitious wallets:** short term, with trades of up to 7 days, and long term, up to 180. Buys stay among the 20 most traded coins.
- **Four agents:** each follows a different idea, with its own wallet and journal, and is compared with simply holding Bitcoin.
- **Risk:** the desk risks about 1% per trade, sets a stop on every one and pauses for 14 days if it falls 15%.
- **Your real wallet, read-only:** Phantom and other Solana wallets, MetaMask and other Ethereum wallets, or Bitcoin. It asks only for the public address, never the key.
- **Cy, the desk guide:** says in plain language whether it is time to buy, hold, sell or wait, and why. Answers come from the rules and the data; the AI on your PC only helps explain concepts.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/moedas-escuro.webp">
  <img src="docs/img/moedas-claro.webp" alt="Coins screen: live prices, the desk action for each coin and the reason" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/carteira-escuro.webp">
  <img src="docs/img/carteira-claro.webp" alt="Wallet screen: balance dial and the field to link a wallet by its public address" width="100%">
</picture>

## Where the project stands

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/resultado-escuro.webp">
  <img src="docs/img/resultado-claro.webp" alt="Results screen: live simulation and the past test, in which the desk lost 17.4%" width="100%">
</picture>

**No strategy has passed every test yet.** The criteria are written before measuring, and a strategy that fails is not tuned until it passes.

| Desk, 5 years with fees | Result | Largest drop | Trades |
| --- | --- | --- | --- |
| Short term | −17.4% | 36% | 760 |
| Long term | −4.8% | 21% | 164 |
| Holding Bitcoin | −4.4% | 67% | |

- **Best agent so far:** Termostato returned 285.5% from January 2023 to June 2025, with a largest drop of 18.8%. Holding Bitcoin returned 543.9%, with a drop of 28.1%. It passed 5 of 6 criteria and failed to prove it was not luck.
- **Real money is blocked.** The program has no code to send orders.

## Availability

In development, with no public download. The source code is private. Past results do not guarantee gains, and nothing here is investment advice.
