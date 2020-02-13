# Motivation
Here I would like to explain how to calculate portfolio returns correctly.
The reason for me to write it is trading and hedging portfolios, which can be tricky. Deeper understanding of this concept would be definitely usegul.

## Example 1
* Assume you have 200$.
* Assume you have 3 investment opportunities (A, B, C).
* You decided to split your money into 3 buckets (10%, 50%, 40%) correspondingly. This gives us weights: (0.1, 0.5, 0.4). And this also means that you invested (20$, 100$, 80$) correspondingly.
* Assume that after some time your 3 portfolios worth (30$, 105$, 60$). Which corrsponds to the return from each investment is (10/20 * 100 = 50%, 5/100 * 100 = 5%, -20/80 * 100 = -25%) correspondingly. This also mean that you made 50% with base 20$, 5% with base 100$ and -25% with base 80$. It is important to know the base.
* Now the total return is -5/200 * 100% = -2.5% = 50 * 0.1 + 5 * 0.5 + (-25) * 0.4
![ReturnsWeights](https://github.com/PankoAliaksandr/Project-Portfolio-Risk-Contribution/blob/master/ReturnsAndWeights.PNG)
* This case is cleal, what about hedging and trading portfolios?
* Now when you have hadging or traiding portfolios the base normally is the whole portfolio. This leads to the fact that in this case weights for both will be 1.