<p align="center">
<img src="assets/cover.png" width="100%" alt="LOB feature analysis: 3D illustration of a limit order book, with teal bid blocks and coral ask blocks on either side of a gap"/>
</p>

# Limit Order Book Feature Analysis

This project builds a limit order book from exchange messages, and studies what it can tell us about the market. It extracts four features: the distribution of order sizes, the order flow imbalance, the probability of informed trading and the volatility.

## Contents

- [Getting started](#getting-started)
- [What is a limit order book?](#what-is-a-limit-order-book)
- [From messages to the book](#from-messages-to-the-book)
- [Features](#features)
- [References](#references)

## Getting started

The code runs on Linux only, because it depends on `db_lob` [8], a compiled package for Python 3.9 that is **not included** in this repository. The market data are not included either.

1. Create an environment and install the public packages:

   ```bash
   conda create --name lob python=3.9
   conda activate lob
   pip install numpy scipy pandas matplotlib seaborn tqdm scikit-learn ipykernel
   ```

2. Copy the `db_lob` files to the packages folder of the environment:

   ```bash
   SITE=$(python -c "import site; print(site.getsitepackages()[0])")
   cp path/db_lob.cpython-39-x86_64-linux-gnu.so "$SITE"
   cp -r path/db_lob-0.0.5.dist-info "$SITE"
   ```

3. Make the environment available in Jupyter:

   ```bash
   ipython kernel install --user --name=lob
   ```

| Path | Content |
| --- | --- |
| [`preprocessing/book_loader.py`](preprocessing/book_loader.py) | Reads the messages, and saves the book and the trades grouped in volume bars |
| [`preprocessing/LOB_time_evolution.py`](preprocessing/LOB_time_evolution.py) | Saves the evolution of the first levels of the book |
| [`size_distribution/`](size_distribution) | Distribution of order sizes |
| [`order_flow_imbalance/`](order_flow_imbalance) | Order flow imbalance |
| [`PIN/`](PIN) | Probability of informed trading |
| [`Volatility.ipynb`](Volatility.ipynb) | Volatility |
| [`Presentation.ipynb`](Presentation.ipynb) | Overview of the project |

## What is a limit order book?

A limit order book (LOB) is the list of all the active orders in a market at a given time. For each order it stores the side (buy or sell), the price, the volume, the time and other details.

<p align="center">
  <img src="figures/LOB.png" alt="A limit order book, with bids on the left and asks on the right of the mid price" width="600" />
</p>

- The **bid** side contains the orders to buy. The best bid is the highest price that a buyer offers.
- The **ask** side contains the orders to sell. The best ask is the lowest price that a seller accepts.

A trade happens when the two sides agree on a price. One side, called the *aggressor*, sends an order that matches an order already waiting in the book. Buyers want to pay as little as possible, so they match the lowest ask first. Sellers want to receive as much as possible, so they match the highest bid first.

### Types of orders

| Order | What it does |
| --- | --- |
| Limit order | Offers to buy or sell a quantity at a given price, and waits in the book |
| Market order | Buys or sells a quantity immediately, at the best price available |
| Cancellation | Removes an existing limit order |

## From messages to the book

The exchange sends a message for every action that can change the book. We process them with `db_lob`, an implementation of the limit order book for Deutsche Börse:

1. Read a message, and convert it to the right type.
2. Use it to update the book.
3. Repeat until the traded volume exceeds a **threshold**.
4. Group the data collected so far into a *bar*, and start again.

This means that we sample the data by market activity, and not at fixed time intervals.

| Parameter | Value | Meaning |
| --- | --- | --- |
| `volume_threshold` | 1,000,000 | Traded volume that closes a bar |
| `ticksize` | 0.0001 | Smallest possible difference between two prices |

We can follow the book over time in two ways: once per bar, or once per message that changes the book.

## Features

### Distribution of order sizes

We study how often each trade size appears, for two reasons:

1. **Large trades should be rarer.** We expect the frequency to decrease with the size.
2. **Round sizes suggest human traders.** Sizes such as 5, 10, 20 and 50 are very common, because trading screens offer buttons with round values. Algorithms often use random sizes instead. The distribution can therefore tell us something about who is trading.

### Order flow imbalance

The order flow imbalance (OFI) measures the difference between demand and supply at the best bid and ask [1]. It reflects what traders intend to do, so it can help to predict how the price will move. The multi-level version (MLOFI) extends it to the deeper levels of the book [2].

Take two consecutive events, at times $\tau_{n-1}$ and $\tau_n$. For each level $m$, let $b^m$ and $a^m$ be the bid and ask prices, and $r^m$ and $q^m$ the corresponding volumes. The change on each side is:

```math
\Delta W^m(\tau_n) = \begin{cases}
r^m(\tau_n) & \text{if } b^m(\tau_n) > b^m(\tau_{n-1}) \\
r^m(\tau_n) - r^m(\tau_{n-1}) & \text{if } b^m(\tau_n) = b^m(\tau_{n-1}) \\
-r^m(\tau_{n-1}) & \text{if } b^m(\tau_n) < b^m(\tau_{n-1})
\end{cases}
```

```math
\Delta V^m(\tau_n) = \begin{cases}
-q^m(\tau_{n-1}) & \text{if } a^m(\tau_n) > a^m(\tau_{n-1}) \\
q^m(\tau_n) - q^m(\tau_{n-1}) & \text{if } a^m(\tau_n) = a^m(\tau_{n-1}) \\
q^m(\tau_n) & \text{if } a^m(\tau_n) < a^m(\tau_{n-1})
\end{cases}
```

The imbalance over a time interval is the sum of the differences:

```math
\mathrm{MLOFI}^m(t_{k-1}, t_k) = \sum_{\{n \,\mid\, t_{k-1} < \tau_n \le t_k\}} \left[ \Delta W^m(\tau_n) - \Delta V^m(\tau_n) \right]
```

The next figures show what can happen to the first two levels of the book. In the first one, a new buy order arrives:

<p align="center">
  <img src="figures/OFI_ex1.png" alt="A new bid changes both levels, or only the second one" width="800" />
</p>

In the second one, a bid is removed:

<p align="center">
  <img src="figures/OFI_ex2.png" alt="A bid level disappears after a market order or a cancellation" width="800" />
</p>

### Probability of informed trading

The probability of informed trading (PIN) measures how likely it is that some traders act on information that the others do not have [4]. It depends on four parameters:

| Parameter | Meaning |
| --- | --- |
| $\alpha$ | Probability that new information arrives in the period |
| $\delta$ | Probability that the news is bad |
| $\mu$ | Arrival rate of informed traders |
| $\varepsilon$ | Arrival rate of uninformed traders |

<p align="center">
  <img src="figures/PIN_params.png" alt="Tree diagram of the trading process" width="800" />
  <br />
  <em>Figure from Easley et al. [4]</em>
</p>

Once we know the parameters, the PIN is:

```math
\mathrm{PIN}_t = \frac{\alpha_t \, \mu}{\alpha_t \, \mu + 2\varepsilon}
```

We estimate the parameters with the maximum likelihood method. We divide the day into intervals. In each one, the likelihood of the buy volume $V^B$ and the sell volume $V^S$ is a combination of Poisson distributions $P$:

```math
P[V^B, V^S] = (1-\alpha)\, P[V^B, \varepsilon]\, P[V^S, \varepsilon]
+ \alpha \left( \delta\, P[V^B, \varepsilon]\, P[V^S, \mu + \varepsilon]
+ (1-\delta)\, P[V^B, \mu + \varepsilon]\, P[V^S, \varepsilon] \right)
```

We then find the parameters that maximize the product of the likelihoods over the whole day.

### Volatility

The volatility of an asset tells us how much its price tends to change, and so how risky it is.

We can measure the returns at regular time intervals, or once every $n$ market orders. The second option lets us compare assets that trade at different speeds. We use the *realized volatility per trade* [7]. For the bid price $b$, it is:

```math
V^b(t_1, \dots, t_n) = \mathrm{std}\left( \left\{ r^b(t_i, t_{i+1}) \mid i = 1, \dots, n-1 \right\} \right),
\qquad r^b(t_1, t_2) = \log \frac{b(t_2)}{b(t_1)}
```

We compute it for both sides, at the best level of the book.

## References

1. R. Cont, A. Kukanov and S. Stoikov. *The Price Impact of Order Book Events*, 2013.
2. K. Xu, M. D. Gould and S. D. Howison. *Multi-Level Order-Flow Imbalance in a Limit Order Book*.
3. M. Lopez de Prado. *Advances in Financial Machine Learning*, section 19.5.1, 2018.
4. D. Easley et al. *Liquidity, Information, and Infrequently Traded Stocks*. The Journal of Finance, 51(4), 1405-1436, 1996.
5. F. Abergel, M. Anane and A. Chakraborti. *Limit Order Books*. Cambridge University Press.
6. A. B. Schmidt. *Quantitative Finance for Physicists: An Introduction*.
7. M. D. Gould et al. *Limit Order Books*. Quantitative Finance, 13(11), 1709-1742, 2013.
8. A. Perin and F. Graceffa. *db-lob, a LimitOrderBook implementation for Deutsche Börse, with NumPy interfacing*.

## Acknowledgements

Thanks to Andrea Perin and Federico Graceffa for their patience and help.

## License

Released under the [Apache License 2.0](LICENSE).
