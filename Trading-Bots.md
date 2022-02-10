I found a whole bunch of trading bots and prediction bots. Here's a rundown of my experience with them.

 * [BSC Token Trader](https://github.com/BlockchainTokenSniper/BSCTokenSniper.git): Used v1.2 as 1.3 and later are closed source. It found over a thousand tokens, none of which passed muster. I think the code audit in particular often lags launch, so it'll miss coins for which that is true. May be useful, but not sure anymore.
 * [pancakeswap-prediction-winner](https://github.com/modagavr/pancakeswap-prediction-winner): I don't trust this. It has no "observe-only" mode or backtesting, it just wants to make all the transactions for you. I tried disabling all the actual transactions but there's another lurking in the code somewhere and when it fails (presumably because it's an empty wallet) the script dies and the traceback doesn't show where in the code the transaction comes from. Look, it's already imposing a "Karmic Tax" on all winnings and obfuscating what that tax actually is, now it's inserting transactions and I can't see where they're coming from? No. Just, no.
 * [price-prediction-bot](https://github.com/jeffersonlicet/price-prediction-bot): This one allows you to run in backtesting mode, where it shows you how much it would've won over the course of all the rounds ever. The only one that does well is the BIGGER_PAYOUT strategy, in which you always bet on the option that has the higher payout. No matter how the market goes, over time this strategy seems to pay off. It doesn't do any currency analysis, just allows you to backtest the given strategies. I guess if you have a strategy you think will do better, this is the way to test it. Ah, but it's JavaScript so I'd have to implement equivalent functionality in Python because that's what I'm coding in. And I can automate it to test all strategies against the latest data and present the results in a table for easy comparison. Hmm...

 * [bsc-swap-autotrade-bot-v1](https://github.com/godtoy/bsc-swap-autotrade-bot-v1): TBD
 * [crypto-sniper](https://github.com/zookyy/crypto-sniper): TBD
 * [DeFi_PanCakeSwapBot](https://github.com/ZainAchak/DeFi_PanCakeSwapBot): TBD
 * [LimitSwap](https://github.com/CryptoGnome/LimitSwap): TBD
 * [Pancakeswap_Sniper](https://github.com/dragunovv/Pancakeswap_Sniper): TBD
 * [Pancakeswap-sniping-bot-demo](https://github.com/aviddot/Pancakeswap-sniping-bot-demo): TBD
 * [PancakeSwapSnippingBot](https://github.com/sudiptab2100/PancakeSwapSnippingBot): Listens on Telegram for official Binance token launches on BSC, and buys them immediately.
 * [sniperbot](https://github.com/cniperbot/sniperbot): TBD
 * [top100token-ape-bot](https://github.com/valamicorp/top100token-ape-bot): TBD
 * [windows-full-SNIPEBOT-Pancakeswap-Uniswap-Pangolin-Polygon-Bakeryswap-Sushiswap](https://github.com/JesusCrypto/windows-full-SNIPEBOT-Pancakeswap-Uniswap-Pangolin-Polygon-Bakeryswap-Sushiswap): TBD

