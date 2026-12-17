# Getting to Yes on Bitcoin

## Soft forks, signaling, and the political economy of a rule change

Patrick Dugan · Research draft for review · December 2026

A miner can set a bit in a block header without checking all the rules that bit is supposed to announce. Bitcoin found that out the hard way in July 2015. New rules for signature encoding had taken effect. Some miners built on a block they hadn't fully checked, and other miners built on top of them. The warning that followed was addressed to people trying to figure out how much trust to put in a confirmation. A successful signaling window had given them a number. It hadn't given them the answer.

That gap is the subject of this paper. A soft fork tightens what an upgraded node accepts. Getting a network to live under the new rule involves miners enforcing it, nodes rejecting violations, and people or institutions accepting settlement on the resulting chain. Those decisions can line up so neatly that the upgrade looks like one event. The awkward cases let us see the decisions separately.

I use a curated ledger of 16 events, published counts from 23 signaling windows, and two published accounts of the 2026 BIP110 branch. The models ask what those observations can tell us and what has to be assumed. No independent raw-header replay or causal estimate of any stakeholder's influence is claimed.

## 1. What changed, and when?

Hold the prior chain history fixed. Let $V_{\rm old}(h)$ and $V_{\rm new}(h)$ be the blocks accepted under the old and new rules on that history. A soft fork satisfies $V_{\rm new}(h)\subseteq V_{\rm old}(h)$ where the new rule is enforced. Older nodes can accept a compliant block while lacking the rule that would tell them to reject a violation. If a restriction expires, its history matters; a later change in proof of work needs its own account.

That definition gives us a way to classify a rule. For history, we need a longer ledger: proposal, implementation release, signaling, lock-in, enforcement, chain continuity, economic recognition, and actual use of the feature. The 16 rows are curated observations, not 16 independent votes or a denominator for a success rate. BIP91 and BIP148 are connected to SegWit. BIP50 describes an accidental split and recovery. BIP42 records a correction with distant effects. Even a height in the ledger can mean different things: for older IsSuperMajority deployments the later 950-of-1,000 version boundary had a different effect from the earlier 750-of-1,000 boundary.

The published counts reproduce the familiar boundaries:

| Deployment | Windows examined | First window | Last window below threshold | First qualifying window | Lock-in | Active |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| SegWit | 20 | 451/2,016 | 1,440/2,016 | 2,016/2,016 | 479,808 | 481,824 |
| Taproot | 3 | 823/2,016 | 1,690/2,016 | 1,983/2,016 | 687,456 | 709,632 |

SegWit needed 1,916 signals; Taproot needed 1,815 and had a minimum activation height. This is a replay of published aggregates through the first qualifying window. It doesn't replay the full deployment state machines, median-time-past, or differing timeout rules. Nor can the SegWit counts tell us how much to credit BIP91, BIP148, an exchange policy, or any deal struck outside public view.

## 2. How much enforcement can a signal buy you?

Let $s$ be the fraction of candidate block production that signals, $e$ the fraction that enforces, $t$ the signal rate among enforcers, and $f$ the signal rate among non-enforcers. The accounting identity is $s=et+(1-e)f$. If we can independently justify $t\ge T>0$ and $f\le F<1$, then:

$$
\max\left(0,\frac{s-F}{1-F}\right)
\le e \le
\min\left(1,\frac{s}{T}\right).
$$

The bounds are sharp. For each fixed $e$, the allowed values fill the interval $[eT,e+(1-e)F]$; solving its two endpoint inequalities gives the result. Drop the lower constraint at $F=1$ and the upper at $T=0$. With no fidelity assumptions at all, the signaling count leaves every enforcement share feasible. For chain safety, enforcement has to include checking the parent, which is precisely what makes BIP66 a useful reality check.

There is another assumption hidden in the neat count of 2,016. If candidates were independent with constant signaling probability $s$, the count would be binomial. As a stress test, draw a shared signaling probability for each window and use independent draws conditional on it. In the beta-binomial version the variance becomes $ns(1-s)[1+(n-1)\rho]$. At $s=92\%$ and $n=2{,}016$:

| Within-window correlation $\rho$ | Chance of reaching 1,815 | Chance of reaching 1,916 |
| ---: | ---: | ---: |
| 0 | 99.9311% | 0.00000512% |
| .001 | 96.6073% | 0.073372% |
| .01 | 77.8978% | 12.9948% |
| .05 | 70.2098% | 38.1842% |

A favorable shared regime can make a high bar easier to clear, even as it makes an apparently comfortable lower bar less dependable. At $.01$ the variance is $21.15$ times the independent case. These are hypothetical correlations, not historical estimates. Pool concentration on its own doesn't establish the model.

## 3. When the signal becomes a rule

