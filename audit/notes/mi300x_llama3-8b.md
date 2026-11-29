<!-- berth-audit:header written by berth, not by the model -->
# Audit note: mi300x_llama3-8b

| | |
| --- | --- |
| cell | `mi300x_llama3-8b` |
| file | `data/measured/mi300x_llama3-8b.jsonl` |
| raw_md5 | `753c0a3bd873cfefedd6db11e4aaf7a3` |
| model | `claude-opus-5-5` |
| generated | 2026-11-28 |
| link base | repository root |
| schema | [schema 5](data/measured/mi300x_llama3-8b.jsonl#L1 "schema") |
| source | [measured](data/measured/mi300x_llama3-8b.jsonl#L1 "label_source") |
| precision | [bf16](data/measured/manifest.json#L94 "label_precision") |
| batch sizes | [1, 4, 8, 16, 32](data/measured/mi300x_llama3-8b.jsonl#L1 "batch_sizes") |
| prompt tokens | [513, 2049, 7681 tokens](data/measured/mi300x_llama3-8b.jsonl#L1 "prompt_tokens") |
| output tokens | [128, 256 tokens](data/measured/mi300x_llama3-8b.jsonl#L1 "output_tokens") |

Every figure in the body is a cited row of the facts table, written exactly as the table writes it. Each link opens the first source line. Links are relative to the repository root. Reproduce the table with `berth audit mi300x_llama3-8b --facts-only`.
<!-- /berth-audit:header -->

## What the run shows

The cell holds 60 records [record_count](data/measured/mi300x_llama3-8b.jsonl#L1) (measured) of llama3-8b [label_model](data/measured/mi300x_llama3-8b.jsonl#L1) (measured) on silicon labelled mi300x [label_silicon](data/measured/mi300x_llama3-8b.jsonl#L1) (self_reported). That silicon identity is self_reported [label_silicon_provenance](data/measured/mi300x_llama3-8b.jsonl#L1) (self_reported). Each configuration holds 2 records [records_per_config_min](data/measured/mi300x_llama3-8b.jsonl#L8) (measured), and every median below is taken over that configuration's records.

Median TTFT runs from 49.2 ms [summary_ttft_median_low](data/measured/mi300x_llama3-8b.jsonl#L8) (measured) at batch 1, 513 prompt tokens, 128 output tokens [config_b1_p513_o128](data/measured/mi300x_llama3-8b.jsonl#L8) (measured) to 10.4 s [summary_ttft_median_high](data/measured/mi300x_llama3-8b.jsonl#L14) (measured) at batch 32, 7681 prompt tokens, 128 output tokens [config_b32_p7681_o128](data/measured/mi300x_llama3-8b.jsonl#L14) (measured). Median TPOT runs from 4.66 ms [summary_tpot_median_low](data/measured/mi300x_llama3-8b.jsonl#L8) (measured) at batch 1, 513 prompt tokens, 128 output tokens [config_b1_p513_o128](data/measured/mi300x_llama3-8b.jsonl#L8) (measured) to 65.5 ms [summary_tpot_median_high](data/measured/mi300x_llama3-8b.jsonl#L14) (measured) at batch 32, 7681 prompt tokens, 128 output tokens [config_b32_p7681_o128](data/measured/mi300x_llama3-8b.jsonl#L14) (measured).

Repeated records do not agree closely everywhere. The widest TTFT spread is 24.7% [spread_ttft_widest](data/measured/mi300x_llama3-8b.jsonl#L34) (measured) and the widest TPOT spread is 18.2% [spread_tpot_widest](data/measured/mi300x_llama3-8b.jsonl#L34) (measured), both at batch 32, 2049 prompt tokens, 128 output tokens [config_b32_p2049_o128](data/measured/mi300x_llama3-8b.jsonl#L34) (measured). A median resting on records that far apart should be read with that spread in mind.

## What the run does not show

The records do not show the following.

- Power draw was not recorded [absent_power](data/measured/mi300x_llama3-8b.jsonl#L1), so efficiency cannot be judged.
- Output quality was not recorded [absent_quality](data/measured/mi300x_llama3-8b.jsonl#L1), so nothing confirms the model produced correct output at these speeds.
- Per-request timing was not recorded [absent_per_request](data/measured/mi300x_llama3-8b.jsonl#L1), so tail latency cannot be read.
- Device identity was not captured on the machine [absent_device_identity](data/measured/mi300x_llama3-8b.jsonl#L1), so the silicon label rests on the operator's statement alone.

## Where this stops

This note covers only the cell file whose source hash before migration is 753c0a3bd873cfefedd6db11e4aaf7a3 [label_raw_md5](data/measured/manifest.json#L98) (manifest). It makes no claim about other silicon, other models, or settings outside the appended table.

## Unverified

The wide spread at the configuration named above may come from a warm-up or scheduling effect in one of its records. Nothing in the table confirms the cause.

<!-- berth-audit:appendix written by berth, not by the model -->
## Every configuration

One row per configuration, from the facts table. Each figure links to the first source line of its configuration; hover a link for its fact id. Provenance of every figure in this table: measured.

| batch | prompt tokens | output tokens | median TTFT | median TPOT |
| ---: | ---: | ---: | ---: | ---: |
| [1](data/measured/mi300x_llama3-8b.jsonl#L8 "config_b1_p513_o128") | [513](data/measured/mi300x_llama3-8b.jsonl#L8 "config_b1_p513_o128") | [128](data/measured/mi300x_llama3-8b.jsonl#L8 "config_b1_p513_o128") | [49.2 ms](data/measured/mi300x_llama3-8b.jsonl#L8 "ttft_median_b1_p513_o128") | [4.66 ms](data/measured/mi300x_llama3-8b.jsonl#L8 "tpot_median_b1_p513_o128") |
| [1](data/measured/mi300x_llama3-8b.jsonl#L23 "config_b1_p513_o256") | [513](data/measured/mi300x_llama3-8b.jsonl#L23 "config_b1_p513_o256") | [256](data/measured/mi300x_llama3-8b.jsonl#L23 "config_b1_p513_o256") | [50.4 ms](data/measured/mi300x_llama3-8b.jsonl#L23 "ttft_median_b1_p513_o256") | [4.71 ms](data/measured/mi300x_llama3-8b.jsonl#L23 "tpot_median_b1_p513_o256") |
| [1](data/measured/mi300x_llama3-8b.jsonl#L1 "config_b1_p2049_o128") | [2049](data/measured/mi300x_llama3-8b.jsonl#L1 "config_b1_p2049_o128") | [128](data/measured/mi300x_llama3-8b.jsonl#L1 "config_b1_p2049_o128") | [105 ms](data/measured/mi300x_llama3-8b.jsonl#L1 "ttft_median_b1_p2049_o128") | [4.71 ms](data/measured/mi300x_llama3-8b.jsonl#L1 "tpot_median_b1_p2049_o128") |
| [1](data/measured/mi300x_llama3-8b.jsonl#L7 "config_b1_p2049_o256") | [2049](data/measured/mi300x_llama3-8b.jsonl#L7 "config_b1_p2049_o256") | [256](data/measured/mi300x_llama3-8b.jsonl#L7 "config_b1_p2049_o256") | [106 ms](data/measured/mi300x_llama3-8b.jsonl#L7 "ttft_median_b1_p2049_o256") | [4.77 ms](data/measured/mi300x_llama3-8b.jsonl#L7 "tpot_median_b1_p2049_o256") |
| [1](data/measured/mi300x_llama3-8b.jsonl#L29 "config_b1_p7681_o128") | [7681](data/measured/mi300x_llama3-8b.jsonl#L29 "config_b1_p7681_o128") | [128](data/measured/mi300x_llama3-8b.jsonl#L29 "config_b1_p7681_o128") | [364 ms](data/measured/mi300x_llama3-8b.jsonl#L29 "ttft_median_b1_p7681_o128") | [4.93 ms](data/measured/mi300x_llama3-8b.jsonl#L29 "tpot_median_b1_p7681_o128") |
| [1](data/measured/mi300x_llama3-8b.jsonl#L24 "config_b1_p7681_o256") | [7681](data/measured/mi300x_llama3-8b.jsonl#L24 "config_b1_p7681_o256") | [256](data/measured/mi300x_llama3-8b.jsonl#L24 "config_b1_p7681_o256") | [364 ms](data/measured/mi300x_llama3-8b.jsonl#L24 "ttft_median_b1_p7681_o256") | [4.98 ms](data/measured/mi300x_llama3-8b.jsonl#L24 "tpot_median_b1_p7681_o256") |
| [4](data/measured/mi300x_llama3-8b.jsonl#L33 "config_b4_p513_o128") | [513](data/measured/mi300x_llama3-8b.jsonl#L33 "config_b4_p513_o128") | [128](data/measured/mi300x_llama3-8b.jsonl#L33 "config_b4_p513_o128") | [111 ms](data/measured/mi300x_llama3-8b.jsonl#L33 "ttft_median_b4_p513_o128") | [5.47 ms](data/measured/mi300x_llama3-8b.jsonl#L33 "tpot_median_b4_p513_o128") |
| [4](data/measured/mi300x_llama3-8b.jsonl#L5 "config_b4_p513_o256") | [513](data/measured/mi300x_llama3-8b.jsonl#L5 "config_b4_p513_o256") | [256](data/measured/mi300x_llama3-8b.jsonl#L5 "config_b4_p513_o256") | [113 ms](data/measured/mi300x_llama3-8b.jsonl#L5 "ttft_median_b4_p513_o256") | [5.56 ms](data/measured/mi300x_llama3-8b.jsonl#L5 "tpot_median_b4_p513_o256") |
| [4](data/measured/mi300x_llama3-8b.jsonl#L6 "config_b4_p2049_o128") | [2049](data/measured/mi300x_llama3-8b.jsonl#L6 "config_b4_p2049_o128") | [128](data/measured/mi300x_llama3-8b.jsonl#L6 "config_b4_p2049_o128") | [340 ms](data/measured/mi300x_llama3-8b.jsonl#L6 "ttft_median_b4_p2049_o128") | [5.74 ms](data/measured/mi300x_llama3-8b.jsonl#L6 "tpot_median_b4_p2049_o128") |
| [4](data/measured/mi300x_llama3-8b.jsonl#L26 "config_b4_p2049_o256") | [2049](data/measured/mi300x_llama3-8b.jsonl#L26 "config_b4_p2049_o256") | [256](data/measured/mi300x_llama3-8b.jsonl#L26 "config_b4_p2049_o256") | [340 ms](data/measured/mi300x_llama3-8b.jsonl#L26 "ttft_median_b4_p2049_o256") | [5.80 ms](data/measured/mi300x_llama3-8b.jsonl#L26 "tpot_median_b4_p2049_o256") |
| [4](data/measured/mi300x_llama3-8b.jsonl#L27 "config_b4_p7681_o128") | [7681](data/measured/mi300x_llama3-8b.jsonl#L27 "config_b4_p7681_o128") | [128](data/measured/mi300x_llama3-8b.jsonl#L27 "config_b4_p7681_o128") | [1.66 s](data/measured/mi300x_llama3-8b.jsonl#L27 "ttft_median_b4_p7681_o128") | [6.44 ms](data/measured/mi300x_llama3-8b.jsonl#L27 "tpot_median_b4_p7681_o128") |
| [4](data/measured/mi300x_llama3-8b.jsonl#L28 "config_b4_p7681_o256") | [7681](data/measured/mi300x_llama3-8b.jsonl#L28 "config_b4_p7681_o256") | [256](data/measured/mi300x_llama3-8b.jsonl#L28 "config_b4_p7681_o256") | [1.67 s](data/measured/mi300x_llama3-8b.jsonl#L28 "ttft_median_b4_p7681_o256") | [6.55 ms](data/measured/mi300x_llama3-8b.jsonl#L28 "tpot_median_b4_p7681_o256") |
| [8](data/measured/mi300x_llama3-8b.jsonl#L46 "config_b8_p513_o128") | [513](data/measured/mi300x_llama3-8b.jsonl#L46 "config_b8_p513_o128") | [128](data/measured/mi300x_llama3-8b.jsonl#L46 "config_b8_p513_o128") | [171 ms](data/measured/mi300x_llama3-8b.jsonl#L46 "ttft_median_b8_p513_o128") | [5.93 ms](data/measured/mi300x_llama3-8b.jsonl#L46 "tpot_median_b8_p513_o128") |
| [8](data/measured/mi300x_llama3-8b.jsonl#L31 "config_b8_p513_o256") | [513](data/measured/mi300x_llama3-8b.jsonl#L31 "config_b8_p513_o256") | [256](data/measured/mi300x_llama3-8b.jsonl#L31 "config_b8_p513_o256") | [175 ms](data/measured/mi300x_llama3-8b.jsonl#L31 "ttft_median_b8_p513_o256") | [5.99 ms](data/measured/mi300x_llama3-8b.jsonl#L31 "tpot_median_b8_p513_o256") |
| [8](data/measured/mi300x_llama3-8b.jsonl#L4 "config_b8_p2049_o128") | [2049](data/measured/mi300x_llama3-8b.jsonl#L4 "config_b8_p2049_o128") | [128](data/measured/mi300x_llama3-8b.jsonl#L4 "config_b8_p2049_o128") | [667 ms](data/measured/mi300x_llama3-8b.jsonl#L4 "ttft_median_b8_p2049_o128") | [6.33 ms](data/measured/mi300x_llama3-8b.jsonl#L4 "tpot_median_b8_p2049_o128") |
| [8](data/measured/mi300x_llama3-8b.jsonl#L19 "config_b8_p2049_o256") | [2049](data/measured/mi300x_llama3-8b.jsonl#L19 "config_b8_p2049_o256") | [256](data/measured/mi300x_llama3-8b.jsonl#L19 "config_b8_p2049_o256") | [639 ms](data/measured/mi300x_llama3-8b.jsonl#L19 "ttft_median_b8_p2049_o256") | [6.41 ms](data/measured/mi300x_llama3-8b.jsonl#L19 "tpot_median_b8_p2049_o256") |
| [8](data/measured/mi300x_llama3-8b.jsonl#L2 "config_b8_p7681_o128") | [7681](data/measured/mi300x_llama3-8b.jsonl#L2 "config_b8_p7681_o128") | [128](data/measured/mi300x_llama3-8b.jsonl#L2 "config_b8_p7681_o128") | [3.25 s](data/measured/mi300x_llama3-8b.jsonl#L2 "ttft_median_b8_p7681_o128") | [10.3 ms](data/measured/mi300x_llama3-8b.jsonl#L2 "tpot_median_b8_p7681_o128") |
| [8](data/measured/mi300x_llama3-8b.jsonl#L54 "config_b8_p7681_o256") | [7681](data/measured/mi300x_llama3-8b.jsonl#L54 "config_b8_p7681_o256") | [256](data/measured/mi300x_llama3-8b.jsonl#L54 "config_b8_p7681_o256") | [3.25 s](data/measured/mi300x_llama3-8b.jsonl#L54 "ttft_median_b8_p7681_o256") | [9.27 ms](data/measured/mi300x_llama3-8b.jsonl#L54 "tpot_median_b8_p7681_o256") |
| [16](data/measured/mi300x_llama3-8b.jsonl#L9 "config_b16_p513_o128") | [513](data/measured/mi300x_llama3-8b.jsonl#L9 "config_b16_p513_o128") | [128](data/measured/mi300x_llama3-8b.jsonl#L9 "config_b16_p513_o128") | [301 ms](data/measured/mi300x_llama3-8b.jsonl#L9 "ttft_median_b16_p513_o128") | [6.16 ms](data/measured/mi300x_llama3-8b.jsonl#L9 "tpot_median_b16_p513_o128") |
| [16](data/measured/mi300x_llama3-8b.jsonl#L16 "config_b16_p513_o256") | [513](data/measured/mi300x_llama3-8b.jsonl#L16 "config_b16_p513_o256") | [256](data/measured/mi300x_llama3-8b.jsonl#L16 "config_b16_p513_o256") | [303 ms](data/measured/mi300x_llama3-8b.jsonl#L16 "ttft_median_b16_p513_o256") | [6.24 ms](data/measured/mi300x_llama3-8b.jsonl#L16 "tpot_median_b16_p513_o256") |
| [16](data/measured/mi300x_llama3-8b.jsonl#L52 "config_b16_p2049_o128") | [2049](data/measured/mi300x_llama3-8b.jsonl#L52 "config_b16_p2049_o128") | [128](data/measured/mi300x_llama3-8b.jsonl#L52 "config_b16_p2049_o128") | [1.32 s](data/measured/mi300x_llama3-8b.jsonl#L52 "ttft_median_b16_p2049_o128") | [6.99 ms](data/measured/mi300x_llama3-8b.jsonl#L52 "tpot_median_b16_p2049_o128") |
| [16](data/measured/mi300x_llama3-8b.jsonl#L48 "config_b16_p2049_o256") | [2049](data/measured/mi300x_llama3-8b.jsonl#L48 "config_b16_p2049_o256") | [256](data/measured/mi300x_llama3-8b.jsonl#L48 "config_b16_p2049_o256") | [1.36 s](data/measured/mi300x_llama3-8b.jsonl#L48 "ttft_median_b16_p2049_o256") | [7.11 ms](data/measured/mi300x_llama3-8b.jsonl#L48 "tpot_median_b16_p2049_o256") |
| [16](data/measured/mi300x_llama3-8b.jsonl#L17 "config_b16_p7681_o128") | [7681](data/measured/mi300x_llama3-8b.jsonl#L17 "config_b16_p7681_o128") | [128](data/measured/mi300x_llama3-8b.jsonl#L17 "config_b16_p7681_o128") | [4.73 s](data/measured/mi300x_llama3-8b.jsonl#L17 "ttft_median_b16_p7681_o128") | [36.7 ms](data/measured/mi300x_llama3-8b.jsonl#L17 "tpot_median_b16_p7681_o128") |
| [16](data/measured/mi300x_llama3-8b.jsonl#L32 "config_b16_p7681_o256") | [7681](data/measured/mi300x_llama3-8b.jsonl#L32 "config_b16_p7681_o256") | [256](data/measured/mi300x_llama3-8b.jsonl#L32 "config_b16_p7681_o256") | [4.71 s](data/measured/mi300x_llama3-8b.jsonl#L32 "ttft_median_b16_p7681_o256") | [23.5 ms](data/measured/mi300x_llama3-8b.jsonl#L32 "tpot_median_b16_p7681_o256") |
| [32](data/measured/mi300x_llama3-8b.jsonl#L39 "config_b32_p513_o128") | [513](data/measured/mi300x_llama3-8b.jsonl#L39 "config_b32_p513_o128") | [128](data/measured/mi300x_llama3-8b.jsonl#L39 "config_b32_p513_o128") | [558 ms](data/measured/mi300x_llama3-8b.jsonl#L39 "ttft_median_b32_p513_o128") | [7.13 ms](data/measured/mi300x_llama3-8b.jsonl#L39 "tpot_median_b32_p513_o128") |
| [32](data/measured/mi300x_llama3-8b.jsonl#L11 "config_b32_p513_o256") | [513](data/measured/mi300x_llama3-8b.jsonl#L11 "config_b32_p513_o256") | [256](data/measured/mi300x_llama3-8b.jsonl#L11 "config_b32_p513_o256") | [540 ms](data/measured/mi300x_llama3-8b.jsonl#L11 "ttft_median_b32_p513_o256") | [7.28 ms](data/measured/mi300x_llama3-8b.jsonl#L11 "tpot_median_b32_p513_o256") |
| [32](data/measured/mi300x_llama3-8b.jsonl#L34 "config_b32_p2049_o128") | [2049](data/measured/mi300x_llama3-8b.jsonl#L34 "config_b32_p2049_o128") | [128](data/measured/mi300x_llama3-8b.jsonl#L34 "config_b32_p2049_o128") | [2.47 s](data/measured/mi300x_llama3-8b.jsonl#L34 "ttft_median_b32_p2049_o128") | [9.80 ms](data/measured/mi300x_llama3-8b.jsonl#L34 "tpot_median_b32_p2049_o128") |
| [32](data/measured/mi300x_llama3-8b.jsonl#L10 "config_b32_p2049_o256") | [2049](data/measured/mi300x_llama3-8b.jsonl#L10 "config_b32_p2049_o256") | [256](data/measured/mi300x_llama3-8b.jsonl#L10 "config_b32_p2049_o256") | [2.17 s](data/measured/mi300x_llama3-8b.jsonl#L10 "ttft_median_b32_p2049_o256") | [9.92 ms](data/measured/mi300x_llama3-8b.jsonl#L10 "tpot_median_b32_p2049_o256") |
| [32](data/measured/mi300x_llama3-8b.jsonl#L14 "config_b32_p7681_o128") | [7681](data/measured/mi300x_llama3-8b.jsonl#L14 "config_b32_p7681_o128") | [128](data/measured/mi300x_llama3-8b.jsonl#L14 "config_b32_p7681_o128") | [10.4 s](data/measured/mi300x_llama3-8b.jsonl#L14 "ttft_median_b32_p7681_o128") | [65.5 ms](data/measured/mi300x_llama3-8b.jsonl#L14 "tpot_median_b32_p7681_o128") |
| [32](data/measured/mi300x_llama3-8b.jsonl#L15 "config_b32_p7681_o256") | [7681](data/measured/mi300x_llama3-8b.jsonl#L15 "config_b32_p7681_o256") | [256](data/measured/mi300x_llama3-8b.jsonl#L15 "config_b32_p7681_o256") | [10.3 s](data/measured/mi300x_llama3-8b.jsonl#L15 "ttft_median_b32_p7681_o256") | [40.0 ms](data/measured/mi300x_llama3-8b.jsonl#L15 "tpot_median_b32_p7681_o256") |
<!-- /berth-audit:appendix -->
