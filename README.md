### Hi, I'm Ridley

First-year Mathematics, Operational Research, Statistics and Economics (MORSE) student at the University of Warwick, interested in quantitative trading and research.

**Projects**

- **[Market making on real order-book data](https://github.com/ridders77/market-making-sim)**: replicates Avellaneda–Stoikov, calibrates it to Binance BTCUSDT, and replays strategies on the recorded book with a queue model. Finding: adverse selection from sweep fills makes every touch strategy lose at the back of the queue; a tabular Q-learner for execution saves ~2 bp against crossing the spread. 160 tests, pre-registered out-of-sample tests.
- **[Are prediction markets mispriced?](https://github.com/ridders77/prediction-market-pricing)**: calibration study of 170,000+ resolved Polymarket and Kalshi markets. Prices are well calibrated on average, but low-volume markets show a favourite-longshot bias and high-volume markets the reverse.
- **Earnings move checker** (private for now): implied vs realised earnings moves for US stocks, with a WRDS study of 2,290 earnings events (2010–2025) testing whether straddles were ever worth trading after bid-ask costs.

**Tools:** Python (NumPy, pandas, SciPy, Matplotlib, pytest, Streamlit), Excel financial modelling.

Both public projects were coded with an AI assistant (Claude Code) under my direction; the research design and every judgement call are logged in each repo's DECISIONS.md.
