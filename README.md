### Hi, I'm Ridley

First-year Mathematics, Operational Research, Statistics and Economics (MORSE) student at the University of Warwick, interested in quantitative trading and research.

Website: https://ridders77.github.io

**Projects**

**[Market making on real order-book data](https://github.com/ridders77/market-making-sim)**: replicates Avellaneda–Stoikov, calibrates it to Binance BTCUSDT, and replays strategies on the recorded book with a queue model. Finding: adverse selection from sweep fills makes every touch strategy lose at the back of the queue; a tabular Q-learner for execution saves ~2 bp against crossing the spread.

**[Earnings move checker](https://github.com/ridders77/earnings-move-checker)**: compares the earnings move options imply with the move that happens, across 2,290 announcements for 36 US large caps (2010–2025, WRDS). Finding: options price the earnings jump about right, and no straddle strategy survives bid-ask costs.

**[Factor decay](https://github.com/ridders77/factor-decay)**: tests whether 165 published US stock-return signals keep working after publication, extending McLean & Pontiff (2016) to December 2025. Finding: returns fall 57% from in-sample levels, with no evidence that the decay sped up after 2013.

**[Are prediction markets mispriced?](https://github.com/ridders77/prediction-market-pricing)**: calibration study of Polymarket and Kalshi: 170,000+ resolved markets collected, 50,000 priced a week before close. Finding: prices are well calibrated on average, but low-volume markets show a favourite-longshot bias and high-volume markets the reverse.

**Tools:** Python (NumPy, pandas), Excel financial modelling.

These projects were coded with an AI assistant (Claude Code) under my direction. The design decisions are logged in the repos.
