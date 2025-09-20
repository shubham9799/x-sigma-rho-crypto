# x-sigma-rho-crypto

x-sigma-rho decomposition of alternative cryptocurrencies to find orthogonal returns over stable coins.



\# x-sigma-rho



\*\*Decomposition of alternative cryptocurrencies to find orthogonal returns over stablecoins\*\*



This project explores how alternative cryptocurrencies can be decomposed into orthogonal components relative to stablecoins. The goal is to isolate independent sources of return ("orthogonal returns") that are not directly explained by the behavior of stablecoins.



---



\## 📖 Background



In traditional finance, orthogonal returns are used to identify risk premia that cannot be explained by common market factors. For crypto markets, stablecoins such as USDT, USDC, or DAI act as a reference "risk-free" or "baseline" asset.



This project applies \*\*Principal Component Analysis (PCA)\*\* to altcoin return series to find uncorrelated components:

\- \*\*First component (PC1):\*\* captures the dominant market factor (broad crypto movement vs stablecoins).

\- \*\*Second component (PC2):\*\* highlights medium-term alternative return drivers.

\- \*\*Third component (PC3):\*\* uncovers niche or residual structures.



Different \*\*time periods\*\* are analyzed to compare stability and robustness of these components.



---



\## ⚙️ Methodology



1\. \*\*Data Collection\*\*

&nbsp;  - Historical prices of alternative cryptocurrencies.

&nbsp;  - Stablecoins as reference baseline.



2\. \*\*Preprocessing\*\*

&nbsp;  - Calculate log returns.

&nbsp;  - Normalize series.



3\. \*\*Decomposition\*\*

&nbsp;  - Apply PCA to return matrices.

&nbsp;  - Extract first, second, and third principal components.

&nbsp;  - Compare across multiple time windows.



4\. \*\*Interpretation\*\*

&nbsp;  - Evaluate orthogonality relative to stablecoins.

&nbsp;  - Explore whether components represent unique return factors.



---



\## 📊 Results (Summary)



\- \*\*PC1\*\*: Explains the majority of altcoin variance, typically aligned with overall crypto market sentiment.  

\- \*\*PC2\*\*: Identifies sector- or token-specific drivers (e.g., DeFi vs. gaming tokens).  

\- \*\*PC3\*\*: Captures noise or highly idiosyncratic effects.  



Results differ when computed on short vs. long time horizons.