A voluntary signal advertises readiness. A mandatory window adds a reason to reject a block that omits the bit. In the BIP8 version studied here, the window allows $L=N-k$ omissions; the next one is invalid. BIP110 used a 1,109-of-2,016 threshold in its voluntary window and an all-signaling requirement at heights 961,632 through 963,647. The distinction matters before any transaction is evaluated under the proposed substantive restrictions. A lock-in guarantee on a branch that keeps gaining height supplies no clock-time guarantee and no proof that other nodes will follow.

For an illustration, let each candidate on a common tip independently omit the bit with probability $v=1-s$. The first forbidden candidate is the $(L+1)$st omission. Its opportunity index $T$ has mass

$$
P(T=t)=\binom{t-1}{L}v^{L+1}(1-v)^{t-L-1},\qquad t\ge L+1.
$$

By opportunity $N$, the exposure probability is $P(\operatorname{Bin}(N,v)>L)$. With no omissions allowed it simplifies to $1-s^N$. Even at 99.9% signaling it is about 86.7% over 2,016 opportunities. The 1% exposure thresholds for $L=0,100,201,907$ are about 99.999501%, 96.055715%, 91.480760%, and 57.551032%. This tells us how often the toy window presents the first conflict. It doesn't tell us how long the chains remain apart. Miners may also change what they do at the deadline, which changes the inputs to the calculation.

The BIP110 record makes the difference tangible. The reported last common block is 961,631. The separate fork archive records 2,831 mainnet blocks and eight minority SHA-256d blocks from then to the last recorded SHA-256d minority block, at 961,639 on that branch. The original feature restrictions did not reach activation under the original schedule. The branch's later proof-of-work change is a distinct event. The recorded minority block fraction, $8/2{,}839$, measures neither cumulative work nor global hashrate.

Seven reported minority-header timestamp gaps total about 477 hours. Under a fixed-difficulty, constant-rate Poisson illustration, the estimated arrival rate is 0.244565% of one block per ten minutes, with a model-based 95% interval of 0.09833% to 0.45627%. The timestamps are miner-chosen, the observation is short, allocation may have moved, and the stopping point was selected from the branch history. Treat the interval accordingly. The two published accounts corroborate parts of the chronology; they aren't independent statistical samples, and this study hasn't validated the raw headers.

## 4. What happens after a disagreement?

Suppose the branches have equal work per block. The stricter branch starts $z$ blocks behind, with a fixed share $q$ of discoveries. Let $H(z,m)$ be the probability it reaches equal work within $m$ discoveries. Then $H(0,m)=1$, $H(z,0)=0$ for $z>0$, and

$$
H(z,m)=qH(z-1,m-1)+(1-q)H(z+1,m-1).
$$

With $z=6$ and $m=144$, the exact probabilities at $q=.25,.40,.50,.60$ are approximately .00137, .08714, .61845, and .99253. A 50,000-trial simulation serves as a cross-check; the absorbing recursion is the reference, especially in the tails. Eventually the hitting probability is $(q/(1-q))^z$ for $q<1/2$ and one otherwise. Reaching a tie doesn't settle the next decision by any node, exchange, or custodian.

The March 2013 split explains why a fixed share is a fragile assumption. The incompatible branch initially had roughly 60% of the hashrate, but major pools moved to the older compatible chain. To put that kind of response in a model, let $c,d$ be committed shares, $m=1-c-d$ the mobile share, $a$ relative economic attractiveness, $\beta$ sensitivity, and $\lambda$ feedback from current allocation $q$. Use

$$
F(q)=c+m\,\sigma\!\left(\beta[2a-1+\lambda(2q-1)]\right),
$$

where $\sigma$ is the logistic function. The slope is bounded by $m\beta\lambda/2$, so a strict bound below one implies a unique globally attracting equilibrium. In the symmetric case $c=d$, $a=1/2$, the centered equation is $x=(m/2)\tanh(\beta\lambda x)$. Above the unit-slope threshold, its right side minus $x$ is strictly concave for positive $x$, starts with positive slope and is negative at $m/2$. There are two attracting outer equilibria and a repelling middle one. With $c=d=.1$, $\beta=8$, and $\lambda=1$, the shares are approximately .101356, .5, and .898644. The model shows how two different outcomes can fit the same starting rules. The history doesn't identify its coefficients.

## 5. What an activation policy can actually claim

The second SoftForkLab draft combines a first-conflict distribution with a time-varying absorbing work-deficit calculation. If a conflict occurs at $T=t$, the stricter branch starts one block behind. To lead by $b$ blocks by horizon $H$ it must cover $1+b$ units. With conditional hitting probability $G$, the uncleared mass is $\sum_{t=1}^{H}P(T=t)[1-G(H-t,1+b)]$. The model permits one conflict per stage and keeps timeout, clearance, and uncleared mass separate. It doesn't model propagation, retargeting, repeat conflicts or economic convergence.

Seven synthetic paths and nine policies supply 63 baseline comparisons. Consider the near-unanimity path: the all-signaling and budgeted mandatory rules both clear about 99.79% of the time at the equal-work criterion, yet the estimated probability of any conflicting candidate is about 100% versus 35.12%. On the tipping-point path under the modeled all-signaling fallback, raising the clearance criterion from a tie to a six-block lead drops clearance from 76.11% to 7.99%. A policy can look good until you ask what the word *clearance* is buying.

