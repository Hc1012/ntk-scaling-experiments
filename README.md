# How far does a larger gate budget take ntkmirror?

**Joseph Chames** · Independent reproduction and scaling study · Qwen2.5-0.5B-Instruct

Across six budgets, maths loss fell from 0.5926 to 0.5395. A second measurement, the residual from a diagnostic of how closely the gates can approximate a fine-tuning update, dropped sharply by 1,024 gates and then fluctuated. A lower loss did not always coincide with a smaller residual.

[Read the illustrated study](https://hc1012.github.io/ntk-scaling-experiments/) · [Open the notebook](ntkmirror_onboarding.ipynb) · [Upstream method](https://github.com/leochlon/ntkmirror)

## What changed

[ntkmirror](https://github.com/leochlon/ntkmirror) from Hassana Labs adjusts selected channels during a forward pass while keeping the original weights fixed. The experiment varies the number of channels available for adaptation. The composed run applies both maths and code adjustments.

## Results

Lower values are better in all three columns. NLL is negative log likelihood on the maths task. The residual uses a separate scale.

| Gates | Maths only NLL | Composed NLL on maths | Realised residual |
|---:|---:|---:|---:|
| 256 | 0.5926 | 0.5965 | 10.17 |
| 512 | 0.5802 | 0.5911 | 9.19 |
| 1,024 | 0.5717 | 0.5809 | 4.24 |
| 2,000 | 0.5596 | 0.5680 | 4.90 |
| 3,500 | 0.5473 | 0.5508 | 3.66 |
| 5,000 | 0.5395 | 0.5438 | 4.43 |

The table joins the [task scores](sweep_results.json) to the [reachability diagnostics](reachability_results.json) by `gates`. The unadapted maths NLL was 0.6293. The [task plots](sweep_charts.png) and [diagnostic comparison](reachability_vs_accuracy.png) show the two trends.

## Limits

These measurements cover one model on a Colab T4. They describe the budgets tested and do not identify a causal mechanism or an optimal budget for other models.

For a related measurement problem, see [what happens when the same evidence is reordered](https://github.com/Hc1012/order-dispersion-scaling).
