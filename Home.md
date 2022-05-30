# Learning BSC

Hi there! Would you like to learn about how to use Binance Smart Chain with both Python and Solidity? Me too - let's learn together!

## Background Knowledge
Since BSC is a Layer 2 on top of Ethereum, much of the information I'm pulling from is to do with Ethereum but is still applicable. I recently watched the [Unchained 2021](https://www.youtube.com/playlist?list=PLsTlBQwiFsTFEG-cxe_FNcJFYv9nD1KmS)
conference, which had a lot of useful info. A long talk from BHIS on [Getting Started in Blockchain Security and Smart Contract Auditing](https://www.youtube.com/watch?v=WchXkMlKj9w) was even more intriguing - skip to 30 minutes in for the main content by Beau Bullock, or follow his [quick start guide](https://start.blockchainhax.com/).

## Reboot Time!
Okay, so I haven't been active on the wiki or streaming for a while, but I have been doing stuff in the background. For a start, I gave up trying to wrangle docker in Windows on WSL2, so I'm developing in Linux and I also now have a K3os Kubernetes cluster of 4 little Wyse 3040 boxes. So I'm building a whole crypto software suite to do just what I want.

For data storage, I have a SAN exposing NFS shares, and the [NFS subdir provisioner](https://github.com/kubernetes-sigs/nfs-subdir-external-provisioner/).  Just getting that all set up to the point where the networking and filesystems all worked was quite the effort. Once that was done, I added a claim for a [mongo database](https://mongodb.com) and added a pod to run it, so I have the database stored on the fileserver but running on one of the 3040s. I've also been working on a minimal shell+python container based on MiniForge3, and on top of that I built a worker node. This node uses the schedule library to run whatever tasks you want to schedule - right now it just looks in the DB for a list of tokens, and then pulls OHLC data in 4-hour intervals for each of those tokens and stuffs that in the database.

I'll post a stream showing off the new data collection, and I'll be adding new capabilities soon. This is starting to get exciting again!

## What Is The Next Big Thing?

I've learned to interact with the blockchain APIs a little, so I can get OHLC data and track new tokens. What I'd like to do now is characterize the OHLC data with expectation maximization. I have a generative approach to making random walk OHLC data but the probabilities are too complex to actually model. So what I'll do is just capture OHLC data and characterize different periods and see what the distribution looks like. Then I'll see if the EM algorithm will let me fit to that model.

## What Are The Next Steps?

 * Identify some OHLC date ranges for the 'moon', 'stable', and 'crash' model, and plot distributions.
 * Fix the problem with the lows in OHLC data being zero
 * Somehow integrate marking of crossing points in the mplfinance OHLC plot.
 * Apply filtering to new token results:
   + Is there an LP token? (Looks like the BSC token sniper shows how to do this)
   + Impose a minimum on the LP token TVL
   + Impose a minimum number of transactions
 * Switch to JupyterLab or Colab so I can easily show graphics
 * Implement some analytics, particularly exponential moving average (maybe using pandas.ewm)
 * Write function to calculate (and plot) all of the OHLC with EMAs and generate buy/sell tips
 * Do historical analysis on older tokens and generate basic statistics, but also see how it fares
 * Use some ML to evolve towards parameters (EMA decay, n_windows, etc) and some function on those that will correctly predict when to buy and sell new tokens
 * When accuracy is good enough, profit.

## The Story So Far...

**2022-02-05:** I figured out how PancakeSwap determines the current exchange rate, and how to predict that for myself, and how the slippage works. Simple stuff, baby steps, to be sure...

**2022-02-06:** I now have API keys to a few services: [BSCScan](https://bscscan.com) - the de facto place to get BSC data, [BitQuery GraphQL IDE](https://graphql.bitquery.io/ide), and [Cryptowat.ch](https://cryptowat.ch). I now have a suitable query to find new tokens, and to get OHLC data for those new tokens.

**2022-02-07:** Found [BSC Token Sniper](https://github.com/BlockchainTokenSniper/BSCTokenSniper) and in particular [v1.2 in an old commit](https://github.com/BlockchainTokenSniper/BSCTokenSniper/tree/b2c0557b3e5b76bc9c3242472b54c8ee6280fd89/BSCTokenSniper%20v1.2) which was released as source. Reviewed code - it listens for tokens that have been recently created and for which liquidity has just been added. It does a mini audit and then buys that token. You can sell again when the value goes up. Later versions can also auto-sell but are closed source. Will try and report results.

**2022-02-09:** BSC Token Sniper was disappointing - over a thousand tokens, none of which passed muster. Found a whole slew of additional [[Trading Bots|trading bots]], will look over code and try some of them out to see if they're any good. Found EMA calculation - take any timeseries in pandas, calculate `ts.ewm(span= n_periods, adjust= False)` to get the corresponding EMA timeseries.

**2022-02-10:** Started writing JupyterLab notebook to work through the problem of playing the PCS prediction game.

**2022-02-22:** I wrote some code to generate random walk OHLC data generated by different statistical models. I intend to use expectation maximization to recreate those models from the OHLC data and then apply the same technique to real-world OHLC data. All I can calculate right now is P(#trades >= #observed_trades), which successfully distinguishes between models if they have a strong enough separation in the λ parameter. I want to multiply that by P(#observed-trades random walk leads to observed OHLC slice) and then eventually by P(given model leads to observed ema crossings) but I have no idea how to calculate that one! Once I have the probability calculations in hand I should be able to just run the EM iteration for a while and converge to the right model.


## Topics To Cover In General

On watching the videos mentioned above, I immediately thought "Hey I could do this!" With that inspiration in mind, I'm starting a video series about me actually trying to learn how, and translate my existing security skills into cryptocurrency-related and smart contract skills. As I learn, I'll be posting the results to this repository and its wiki. Specific topics will include:

### Scripted Analysis and Trading

* Writing a BSC Analysis Script - this will be a kind of tips system, alerting me to potentially booming coins, but I'd to my own follow-on analysis and trading.
  + Find a list of tokens that are say <5 days old, and grab all the OHLC data for each token, as well as TVL on the associated LP token - there is a bscscan page (API?) to get LP token transfers over time.
    * [The Bit Times: New BSC Coins](https://thebittimes.com/list-coins-BSC.html)
    * [PooCoin New BSC Tokens](https://poocoin.app/ape)
  + How much due diligence can be automated here?
    * [PooCoin Rugcheck for BSC Tokens](https://poocoin.app/rugcheck)
  + Do some kind of trend analysis, maybe calculate exponential moving averages or somesuch
  + Figure out which tokens look like this and alert when they are found:
![Common chart shape for new tokens](images/new-token-chart.png?raw=true "Common chart shape for new tokens")
* Writing a Trading Script - the next level upgrade to the analysis script is obviously automated conditional trades.
  + It should constantly monitor a given set of currencies, and for each currency obtain OHLC data and calculate a set of indicators
  + It should allow for the user to specify and maintain a list of (`trigger_conditions`, `trade`) where the `trigger_conditions` might say something like "`EMA_2` just went higher than `EMA_1`
  + It should be able to control a wallet, interact directly (or via bscscan) with the blockchain, and make trades if the right conditions are met
  + A web frontend would be awesome
  + I'm not going to trust the script to add its own trades, just to execute ones I enter, once the conditions are right

### Smart Contracts

* Setting up a BSC development/testing environment
  + Set up a VM and/or docker images to run Python BSC scripts
  + Set up a VM and/or docker images to run a Ganache/Truffle/Remix/Metamask environment with [Damn Vulnerable DeFi](https://www.damnvulnerabledefi.xyz/)
* Writing Smart Contracts
* Auditing Smart Contracts
