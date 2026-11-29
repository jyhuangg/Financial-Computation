# Financial-Computation
* 姓名：黃靖媛
* 授課教師: 王之彥教授

Python implementations of option pricing models from **Financial Computation**, a course at National Taiwan University (Spring 2024). The projects cover closed-form pricing, Monte Carlo simulation, and binomial tree models for vanilla and exotic options.

| # | Project | Methods |
|---|---|---|
| 1 | [Closed-Form Option Pricing](HW1_Closed_Form_Option.ipynb) | Martingale pricing, Monte Carlo simulation |
| 2 | [Vanilla Option Pricing](HW2_Vanilla_Options.ipynb) | Black-Scholes, Monte Carlo, CRR binomial tree, combinatorial method |
| 3 | [Rainbow Option Pricing](HW3_Rainbow_Option.ipynb) | Monte Carlo with Cholesky decomposition and variance reduction |
| 4 | [Lookback Put Option Pricing](HW4_Lookback_Put.ipynb) | CRR binomial tree, Monte Carlo, Cheuk and Vorst (1997) |
| 5 | [Arithmetic Average Call Pricing](HW5_Arithmetic_Average_Call.ipynb) | Monte Carlo simulation |

---

## 1. Closed-Form Option Pricing

Prices an option with a trapezoidal payoff defined by four strike prices (K₁ < K₂ < K₃ < K₄): the payoff rises linearly from K₁ to K₂, stays flat at K₂ − K₁ between K₂ and K₃, and falls linearly to zero at K₄.

- Derived the closed-form pricing formula by hand using the **martingale pricing method** and implemented it in Python.
- Verified the formula with **Monte Carlo simulation** (10,000 samples × 20 repetitions).

| S₀ | r | q | σ | T | K₁, K₂, K₃, K₄ | Closed-Form Value | Monte Carlo 95% CI |
|---|---|---|---|---|---|---|---|
| 100 | 5% | 2% | 50% | 0.4 | 90, 98, 102, 104 | 0.9013 | (0.8471, 0.9380) |

---

## 2. Vanilla Option Pricing

Prices European and American calls and puts with four methods:

- **Black-Scholes formulas** for European options
- **Monte Carlo simulation** for European options, with 95% confidence intervals
- **CRR binomial tree** for European and American options, including a memory-efficient version using a single column vector
- **Combinatorial method** for European options

Parameters: S₀ = 50, K = 50, r = 10%, q = 5%, σ = 40%, T = 0.5.

| Method | European Call | European Put | American Call | American Put |
|---|---|---|---|---|
| Black-Scholes | 6.0396 | 4.8356 | – | – |
| Monte Carlo | 6.0671 | 4.8191 | – | – |
| CRR binomial tree (n = 100) | 6.0260 | 4.8220 | 6.0262 | 4.9795 |
| CRR, one column vector (n = 500) | 6.0369 | 4.8329 | 6.0371 | 4.9859 |
| Combinatorial method (n = 5,000) | 6.0393 | 4.8353 | – | – |

The binomial tree prices converge to the Black-Scholes values as the number of steps increases.

---

## 3. Rainbow Option Pricing

Prices a maximum rainbow call on *n* correlated assets:

$$\text{Payoff} = \max\left(\max(S_{1,T}, S_{2,T}, \dots, S_{n,T}) - K,\ 0\right)$$

- **Correlated asset prices:** Implemented Cholesky decomposition from scratch to transform independent normal draws into correlated ones.
- **Variance reduction:** Antithetic variates combined with moment matching, and the inverse Cholesky method proposed by Wang (2008), which removes sampling correlation so that the sample covariance matches the target exactly.
- All methods are compared under common random numbers.

Parameters: 5 assets, S₀ = 95, K = 100, r = 10%, q = 5%, σ = 50%, ρ = 0.5, T = 0.5; 10,000 simulations × 20 repetitions.

| Method | Option Value | 95% CI | CI Width |
|---|---|---|---|
| Cholesky decomposition | 30.3883 | (29.6989, 31.0777) | 1.379 |
| + Antithetic variates & moment matching | 30.3904 | (30.2759, 30.5049) | 0.229 |
| + Inverse Cholesky (Wang, 2008) | 30.3745 | (30.2614, 30.4876) | 0.226 |

Variance reduction narrowed the 95% confidence interval by about 84%.

---

## 4. Lookback Put Option Pricing

Prices European and American floating-strike lookback puts, whose payoff depends on the historical maximum of the stock price:

$$\text{Payoff}_\tau = \max(S_{\max,\tau} - S_\tau,\ 0)$$

- **CRR binomial tree:** Stores a list of possible historical maxima at each node, carrying them forward from parent nodes, then prices the option by backward induction. American puts compare immediate exercise with continuation value at each state.
- **Monte Carlo simulation:** Prices the European put with a 95% confidence interval.
- **Integer-ladder method (own design):** Because the CRR up and down factors are reciprocals, each price path can be treated as a walk on an integer ladder. For a node reached after *i* steps with *j* down moves, the reachable maximum positions range from max(0, i − 2j) to i − j, so each node's list of maxima is derived directly from its position instead of being inherited and merged from parent nodes.
- **Cheuk and Vorst (1997):** Uses the ratio of the historical maximum to the current stock price as the state variable.

Parameters: S_t = 50, S_max,t = 70, r = 10%, q = 0, σ = 40%, T = 0.25, n = 100.

| Method | European | American |
|---|---|---|
| CRR binomial tree (inherited lists) | 18.7946 | 20.0000 |
| CRR binomial tree (integer-ladder method) | 18.7946 | 20.0000 |
| Monte Carlo simulation | 18.7784, 95% CI (18.6014, 18.9555) | – |

The integer-ladder method reproduces the baseline prices to four decimal places.

---

## 5. Arithmetic Average Call Pricing

Prices a European arithmetic average call, whose payoff depends on the average stock price from the issue date to maturity:

$$\text{Payoff}_\tau = \max(S_{\text{ave},\tau} - K,\ 0)$$

- **Monte Carlo simulation:** Simulates daily price paths and computes the running average, including the average already observed before the valuation date.

Parameters: S_t = 50, K = 50, r = 10%, q = 5%, σ = 80%, t = 0.25, T = 0.5, S_ave,t = 50, n = 100; 10,000 simulations × 20 repetitions.

| Method | Option Value | 95% CI |
|---|---|---|
| Monte Carlo simulation | 2.3242 | (2.2577, 2.3906) |

---

## Tools
Python, NumPy, SciPy

## References
- Wang, J.-Y. (2008). Variance Reduction for Multivariate Monte Carlo Simulation. *Journal of Derivatives*, 16, 7–28.
- Cheuk, T. H. F., & Vorst, T. C. F. (1997). Currency lookback options and observation frequency: A binomial approach. *Journal of International Money and Finance*, 16, 173–187.
