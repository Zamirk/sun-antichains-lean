# Sun’s divisibility antichains

[![Lean verification](https://github.com/Zamirk/sun-antichains-lean/actions/workflows/verify.yml/badge.svg?branch=main)](https://github.com/Zamirk/sun-antichains-lean/actions/workflows/verify.yml)

[Illustrated research note (PDF)](Sun-antichains.pdf) · [Proof guide](PROOF.md) · [Lean theorem](Mersenne.lean#L255-L265) · [Reproduce the results](#verification)

**Why does 1,023 need exactly five terms?** In Zhi-Wei Sun’s question, each term has the form $2^j+4^k$ for nonnegative integers $j,k$. The values must be distinct, and no term may divide another. Such a set is a *divisibility antichain*.

$$
1023 = 513 + 258 + 132 + 72 + 48.
$$

Each term contributes at most two ones in binary. The number 1,023 has ten ones, so four terms cannot suffice. The five terms above attain the minimum.

![Each of the ten binary places occurs once in the five terms.](figures/pairing.svg)

## Exact minima for Mersenne numbers

Let $m(n)$ be the fewest terms in a valid sum for $n$. The [Lean proof](Mersenne.lean#L255-L265) establishes the exact count for every Mersenne number greater than one.

$$
m(2^r-1)=\left\lceil\frac{r}{2}\right\rceil \qquad (r\ge 2).
$$

For even $r$, pair the lowest available binary place with the highest and continue inwards. One exponent in each pair is even, giving a power of four. As the terms get smaller, the largest power of two dividing them increases. That prevents one term from dividing another.

Odd lengths need a different construction. For example, $127=65+18+20+24$ uses four terms. The [proof guide](PROOF.md#odd-length) gives the construction for every odd length from three onwards.

## A sharp logarithmic bound

For $n\ge 3$ with $n\ne 4$, the [general construction](Antichains.lean#L216-L221) and [binary lower bound](Mersenne.lean#L48-L60) give

$$
\left\lceil\frac{w_2(n)}{2}\right\rceil
\le m(n) \le \left\lfloor 3\log_{10} n\right\rfloor,
$$

where $w_2(n)$ counts the ones in the binary expansion. Each carry reduces that count.

**Ten forces the coefficient 3.** The sum $10=2+3+5$ works. No allowed term equals ten. The only distinct pair is $2+8$, and two divides eight. Thus $m(10)=3$. No smaller coefficient works in $m(n)\le C\log_{10} n$ across the full domain. The best asymptotic coefficient is a separate question.

![Exact counts through 127, with Mersenne targets marked. The upper bound rises from one to six.](figures/minima.svg)

The [data](figures/minima.csv) give a minimizing set for every represented target from 3 to 127. The finite search illustrates the bounds. Lean proves them for the full range above.

## What was submitted

| Work | Scope |
|---|---|
| [Sun’s question on OEIS A226806](https://oeis.org/A226806) and [@rleshner’s proof](https://github.com/lefttosolve2/open-math-agents/pull/40957) | Every integer above one except four has a valid sum. |
| [Zamirk’s PR #269860](https://github.com/lefttosolve2/open-math-agents/pull/269860) | A shorter existence proof building on that work. It also bounds the length by $\lfloor\log_2 n\rfloor$ for $n\ge2$ other than four. |
| This repository | The sharper decimal bound, sharpness at ten, the binary lower bound and exact minima for Mersenne numbers. These extensions are outside the PR. |

## Build a representation

The general method removes up to three odd terms so the remainder is divisible by four. It solves the smaller problem and multiplies each of its terms by four. This gives a valid set within the bound, though a smaller set can exist.

For $267$ the scale is $16$. Removing $33$, $65$ and $129$ leaves $40$. Scale $10=2+3+5$ by four to finish. Try the construction with Python 3.10 or later.

```python
from graphs import represent
print(represent(267))
# [33, 65, 129, 8, 12, 20]
```

## Verification

| Lean file | Results |
|---|---|
| [Antichains.lean](Antichains.lean) | `classification` excludes precisely 1 and 4, allowing the empty sum for zero. `logarithmic`, `decimal_bound` and `ten_minimum` give the bounds and sharpness. |
| [Mersenne.lean](Mersenne.lean) | `weight_bound` controls the binary digit sum. `even_mersenne` and `odd_mersenne` construct the optimal witnesses in `mersenne_optimal`. |

With Elan, Git, Bash and Python 3.10+ installed, run these commands from the repository root.

```sh
lake update
lake exe cache get $(sed -n 's/^import \(Mathlib.*\)/\1/p' *.lean | sort -u)
lake env bash verify.sh
python3 graphs.py
git diff --exit-code -- figures/
```

The [local audit](verification/lean.txt) records 12 axiom checks and two kernel replays. The [Python script](graphs.py) checks examples of the general construction through 20,000, Mersenne lengths 2 through 64 and exact minima through 127. It reproduces both figures and the data table.

Samir Kahvedzic ([@Zamirk](https://github.com/Zamirk)) with OpenAI Codex. [Sources and scope](ATTRIBUTION.md) · [Citation](CITATION.cff) · [Apache 2.0](LICENSE).
