<!-- berth-audit:header written by berth, not by the model -->
# Audit note: l40s_llama3-8b

| | |
| --- | --- |
| cell | `l40s_llama3-8b` |
| file | `data/measured/l40s_llama3-8b.jsonl` |
| raw_md5 | `472e5decfe7a6b9182f96fafdf151b03` |
| model | `claude-opus-5-5` |
| generated | 2026-11-28 |
| link base | repository root |
| schema | [schema 5](data/measured/l40s_llama3-8b.jsonl#L1 "schema") |
| source | [measured](data/measured/l40s_llama3-8b.jsonl#L1 "label_source") |
| precision | [bf16(assumed, pre-schema4)](data/measured/manifest.json#L80 "label_precision") |
| batch sizes | [1, 4, 8, 16, 32](data/measured/l40s_llama3-8b.jsonl#L1 "batch_sizes") |
| prompt tokens | [514, 2050, 7682 tokens](data/measured/l40s_llama3-8b.jsonl#L1 "prompt_tokens") |
| output tokens | [128, 256 tokens](data/measured/l40s_llama3-8b.jsonl#L1 "output_tokens") |

Every figure in the body is a cited row of the facts table, written exactly as the table writes it. Each link opens the first source line. Links are relative to the repository root. Reproduce the table with `berth audit l40s_llama3-8b --facts-only`.
<!-- /berth-audit:header -->

## What the run shows

The cell holds 60 records [record_count](data/measured/l40s_llama3-8b.jsonl#L1) (measured) of llama3-8b [label_model](data/measured/l40s_llama3-8b.jsonl#L1) (measured) on l40s [label_silicon](data/measured/l40s_llama3-8b.jsonl#L1) (self_reported). That silicon identity is self_reported [label_silicon_provenance](data/measured/l40s_llama3-8b.jsonl#L1) (self_reported) and was not established by the machine. Each configuration holds 2 records [records_per_config_min](data/measured/l40s_llama3-8b.jsonl#L8) (measured), and every median below is taken over that configuration's records alone.

Median TTFT runs from 135 ms [summary_ttft_median_low](data/measured/l40s_llama3-8b.jsonl#L23) (measured) at batch 1, 514 prompt tokens, 256 output tokens [config_b1_p514_o256](data/measured/l40s_llama3-8b.jsonl#L23) (measured) to 18.3 s [summary_ttft_median_high](data/measured/l40s_llama3-8b.jsonl#L14) (measured) at batch 32, 7682 prompt tokens, 128 output tokens [config_b32_p7682_o128](data/measured/l40s_llama3-8b.jsonl#L14) (measured). Median TPOT runs from 21.6 ms [summary_tpot_median_low](data/measured/l40s_llama3-8b.jsonl#L8) (measured) at batch 1, 514 prompt tokens, 128 output tokens [config_b1_p514_o128](data/measured/l40s_llama3-8b.jsonl#L8) (measured) to 59.2 ms [summary_tpot_median_high](data/measured/l40s_llama3-8b.jsonl#L15) (measured) at batch 32, 7682 prompt tokens, 256 output tokens [config_b32_p7682_o256](data/measured/l40s_llama3-8b.jsonl#L15) (measured).

For TTFT, the widest spread between repeated records is 6.48% [spread_ttft_widest](data/measured/l40s_llama3-8b.jsonl#L33) (measured), at batch 4, 514 prompt tokens, 128 output tokens [config_b4_p514_o128](data/measured/l40s_llama3-8b.jsonl#L33) (measured). For TPOT, the widest spread is 3.55% [spread_tpot_widest](data/measured/l40s_llama3-8b.jsonl#L17) (measured), at batch 16, 7682 prompt tokens, 128 output tokens [config_b16_p7682_o128](data/measured/l40s_llama3-8b.jsonl#L17) (measured). No configuration's repeats disagree by more than those bounds. Each bound rests on very few repeats per configuration.

## What the run does not show

The records do not show the following.
- Energy: power draw was not recorded [absent_power](data/measured/l40s_llama3-8b.jsonl#L1).
- Accuracy: output quality was not recorded [absent_quality](data/measured/l40s_llama3-8b.jsonl#L1).
- Tail latency: per-request timing was not recorded [absent_per_request](data/measured/l40s_llama3-8b.jsonl#L1), so the figures are aggregates and say nothing about the latency distribution.
- Hardware: device identity was not captured on the machine [absent_device_identity](data/measured/l40s_llama3-8b.jsonl#L1), so the silicon name is a claim, not an observation.
- Precision: precision was not recorded by the run [absent_precision](data/measured/l40s_llama3-8b.jsonl#L1).

## Where this stops

This note covers only the records traced to source hash 472e5decfe7a6b9182f96fafdf151b03 [label_raw_md5](data/measured/manifest.json#L84) (manifest). It does not confirm the hardware, the numeric precision, or any behaviour outside the measured configurations. It does not support comparison with other cells without checking their own notes.

<!-- berth-audit:appendix written by berth, not by the model -->
## Every configuration

One row per configuration, from the facts table. Each figure links to the first source line of its configuration; hover a link for its fact id. Provenance of every figure in this table: measured.

| batch | prompt tokens | output tokens | median TTFT | median TPOT |
| ---: | ---: | ---: | ---: | ---: |
| [1](data/measured/l40s_llama3-8b.jsonl#L8 "config_b1_p514_o128") | [514](data/measured/l40s_llama3-8b.jsonl#L8 "config_b1_p514_o128") | [128](data/measured/l40s_llama3-8b.jsonl#L8 "config_b1_p514_o128") | [137 ms](data/measured/l40s_llama3-8b.jsonl#L8 "ttft_median_b1_p514_o128") | [21.6 ms](data/measured/l40s_llama3-8b.jsonl#L8 "tpot_median_b1_p514_o128") |
| [1](data/measured/l40s_llama3-8b.jsonl#L23 "config_b1_p514_o256") | [514](data/measured/l40s_llama3-8b.jsonl#L23 "config_b1_p514_o256") | [256](data/measured/l40s_llama3-8b.jsonl#L23 "config_b1_p514_o256") | [135 ms](data/measured/l40s_llama3-8b.jsonl#L23 "ttft_median_b1_p514_o256") | [21.9 ms](data/measured/l40s_llama3-8b.jsonl#L23 "tpot_median_b1_p514_o256") |
| [1](data/measured/l40s_llama3-8b.jsonl#L1 "config_b1_p2050_o128") | [2050](data/measured/l40s_llama3-8b.jsonl#L1 "config_b1_p2050_o128") | [128](data/measured/l40s_llama3-8b.jsonl#L1 "config_b1_p2050_o128") | [245 ms](data/measured/l40s_llama3-8b.jsonl#L1 "ttft_median_b1_p2050_o128") | [21.9 ms](data/measured/l40s_llama3-8b.jsonl#L1 "tpot_median_b1_p2050_o128") |
| [1](data/measured/l40s_llama3-8b.jsonl#L7 "config_b1_p2050_o256") | [2050](data/measured/l40s_llama3-8b.jsonl#L7 "config_b1_p2050_o256") | [256](data/measured/l40s_llama3-8b.jsonl#L7 "config_b1_p2050_o256") | [253 ms](data/measured/l40s_llama3-8b.jsonl#L7 "ttft_median_b1_p2050_o256") | [22.2 ms](data/measured/l40s_llama3-8b.jsonl#L7 "tpot_median_b1_p2050_o256") |
| [1](data/measured/l40s_llama3-8b.jsonl#L29 "config_b1_p7682_o128") | [7682](data/measured/l40s_llama3-8b.jsonl#L29 "config_b1_p7682_o128") | [128](data/measured/l40s_llama3-8b.jsonl#L29 "config_b1_p7682_o128") | [788 ms](data/measured/l40s_llama3-8b.jsonl#L29 "ttft_median_b1_p7682_o128") | [22.9 ms](data/measured/l40s_llama3-8b.jsonl#L29 "tpot_median_b1_p7682_o128") |
| [1](data/measured/l40s_llama3-8b.jsonl#L24 "config_b1_p7682_o256") | [7682](data/measured/l40s_llama3-8b.jsonl#L24 "config_b1_p7682_o256") | [256](data/measured/l40s_llama3-8b.jsonl#L24 "config_b1_p7682_o256") | [796 ms](data/measured/l40s_llama3-8b.jsonl#L24 "ttft_median_b1_p7682_o256") | [23.3 ms](data/measured/l40s_llama3-8b.jsonl#L24 "tpot_median_b1_p7682_o256") |
| [4](data/measured/l40s_llama3-8b.jsonl#L33 "config_b4_p514_o128") | [514](data/measured/l40s_llama3-8b.jsonl#L33 "config_b4_p514_o128") | [128](data/measured/l40s_llama3-8b.jsonl#L33 "config_b4_p514_o128") | [253 ms](data/measured/l40s_llama3-8b.jsonl#L33 "ttft_median_b4_p514_o128") | [22.6 ms](data/measured/l40s_llama3-8b.jsonl#L33 "tpot_median_b4_p514_o128") |
| [4](data/measured/l40s_llama3-8b.jsonl#L5 "config_b4_p514_o256") | [514](data/measured/l40s_llama3-8b.jsonl#L5 "config_b4_p514_o256") | [256](data/measured/l40s_llama3-8b.jsonl#L5 "config_b4_p514_o256") | [247 ms](data/measured/l40s_llama3-8b.jsonl#L5 "ttft_median_b4_p514_o256") | [22.9 ms](data/measured/l40s_llama3-8b.jsonl#L5 "tpot_median_b4_p514_o256") |
| [4](data/measured/l40s_llama3-8b.jsonl#L6 "config_b4_p2050_o128") | [2050](data/measured/l40s_llama3-8b.jsonl#L6 "config_b4_p2050_o128") | [128](data/measured/l40s_llama3-8b.jsonl#L6 "config_b4_p2050_o128") | [756 ms](data/measured/l40s_llama3-8b.jsonl#L6 "ttft_median_b4_p2050_o128") | [23.8 ms](data/measured/l40s_llama3-8b.jsonl#L6 "tpot_median_b4_p2050_o128") |
| [4](data/measured/l40s_llama3-8b.jsonl#L26 "config_b4_p2050_o256") | [2050](data/measured/l40s_llama3-8b.jsonl#L26 "config_b4_p2050_o256") | [256](data/measured/l40s_llama3-8b.jsonl#L26 "config_b4_p2050_o256") | [753 ms](data/measured/l40s_llama3-8b.jsonl#L26 "ttft_median_b4_p2050_o256") | [24.2 ms](data/measured/l40s_llama3-8b.jsonl#L26 "tpot_median_b4_p2050_o256") |
| [4](data/measured/l40s_llama3-8b.jsonl#L27 "config_b4_p7682_o128") | [7682](data/measured/l40s_llama3-8b.jsonl#L27 "config_b4_p7682_o128") | [128](data/measured/l40s_llama3-8b.jsonl#L27 "config_b4_p7682_o128") | [2.97 s](data/measured/l40s_llama3-8b.jsonl#L27 "ttft_median_b4_p7682_o128") | [27.7 ms](data/measured/l40s_llama3-8b.jsonl#L27 "tpot_median_b4_p7682_o128") |
| [4](data/measured/l40s_llama3-8b.jsonl#L28 "config_b4_p7682_o256") | [7682](data/measured/l40s_llama3-8b.jsonl#L28 "config_b4_p7682_o256") | [256](data/measured/l40s_llama3-8b.jsonl#L28 "config_b4_p7682_o256") | [2.96 s](data/measured/l40s_llama3-8b.jsonl#L28 "ttft_median_b4_p7682_o256") | [28.1 ms](data/measured/l40s_llama3-8b.jsonl#L28 "tpot_median_b4_p7682_o256") |
| [8](data/measured/l40s_llama3-8b.jsonl#L46 "config_b8_p514_o128") | [514](data/measured/l40s_llama3-8b.jsonl#L46 "config_b8_p514_o128") | [128](data/measured/l40s_llama3-8b.jsonl#L46 "config_b8_p514_o128") | [408 ms](data/measured/l40s_llama3-8b.jsonl#L46 "ttft_median_b8_p514_o128") | [23.3 ms](data/measured/l40s_llama3-8b.jsonl#L46 "tpot_median_b8_p514_o128") |
| [8](data/measured/l40s_llama3-8b.jsonl#L31 "config_b8_p514_o256") | [514](data/measured/l40s_llama3-8b.jsonl#L31 "config_b8_p514_o256") | [256](data/measured/l40s_llama3-8b.jsonl#L31 "config_b8_p514_o256") | [409 ms](data/measured/l40s_llama3-8b.jsonl#L31 "ttft_median_b8_p514_o256") | [23.7 ms](data/measured/l40s_llama3-8b.jsonl#L31 "tpot_median_b8_p514_o256") |
| [8](data/measured/l40s_llama3-8b.jsonl#L4 "config_b8_p2050_o128") | [2050](data/measured/l40s_llama3-8b.jsonl#L4 "config_b8_p2050_o128") | [128](data/measured/l40s_llama3-8b.jsonl#L4 "config_b8_p2050_o128") | [1.46 s](data/measured/l40s_llama3-8b.jsonl#L4 "ttft_median_b8_p2050_o128") | [25.5 ms](data/measured/l40s_llama3-8b.jsonl#L4 "tpot_median_b8_p2050_o128") |
| [8](data/measured/l40s_llama3-8b.jsonl#L19 "config_b8_p2050_o256") | [2050](data/measured/l40s_llama3-8b.jsonl#L19 "config_b8_p2050_o256") | [256](data/measured/l40s_llama3-8b.jsonl#L19 "config_b8_p2050_o256") | [1.46 s](data/measured/l40s_llama3-8b.jsonl#L19 "ttft_median_b8_p2050_o256") | [26.0 ms](data/measured/l40s_llama3-8b.jsonl#L19 "tpot_median_b8_p2050_o256") |
| [8](data/measured/l40s_llama3-8b.jsonl#L2 "config_b8_p7682_o128") | [7682](data/measured/l40s_llama3-8b.jsonl#L2 "config_b8_p7682_o128") | [128](data/measured/l40s_llama3-8b.jsonl#L2 "config_b8_p7682_o128") | [5.87 s](data/measured/l40s_llama3-8b.jsonl#L2 "ttft_median_b8_p7682_o128") | [33.5 ms](data/measured/l40s_llama3-8b.jsonl#L2 "tpot_median_b8_p7682_o128") |
| [8](data/measured/l40s_llama3-8b.jsonl#L54 "config_b8_p7682_o256") | [7682](data/measured/l40s_llama3-8b.jsonl#L54 "config_b8_p7682_o256") | [256](data/measured/l40s_llama3-8b.jsonl#L54 "config_b8_p7682_o256") | [5.84 s](data/measured/l40s_llama3-8b.jsonl#L54 "ttft_median_b8_p7682_o256") | [34.0 ms](data/measured/l40s_llama3-8b.jsonl#L54 "tpot_median_b8_p7682_o256") |
| [16](data/measured/l40s_llama3-8b.jsonl#L9 "config_b16_p514_o128") | [514](data/measured/l40s_llama3-8b.jsonl#L9 "config_b16_p514_o128") | [128](data/measured/l40s_llama3-8b.jsonl#L9 "config_b16_p514_o128") | [757 ms](data/measured/l40s_llama3-8b.jsonl#L9 "ttft_median_b16_p514_o128") | [24.7 ms](data/measured/l40s_llama3-8b.jsonl#L9 "tpot_median_b16_p514_o128") |
| [16](data/measured/l40s_llama3-8b.jsonl#L16 "config_b16_p514_o256") | [514](data/measured/l40s_llama3-8b.jsonl#L16 "config_b16_p514_o256") | [256](data/measured/l40s_llama3-8b.jsonl#L16 "config_b16_p514_o256") | [756 ms](data/measured/l40s_llama3-8b.jsonl#L16 "ttft_median_b16_p514_o256") | [25.0 ms](data/measured/l40s_llama3-8b.jsonl#L16 "tpot_median_b16_p514_o256") |
| [16](data/measured/l40s_llama3-8b.jsonl#L52 "config_b16_p2050_o128") | [2050](data/measured/l40s_llama3-8b.jsonl#L52 "config_b16_p2050_o128") | [128](data/measured/l40s_llama3-8b.jsonl#L52 "config_b16_p2050_o128") | [2.83 s](data/measured/l40s_llama3-8b.jsonl#L52 "ttft_median_b16_p2050_o128") | [28.9 ms](data/measured/l40s_llama3-8b.jsonl#L52 "tpot_median_b16_p2050_o128") |
| [16](data/measured/l40s_llama3-8b.jsonl#L48 "config_b16_p2050_o256") | [2050](data/measured/l40s_llama3-8b.jsonl#L48 "config_b16_p2050_o256") | [256](data/measured/l40s_llama3-8b.jsonl#L48 "config_b16_p2050_o256") | [2.84 s](data/measured/l40s_llama3-8b.jsonl#L48 "ttft_median_b16_p2050_o256") | [29.5 ms](data/measured/l40s_llama3-8b.jsonl#L48 "tpot_median_b16_p2050_o256") |
| [16](data/measured/l40s_llama3-8b.jsonl#L17 "config_b16_p7682_o128") | [7682](data/measured/l40s_llama3-8b.jsonl#L17 "config_b16_p7682_o128") | [128](data/measured/l40s_llama3-8b.jsonl#L17 "config_b16_p7682_o128") | [11.7 s](data/measured/l40s_llama3-8b.jsonl#L17 "ttft_median_b16_p7682_o128") | [46.0 ms](data/measured/l40s_llama3-8b.jsonl#L17 "tpot_median_b16_p7682_o128") |
| [16](data/measured/l40s_llama3-8b.jsonl#L32 "config_b16_p7682_o256") | [7682](data/measured/l40s_llama3-8b.jsonl#L32 "config_b16_p7682_o256") | [256](data/measured/l40s_llama3-8b.jsonl#L32 "config_b16_p7682_o256") | [11.6 s](data/measured/l40s_llama3-8b.jsonl#L32 "ttft_median_b16_p7682_o256") | [45.8 ms](data/measured/l40s_llama3-8b.jsonl#L32 "tpot_median_b16_p7682_o256") |
| [32](data/measured/l40s_llama3-8b.jsonl#L39 "config_b32_p514_o128") | [514](data/measured/l40s_llama3-8b.jsonl#L39 "config_b32_p514_o128") | [128](data/measured/l40s_llama3-8b.jsonl#L39 "config_b32_p514_o128") | [1.44 s](data/measured/l40s_llama3-8b.jsonl#L39 "ttft_median_b32_p514_o128") | [27.4 ms](data/measured/l40s_llama3-8b.jsonl#L39 "tpot_median_b32_p514_o128") |
| [32](data/measured/l40s_llama3-8b.jsonl#L11 "config_b32_p514_o256") | [514](data/measured/l40s_llama3-8b.jsonl#L11 "config_b32_p514_o256") | [256](data/measured/l40s_llama3-8b.jsonl#L11 "config_b32_p514_o256") | [1.46 s](data/measured/l40s_llama3-8b.jsonl#L11 "ttft_median_b32_p514_o256") | [28.5 ms](data/measured/l40s_llama3-8b.jsonl#L11 "tpot_median_b32_p514_o256") |
| [32](data/measured/l40s_llama3-8b.jsonl#L34 "config_b32_p2050_o128") | [2050](data/measured/l40s_llama3-8b.jsonl#L34 "config_b32_p2050_o128") | [128](data/measured/l40s_llama3-8b.jsonl#L34 "config_b32_p2050_o128") | [5.64 s](data/measured/l40s_llama3-8b.jsonl#L34 "ttft_median_b32_p2050_o128") | [36.4 ms](data/measured/l40s_llama3-8b.jsonl#L34 "tpot_median_b32_p2050_o128") |
| [32](data/measured/l40s_llama3-8b.jsonl#L10 "config_b32_p2050_o256") | [2050](data/measured/l40s_llama3-8b.jsonl#L10 "config_b32_p2050_o256") | [256](data/measured/l40s_llama3-8b.jsonl#L10 "config_b32_p2050_o256") | [5.71 s](data/measured/l40s_llama3-8b.jsonl#L10 "ttft_median_b32_p2050_o256") | [37.0 ms](data/measured/l40s_llama3-8b.jsonl#L10 "tpot_median_b32_p2050_o256") |
| [32](data/measured/l40s_llama3-8b.jsonl#L14 "config_b32_p7682_o128") | [7682](data/measured/l40s_llama3-8b.jsonl#L14 "config_b32_p7682_o128") | [128](data/measured/l40s_llama3-8b.jsonl#L14 "config_b32_p7682_o128") | [18.3 s](data/measured/l40s_llama3-8b.jsonl#L14 "ttft_median_b32_p7682_o128") | [58.7 ms](data/measured/l40s_llama3-8b.jsonl#L14 "tpot_median_b32_p7682_o128") |
| [32](data/measured/l40s_llama3-8b.jsonl#L15 "config_b32_p7682_o256") | [7682](data/measured/l40s_llama3-8b.jsonl#L15 "config_b32_p7682_o256") | [256](data/measured/l40s_llama3-8b.jsonl#L15 "config_b32_p7682_o256") | [18.3 s](data/measured/l40s_llama3-8b.jsonl#L15 "ttft_median_b32_p7682_o256") | [59.2 ms](data/measured/l40s_llama3-8b.jsonl#L15 "tpot_median_b32_p7682_o256") |
<!-- /berth-audit:appendix -->
