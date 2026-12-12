# Variance–transport stability

For a measurable random variable $X$ in $[0,1]$ almost surely and any fixed
$c$ in this interval, put $H=E|X-c|$. Then

$$\operatorname{Var}(X) \le H(1-H).$$

The Lean theorem [variance_absolute_deviation](lean/VarianceStability.lean)
proves this for general probability spaces using centered moments.
The fair coin on the endpoints attains equality for every center.

At a median, $H=1/2-W_1(P,B)$, where $P$ is the law of $X$ and $B$ is
the fair coin on the endpoints. This gives the sharp transport bound

$$\operatorname{Var}(X)+W_1(P,B)^2\le 1/4.$$

Equality in the transport bound holds for every point mass and every
law on the two endpoints, and only for those laws. Equality for a fixed
center is more restrictive. The [proof note](report/theorem.md) treats both.

## What has been checked

- Lean 4.28.0 and Mathlib cover the centered inequality, its finite version
  and supporting lemmas. The [audit](verification/audit_axioms.py) checks
  the axiom report for each top-level theorem.
- The median–transport identity, equality cases and extension to other
  transport orders are paper arguments. These are outside the Lean proof.
- The [integer checks](verification/variance_check.py) test 75,581 samples
  and 831,391 sample/center pairs including the equality criteria. Some
  samples at different sizes represent the same law.

## Reproduce

From the repository root with Python 3.11 and elan available:

```bash
set -eo pipefail
python -m pip install -r requirements.txt
python -m unittest discover -s tests -v
python verification/variance_check.py | diff -u verification/results.txt -
cd lean
lake exe cache get
log=$(mktemp)
lake env lean -DwarningAsError=true VarianceStability.lean | tee "$log"
python ../verification/audit_axioms.py VarianceStability.lean "$log"
```

## Provenance

Developed from [Experiment 001](https://github.com/blip58/ai-autonomous-research/tree/52e8e256603a8425d9e1d5aba4090a0b8453b18a)
with AI assistance. This standalone project is organized around one result.
The argument is elementary and [originality is unconfirmed](report/references.md).
