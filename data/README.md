# Data for bi-objective scheduling of dual-source mixed-flow rotating-chamber cluster tools

## Files

| File | Contents |
|---|---|
| `instance_configurations.csv` | Configurations of the 42 Appendix Table A.1 instances. `in_table_3` identifies the instances represented in the load-port inventory table. Each LP column counts product wafers of the indicated recipe in that load port. |
| `results/threshold_grid.csv` | The 378 objective pairs in Appendix Table A.1. Each row identifies the archived feasible schedule reported for one instance and threshold combination. `seed` is the seed associated with that schedule. |
| `results/selected_resource_metrics.csv` | Selected threshold result for each instance, with resource-use counts and process-cost components. Includes the six large mixed-batch rows in Table 6. |
| `results/ablation_by_seed.csv` | Table 4. Five configurations, three cases and three solver seeds give 45 individual results. |
| `results/objective_comparisons.csv` | Table 5. Seven mixed instances, with four objective/solver configurations per instance. |
| `results/budget_extensions.csv` | The baseline and extended-budget schedules selected for E2, F2 and G2 in Section 4.2. |
| `results/figure_schedules.csv` | Source schedules and objective values for Figures 5–7. The figure PDF hashes identify the English artwork. |
| `schedules/` | Wafer-level schedules referenced by the result tables. The three figure source files preserve the original JSON bytes. The other files contain the archived physical schedule fields, and identical exports share a file. |
| `SHA256SUMS` | SHA-256 checksums for the other files in this dataset, relative to the archive root. |

## Quantities and keys

- `id`, `case` and `instance` identify an experimental instance. `n` is the number of product wafers and `H` is the production-cycle limit between chamber cleanings. `recipe` distinguishes parallel (4x1), chain (2x2) and mixed batches. `auxiliary_wafer_inventory` is the number of available physical auxiliaries. `horizon_s` is the maximum model time.
- `f_A` is the time of the last product wafer's return to its load port (seconds). `f_B` is process cost (equivalent seconds). It is the mean nonprocessing chamber residence plus the squared largest within-recipe residence range divided by twice the one-second time scale, plus one equivalent second per unused production cycle before an actual cleaning. `E` and `clean_deficit` are counts of these unused cycles.
- `mean_residence` or `mean`, and `max_within_recipe_spread` or `spread`, are in seconds. `spread_penalty` and `square_penalty` give the quadratic contribution. `n_4x1` and `n_2x2` count products. `production_4x1`, `production_2x2` and `clean_cycles` count chamber cycles. `last_explicit_operation` and `equipment_end_s` are recorded equipment event times, in seconds. The batch can finish earlier.
- `g_A`, `g_B`, `actual_A_gap` and `actual_B_gap` are fractions. `handoff_f_A` is the first-stage makespan at the start of the second stage. `primary_lower` and `secondary_lower` are the recorded bounds for their respective search scopes. The second-stage bound in the threshold study is conditional on the fixed discrete structure. `lex_best` identifies ties at the lexicographically best reported pair and `selected` identifies the retained threshold combination for that instance.
- `full` is RL-DMCT, `no_rerank` disables cut reranking, and `no_spbs` omits hierarchical initial-schedule refinement. `hem` and `scip` use the HEM and default SCIP cut policies. In the objective comparison, `A` and `B` denote single-objective schedules, `SCIP` denotes sequential SCIP, and `RL-DMCT` denotes staged optimization.
- `total_limit_s`, `charged_s`, `preparation_s`, `stage_A_s` and `stage_B_s` report the configured total limit, charged elapsed time and available phase timings. Solver seed numbers are as recorded. Blank cells indicate that the archived result has no value for that field. `charged_solver_s` in Table 5 is the cumulative duration of second-stage solver calls. `gap_A_ref_pct` and `gap_B_ref_pct` are percentage gaps to the corresponding global lower bounds. `primary_status` and `secondary_status` preserve the archived stage status.
- Paths ending in `schedule_file` resolve from the archive root. Each physical export contains `config`, `events`, `jobs`, `pairs`, `cycles` and `cmax`. Operation, cycle and wafer times are expressed in seconds. `jobs` identifies products and auxiliaries, `pairs` associates wafers with the modeled transfer pairs, and `cycles` gives the ordered chamber exposures. `config` retains the individual configuration used by the solver, including load ports, recipes, resource timings and model bounds.
- A physical export is named for the SHA-256 hash of its file bytes. Separately, `recorded_schedule_sha256` identifies the original experimental record: uncompressed JSON bytes for threshold and extension results, archived gzip bytes for ablation and objective comparisons. Figure rows give the original schedule and artwork hashes. `configuration_sha256` uses compact, sorted-key JSON for the recorded configuration without a trailing newline.
