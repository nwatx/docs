# Terminology

We use the following terms and definitions:

**Quoter:** defines and places / executes trades for specific sets of tickers. Quoters are not necessarily restricted to a single exchange.

**QuoterFamily:** A set of Quoters that need to communicate with each other and can do so within the QuoterFamily.

**Strategy:** defines an overall set of quoters. For example, a strategy could be Kalshi/Polymarket arbitrage. The set of quoters then could be { Kalshi quoter, Polymarket quoter }

* Strategies internally will tick whenever a **trigger** is called.
  * Example of triggers: Orderbook Updates, Executions, Fills, etc.
