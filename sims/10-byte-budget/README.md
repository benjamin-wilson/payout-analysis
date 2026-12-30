# 10 · Count cap or byte budget?

Thirteen 43-byte outputs take 559 bytes. How many distinct payouts can every block include if the rule uses the actual output sizes? We compare two rules on the synthetic 1,000-miner mainnet population, keeping the same 559 bytes for miner outputs.

## Choose the count before the draw

For a proposed count `K`, give each miner an interval of length `p_i` proportional to work divided by output size (per-byte), or just work (equal-prize). Cap lengths at one and redistribute the remaining slots until the lengths sum to `K`. Miners at one receive their exact work share. Everyone else enters the raffle for the remaining `M` slots.

Order the raffle intervals by decreasing output size, shuffling ties. Take the intervals containing `u, u+1, …, u+M−1`, with `0 ≤ u < 1`. Each can win at most once. A prefix of length `L` contains at most `ceil(L)` points. Offset zero attains every prefix maximum together, including at all size boundaries. This gives the largest possible byte total. Each length increases with `K` until capped, so we can binary search for the largest count that always fits this draw.

## Pay exactly one reward

With a uniform offset, paying each winner `v_i = w_i / p_i` gives the right average but a varying total when prizes differ. Scaling every draw to the available reward alone changes the averages.

Instead, choose a point uniformly in the tail's work, map it linearly into the corresponding interval, and take its fractional part as `u`. Let `T` be total tail work and `S(u)` the sum of `v_i` over that draw's winners. Each winning interval contributes density `v_i / T`, so the offset has density `S(u) / T`. Pay each winner `T × v_i / S(u)`. The payments sum to `T` and multiplying by the density gives `v_i`. Integrating over the offsets where miner `i` wins gives `p_i × v_i = w_i`. Equal prizes give a uniform offset.

## Results

The table uses per-byte prizes. The last two columns estimate days between payouts for a miner with 0.1% of the pool. The count is for the original population. As in `miner_stats`, each wait estimate replaces the smallest miner with the example miner and recomputes the rule. The miner's script can change the count.

| Script mix | Recipients | P2WPKH days | Taproot days |
|---|---:|---:|---:|
| Count cap, any mix | 13 | 451 | 451 |
| All P2WPKH | 18 | 290 | 421 |
| Top 10 on 43-byte multisig, rest P2WPKH | 15 | 343 | 472 |
| 30% taproot, rest P2WPKH | 15 | 334 | 462 |
| 60% P2WPKH, 15% P2SH, 10% P2PKH, 15% taproot | 17 | 296 | 408 |
| All taproot | 13 | 336 | 451 |

In the four-script mix, equal prizes also pay 17 miners and give an estimated 313 days for either script. Per-byte prizes favor shorter waits for smaller outputs. A miner paid exactly still shares the cost of its output with the rest of the pool.

## Checks and limits

- [run.py](run.py) checks bytes, recipient count and total reward for every draw, 20,000 blocks per row. [Full results](output.txt) include both rules. Per-byte wait estimates average the offset density over 4,096 points in the example miner's interval with random tie order.
- [The model](../../lib/payout_model.py) uses exact fractions to plan the count and floating-point reward shares to simulate draws. A consensus implementation would need integer arithmetic and satoshi rounding. Address splitting has not been retested for this rule.
- The budget is fixed before the draw. Letting a finder choose between budgets raises the [selection problem](../06-dynamic-cap/README.md). See [09](../09-firmware-caps/README.md) for the firmware assumptions.

Run in this directory with Python and NumPy.

```sh
python3 test_byte_budget.py
python3 run.py > output.txt
```

Back to the [report](../../REPORT.md).