One alternative is to require evidence that someone actually validates. A hypothetical, genuinely representative sample of 128 independent hashrate-weighted validation behaviors, with at least 114 passes required, has a false-clearance probability at most .00470688 when enforcement is at most .8. Across eight windows the union bound is .03765501. The mathematics is the easy part. This study supplies no sampling frame that can deliver the independence or representativeness it assumes.

The loss model charges for delay, lack of feature clearance, any conflict, and uncleared conflict. The contested-minority scenario favors voluntary timeout over forcing under both reference and urgent costs. The regret ranking varies with assumptions and how scenarios are weighted. Nothing here estimates the benefit of a particular upgrade or the urgency of a real cryptographic break.

## 6. The work before the vote

A proposal can run out of reviewers long before it runs into a signaling threshold. The companion ledger is a purposive collection of 48 records, not a census of all review or negotiation. In the CTV implementation discussion, a synchronization defect was raised, patched, and independently checked. That is an instance of review finding and resolving a specific objection. In the LNHANCE discussion, Brandon Black reported that he added scope after feedback about what would get reviewers to engage. The private messages are unavailable. The public record supports a narrower point: who is willing to spend time reviewing a proposal can affect the design that ends up in front of them.

The public SegWit discussion offers a concrete comparison. One suggestion would have put the witness commitment at the end of the final output to make certain proofs smaller. Reviewers raised compatibility with existing mining hardware and software; the deployed rule uses the highest-index matching output. The engineering compromise is visible in the rule today. Its existence doesn't tell us what was said in every private conversation or justify an inference about anyone's motives.

So when someone says a proposal has consensus, I want to know which work has been done. What exactly will an upgraded node reject, and at which stage? What shows miners actually validate? Who can still settle safely if validators disagree? Which technical objection has a reproducible answer, and which decision depends on somebody volunteering to own the consequences? Answering those questions is more valuable than another percentage point in a signaling poll.

## Sources and reproducibility

- Source drafts: [historical and mathematical study](https://github.com/patrickdugan/Spiral/blob/c40b18e36bb92d158c5e442834b1c86d2c28d0ef/papers/SoftFork/STUDY.md), [economic and policy supplement](https://github.com/patrickdugan/Spiral/blob/c40b18e36bb92d158c5e442834b1c86d2c28d0ef/papers/SoftFork/STUDY_V2.md), [governance companion](https://github.com/patrickdugan/Spiral/blob/c40b18e36bb92d158c5e442834b1c86d2c28d0ef/papers/SoftFork/governance/STUDY.md), [48-record evidence ledger](https://github.com/patrickdugan/Spiral/blob/c40b18e36bb92d158c5e442834b1c86d2c28d0ef/papers/SoftFork/governance/evidence_ledger_v2.csv), and [63 baseline policy outcomes](https://github.com/patrickdugan/Spiral/blob/c40b18e36bb92d158c5e442834b1c86d2c28d0ef/papers/SoftFork/results/policy_outcomes.csv). The Spiral import is partial; this PR makes no claim to include the original simulator, complete ZIPs, or raw headers.
- Specifications and primary incident records: [BIP8](https://github.com/bitcoin/bips/blob/master/bip-0008.mediawiki), [BIP9](https://github.com/bitcoin/bips/blob/master/bip-0009.mediawiki), [BIP91](https://github.com/bitcoin/bips/blob/master/bip-0091.mediawiki), [BIP148](https://github.com/bitcoin/bips/blob/master/bip-0148.mediawiki), [BIP341](https://github.com/bitcoin/bips/blob/master/bip-0341.mediawiki), [BIP110](https://github.com/bitcoin/bips/blob/master/bip-0110.mediawiki), [BIP66 incident alert](https://bitcoin.org/en/alert/2015-07-04-spv-mining), [BIP50 post-mortem](https://bitcoin.org/bip/50/).
- Published inputs: [SegWit signaling aggregates](https://learnmeabitcoin.com/beginners/guide/segwit/), [Taproot signaling aggregates](https://learnmeabitcoin.com/technical/upgrades/taproot/), [Bitcoin fork archive methodology](https://bitcoin-forks.org/methods.html), [BIP110 participant history](https://bitcoinbip110.org/history/).
- Review records: [CTV implementation discussion](https://github.com/bitcoin/bitcoin/pull/21702), [LNHANCE implementation discussion](https://github.com/bitcoin/bitcoin/pull/29198), [SegWit commitment placement](https://github.com/bitcoin/bitcoin/issues/8307), [BIP141](https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki).

For publication, pin the mutable references and independently replay the headers; for policy comparisons, test a held-out historical episode and measure economic recognition separately from work. This companion leaves the BCAP report and its authorship intact.
