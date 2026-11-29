<!-- berth-audit:header written by berth, not by the model -->
# Audit note: a100-80g_llama3-8b

| | |
| --- | --- |
| cell | `a100-80g_llama3-8b` |
| file | `data/measured/a100-80g_llama3-8b.jsonl` |
| raw_md5 | `817515ef5f68735f15d7fab1ed7011c2` |
| model | `claude-opus-5-5` |
| generated | 2026-11-28 |
| link base | repository root |
| schema | [schema 5](data/measured/a100-80g_llama3-8b.jsonl#L1 "schema") |
| source | [measured](data/measured/a100-80g_llama3-8b.jsonl#L1 "label_source") |
| precision | [bf16](data/measured/manifest.json#L10 "label_precision") |
| batch sizes | [1, 4, 8, 16, 32](data/measured/a100-80g_llama3-8b.jsonl#L1 "batch_sizes") |
| prompt tokens | [513, 2049, 7681 tokens](data/measured/a100-80g_llama3-8b.jsonl#L1 "prompt_tokens") |
| output tokens | [128, 256 tokens](data/measured/a100-80g_llama3-8b.jsonl#L1 "output_tokens") |

Every figure in the body is a cited row of the facts table, written exactly as the table writes it. Each link opens the first source line. Links are relative to the repository root. Reproduce the table with `berth audit a100-80g_llama3-8b --facts-only`.
<!-- /berth-audit:header -->

## What the run shows

The cell holds 60 records [record_count](data/measured/a100-80g_llama3-8b.jsonl#L1) (measured) of llama3-8b [label_model](data/measured/a100-80g_llama3-8b.jsonl#L1) (measured) on a100-80g [label_silicon](data/measured/a100-80g_llama3-8b.jsonl#L1) (captured). The silicon identity is marked captured [label_silicon_provenance](data/measured/a100-80g_llama3-8b.jsonl#L1) (captured) on every record. Each configuration holds 2 records [records_per_config_min](data/measured/a100-80g_llama3-8b.jsonl#L8) (measured), and every median below is taken over that many records.

Median time to first token runs from 88.9 ms [summary_ttft_median_low](data/measured/a100-80g_llama3-8b.jsonl#L23) (measured) at batch 1, 513 prompt tokens, 256 output tokens [config_b1_p513_o256](data/measured/a100-80g_llama3-8b.jsonl#L23) (measured) to 11.0 s [summary_ttft_median_high](data/measured/a100-80g_llama3-8b.jsonl#L15) (measured) at batch 32, 7681 prompt tokens, 256 output tokens [config_b32_p7681_o256](data/measured/a100-80g_llama3-8b.jsonl#L15) (measured).

Median time per output token runs from 10.6 ms [summary_tpot_median_low](data/measured/a100-80g_llama3-8b.jsonl#L8) (measured) at batch 1, 513 prompt tokens, 128 output tokens [config_b1_p513_o128](data/measured/a100-80g_llama3-8b.jsonl#L8) (measured) to 101 ms [summary_tpot_median_high](data/measured/a100-80g_llama3-8b.jsonl#L14) (measured) at batch 32, 7681 prompt tokens, 128 output tokens [config_b32_p7681_o128](data/measured/a100-80g_llama3-8b.jsonl#L14) (measured).

Repeated records agree closely on time to first token. The widest relative spread is 2.18% [spread_ttft_widest](data/measured/a100-80g_llama3-8b.jsonl#L1) (measured), at batch 1, 2049 prompt tokens, 128 output tokens [config_b1_p2049_o128](data/measured/a100-80g_llama3-8b.jsonl#L1) (measured). They agree more closely still on time per output token, where the widest relative spread is 0.584% [spread_tpot_widest](data/measured/a100-80g_llama3-8b.jsonl#L2) (measured), at batch 8, 7681 prompt tokens, 128 output tokens [config_b8_p7681_o128](data/measured/a100-80g_llama3-8b.jsonl#L2) (measured).

## What the run does not show

The records do not show the following:

* Power: power draw was not recorded [absent_power](data/measured/a100-80g_llama3-8b.jsonl#L1).
* Quality: output quality was not recorded [absent_quality](data/measured/a100-80g_llama3-8b.jsonl#L1).
* Request-level timing: per-request timing was not recorded [absent_per_request](data/measured/a100-80g_llama3-8b.jsonl#L1). Each record holds aggregate timings, so tail latency cannot be read from this cell.

The spreads above rest on only 2 records [records_per_config_min](data/measured/a100-80g_llama3-8b.jsonl#L8) (measured) per configuration. They bound the disagreement among those records and say little about variation across separate sessions.

## Where this stops

This note covers only this cell file, traced to the source hash 817515ef5f68735f15d7fab1ed7011c2 [label_raw_md5](data/measured/manifest.json#L14) (manifest). It makes no comparison with other silicon or other models. It makes no claim about configurations outside those in the appended table.

## Unverified

The captured silicon label is assumed to reflect the device that actually served every record. Nothing in the table confirms that the runs were free of background load or thermal throttling.

<!-- berth-audit:appendix written by berth, not by the model -->
## Every configuration

One row per configuration, from the facts table. Each figure links to the first source line of its configuration; hover a link for its fact id. Provenance of every figure in this table: measured.

| batch | prompt tokens | output tokens | median TTFT | median TPOT |
| ---: | ---: | ---: | ---: | ---: |
| [1](data/measured/a100-80g_llama3-8b.jsonl#L8 "config_b1_p513_o128") | [513](data/measured/a100-80g_llama3-8b.jsonl#L8 "config_b1_p513_o128") | [128](data/measured/a100-80g_llama3-8b.jsonl#L8 "config_b1_p513_o128") | [90.2 ms](data/measured/a100-80g_llama3-8b.jsonl#L8 "ttft_median_b1_p513_o128") | [10.6 ms](data/measured/a100-80g_llama3-8b.jsonl#L8 "tpot_median_b1_p513_o128") |
| [1](data/measured/a100-80g_llama3-8b.jsonl#L23 "config_b1_p513_o256") | [513](data/measured/a100-80g_llama3-8b.jsonl#L23 "config_b1_p513_o256") | [256](data/measured/a100-80g_llama3-8b.jsonl#L23 "config_b1_p513_o256") | [88.9 ms](data/measured/a100-80g_llama3-8b.jsonl#L23 "ttft_median_b1_p513_o256") | [10.7 ms](data/measured/a100-80g_llama3-8b.jsonl#L23 "tpot_median_b1_p513_o256") |
| [1](data/measured/a100-80g_llama3-8b.jsonl#L1 "config_b1_p2049_o128") | [2049](data/measured/a100-80g_llama3-8b.jsonl#L1 "config_b1_p2049_o128") | [128](data/measured/a100-80g_llama3-8b.jsonl#L1 "config_b1_p2049_o128") | [185 ms](data/measured/a100-80g_llama3-8b.jsonl#L1 "ttft_median_b1_p2049_o128") | [10.7 ms](data/measured/a100-80g_llama3-8b.jsonl#L1 "tpot_median_b1_p2049_o128") |
| [1](data/measured/a100-80g_llama3-8b.jsonl#L7 "config_b1_p2049_o256") | [2049](data/measured/a100-80g_llama3-8b.jsonl#L7 "config_b1_p2049_o256") | [256](data/measured/a100-80g_llama3-8b.jsonl#L7 "config_b1_p2049_o256") | [190 ms](data/measured/a100-80g_llama3-8b.jsonl#L7 "ttft_median_b1_p2049_o256") | [10.8 ms](data/measured/a100-80g_llama3-8b.jsonl#L7 "tpot_median_b1_p2049_o256") |
| [1](data/measured/a100-80g_llama3-8b.jsonl#L29 "config_b1_p7681_o128") | [7681](data/measured/a100-80g_llama3-8b.jsonl#L29 "config_b1_p7681_o128") | [128](data/measured/a100-80g_llama3-8b.jsonl#L29 "config_b1_p7681_o128") | [625 ms](data/measured/a100-80g_llama3-8b.jsonl#L29 "ttft_median_b1_p7681_o128") | [11.2 ms](data/measured/a100-80g_llama3-8b.jsonl#L29 "tpot_median_b1_p7681_o128") |
| [1](data/measured/a100-80g_llama3-8b.jsonl#L24 "config_b1_p7681_o256") | [7681](data/measured/a100-80g_llama3-8b.jsonl#L24 "config_b1_p7681_o256") | [256](data/measured/a100-80g_llama3-8b.jsonl#L24 "config_b1_p7681_o256") | [640 ms](data/measured/a100-80g_llama3-8b.jsonl#L24 "ttft_median_b1_p7681_o256") | [11.3 ms](data/measured/a100-80g_llama3-8b.jsonl#L24 "tpot_median_b1_p7681_o256") |
| [4](data/measured/a100-80g_llama3-8b.jsonl#L33 "config_b4_p513_o128") | [513](data/measured/a100-80g_llama3-8b.jsonl#L33 "config_b4_p513_o128") | [128](data/measured/a100-80g_llama3-8b.jsonl#L33 "config_b4_p513_o128") | [194 ms](data/measured/a100-80g_llama3-8b.jsonl#L33 "ttft_median_b4_p513_o128") | [10.6 ms](data/measured/a100-80g_llama3-8b.jsonl#L33 "tpot_median_b4_p513_o128") |
| [4](data/measured/a100-80g_llama3-8b.jsonl#L5 "config_b4_p513_o256") | [513](data/measured/a100-80g_llama3-8b.jsonl#L5 "config_b4_p513_o256") | [256](data/measured/a100-80g_llama3-8b.jsonl#L5 "config_b4_p513_o256") | [194 ms](data/measured/a100-80g_llama3-8b.jsonl#L5 "ttft_median_b4_p513_o256") | [10.8 ms](data/measured/a100-80g_llama3-8b.jsonl#L5 "tpot_median_b4_p513_o256") |
| [4](data/measured/a100-80g_llama3-8b.jsonl#L6 "config_b4_p2049_o128") | [2049](data/measured/a100-80g_llama3-8b.jsonl#L6 "config_b4_p2049_o128") | [128](data/measured/a100-80g_llama3-8b.jsonl#L6 "config_b4_p2049_o128") | [581 ms](data/measured/a100-80g_llama3-8b.jsonl#L6 "ttft_median_b4_p2049_o128") | [11.1 ms](data/measured/a100-80g_llama3-8b.jsonl#L6 "tpot_median_b4_p2049_o128") |
| [4](data/measured/a100-80g_llama3-8b.jsonl#L26 "config_b4_p2049_o256") | [2049](data/measured/a100-80g_llama3-8b.jsonl#L26 "config_b4_p2049_o256") | [256](data/measured/a100-80g_llama3-8b.jsonl#L26 "config_b4_p2049_o256") | [579 ms](data/measured/a100-80g_llama3-8b.jsonl#L26 "ttft_median_b4_p2049_o256") | [11.3 ms](data/measured/a100-80g_llama3-8b.jsonl#L26 "tpot_median_b4_p2049_o256") |
| [4](data/measured/a100-80g_llama3-8b.jsonl#L27 "config_b4_p7681_o128") | [7681](data/measured/a100-80g_llama3-8b.jsonl#L27 "config_b4_p7681_o128") | [128](data/measured/a100-80g_llama3-8b.jsonl#L27 "config_b4_p7681_o128") | [2.02 s](data/measured/a100-80g_llama3-8b.jsonl#L27 "ttft_median_b4_p7681_o128") | [15.3 ms](data/measured/a100-80g_llama3-8b.jsonl#L27 "tpot_median_b4_p7681_o128") |
| [4](data/measured/a100-80g_llama3-8b.jsonl#L28 "config_b4_p7681_o256") | [7681](data/measured/a100-80g_llama3-8b.jsonl#L28 "config_b4_p7681_o256") | [256](data/measured/a100-80g_llama3-8b.jsonl#L28 "config_b4_p7681_o256") | [2.02 s](data/measured/a100-80g_llama3-8b.jsonl#L28 "ttft_median_b4_p7681_o256") | [14.3 ms](data/measured/a100-80g_llama3-8b.jsonl#L28 "tpot_median_b4_p7681_o256") |
| [8](data/measured/a100-80g_llama3-8b.jsonl#L46 "config_b8_p513_o128") | [513](data/measured/a100-80g_llama3-8b.jsonl#L46 "config_b8_p513_o128") | [128](data/measured/a100-80g_llama3-8b.jsonl#L46 "config_b8_p513_o128") | [324 ms](data/measured/a100-80g_llama3-8b.jsonl#L46 "ttft_median_b8_p513_o128") | [10.9 ms](data/measured/a100-80g_llama3-8b.jsonl#L46 "tpot_median_b8_p513_o128") |
| [8](data/measured/a100-80g_llama3-8b.jsonl#L31 "config_b8_p513_o256") | [513](data/measured/a100-80g_llama3-8b.jsonl#L31 "config_b8_p513_o256") | [256](data/measured/a100-80g_llama3-8b.jsonl#L31 "config_b8_p513_o256") | [320 ms](data/measured/a100-80g_llama3-8b.jsonl#L31 "ttft_median_b8_p513_o256") | [11.1 ms](data/measured/a100-80g_llama3-8b.jsonl#L31 "tpot_median_b8_p513_o256") |
| [8](data/measured/a100-80g_llama3-8b.jsonl#L4 "config_b8_p2049_o128") | [2049](data/measured/a100-80g_llama3-8b.jsonl#L4 "config_b8_p2049_o128") | [128](data/measured/a100-80g_llama3-8b.jsonl#L4 "config_b8_p2049_o128") | [1.10 s](data/measured/a100-80g_llama3-8b.jsonl#L4 "ttft_median_b8_p2049_o128") | [11.9 ms](data/measured/a100-80g_llama3-8b.jsonl#L4 "tpot_median_b8_p2049_o128") |
| [8](data/measured/a100-80g_llama3-8b.jsonl#L19 "config_b8_p2049_o256") | [2049](data/measured/a100-80g_llama3-8b.jsonl#L19 "config_b8_p2049_o256") | [256](data/measured/a100-80g_llama3-8b.jsonl#L19 "config_b8_p2049_o256") | [1.11 s](data/measured/a100-80g_llama3-8b.jsonl#L19 "ttft_median_b8_p2049_o256") | [12.0 ms](data/measured/a100-80g_llama3-8b.jsonl#L19 "tpot_median_b8_p2049_o256") |
| [8](data/measured/a100-80g_llama3-8b.jsonl#L2 "config_b8_p7681_o128") | [7681](data/measured/a100-80g_llama3-8b.jsonl#L2 "config_b8_p7681_o128") | [128](data/measured/a100-80g_llama3-8b.jsonl#L2 "config_b8_p7681_o128") | [3.20 s](data/measured/a100-80g_llama3-8b.jsonl#L2 "ttft_median_b8_p7681_o128") | [26.5 ms](data/measured/a100-80g_llama3-8b.jsonl#L2 "tpot_median_b8_p7681_o128") |
| [8](data/measured/a100-80g_llama3-8b.jsonl#L54 "config_b8_p7681_o256") | [7681](data/measured/a100-80g_llama3-8b.jsonl#L54 "config_b8_p7681_o256") | [256](data/measured/a100-80g_llama3-8b.jsonl#L54 "config_b8_p7681_o256") | [3.22 s](data/measured/a100-80g_llama3-8b.jsonl#L54 "ttft_median_b8_p7681_o256") | [21.2 ms](data/measured/a100-80g_llama3-8b.jsonl#L54 "tpot_median_b8_p7681_o256") |
| [16](data/measured/a100-80g_llama3-8b.jsonl#L9 "config_b16_p513_o128") | [513](data/measured/a100-80g_llama3-8b.jsonl#L9 "config_b16_p513_o128") | [128](data/measured/a100-80g_llama3-8b.jsonl#L9 "config_b16_p513_o128") | [568 ms](data/measured/a100-80g_llama3-8b.jsonl#L9 "ttft_median_b16_p513_o128") | [11.5 ms](data/measured/a100-80g_llama3-8b.jsonl#L9 "tpot_median_b16_p513_o128") |
| [16](data/measured/a100-80g_llama3-8b.jsonl#L16 "config_b16_p513_o256") | [513](data/measured/a100-80g_llama3-8b.jsonl#L16 "config_b16_p513_o256") | [256](data/measured/a100-80g_llama3-8b.jsonl#L16 "config_b16_p513_o256") | [570 ms](data/measured/a100-80g_llama3-8b.jsonl#L16 "ttft_median_b16_p513_o256") | [11.7 ms](data/measured/a100-80g_llama3-8b.jsonl#L16 "tpot_median_b16_p513_o256") |
| [16](data/measured/a100-80g_llama3-8b.jsonl#L52 "config_b16_p2049_o128") | [2049](data/measured/a100-80g_llama3-8b.jsonl#L52 "config_b16_p2049_o128") | [128](data/measured/a100-80g_llama3-8b.jsonl#L52 "config_b16_p2049_o128") | [1.72 s](data/measured/a100-80g_llama3-8b.jsonl#L52 "ttft_median_b16_p2049_o128") | [17.0 ms](data/measured/a100-80g_llama3-8b.jsonl#L52 "tpot_median_b16_p2049_o128") |
| [16](data/measured/a100-80g_llama3-8b.jsonl#L48 "config_b16_p2049_o256") | [2049](data/measured/a100-80g_llama3-8b.jsonl#L48 "config_b16_p2049_o256") | [256](data/measured/a100-80g_llama3-8b.jsonl#L48 "config_b16_p2049_o256") | [1.72 s](data/measured/a100-80g_llama3-8b.jsonl#L48 "ttft_median_b16_p2049_o256") | [15.5 ms](data/measured/a100-80g_llama3-8b.jsonl#L48 "tpot_median_b16_p2049_o256") |
| [16](data/measured/a100-80g_llama3-8b.jsonl#L17 "config_b16_p7681_o128") | [7681](data/measured/a100-80g_llama3-8b.jsonl#L17 "config_b16_p7681_o128") | [128](data/measured/a100-80g_llama3-8b.jsonl#L17 "config_b16_p7681_o128") | [5.68 s](data/measured/a100-80g_llama3-8b.jsonl#L17 "ttft_median_b16_p7681_o128") | [49.9 ms](data/measured/a100-80g_llama3-8b.jsonl#L17 "tpot_median_b16_p7681_o128") |
| [16](data/measured/a100-80g_llama3-8b.jsonl#L32 "config_b16_p7681_o256") | [7681](data/measured/a100-80g_llama3-8b.jsonl#L32 "config_b16_p7681_o256") | [256](data/measured/a100-80g_llama3-8b.jsonl#L32 "config_b16_p7681_o256") | [5.68 s](data/measured/a100-80g_llama3-8b.jsonl#L32 "ttft_median_b16_p7681_o256") | [35.5 ms](data/measured/a100-80g_llama3-8b.jsonl#L32 "tpot_median_b16_p7681_o256") |
| [32](data/measured/a100-80g_llama3-8b.jsonl#L39 "config_b32_p513_o128") | [513](data/measured/a100-80g_llama3-8b.jsonl#L39 "config_b32_p513_o128") | [128](data/measured/a100-80g_llama3-8b.jsonl#L39 "config_b32_p513_o128") | [1.05 s](data/measured/a100-80g_llama3-8b.jsonl#L39 "ttft_median_b32_p513_o128") | [14.0 ms](data/measured/a100-80g_llama3-8b.jsonl#L39 "tpot_median_b32_p513_o128") |
| [32](data/measured/a100-80g_llama3-8b.jsonl#L11 "config_b32_p513_o256") | [513](data/measured/a100-80g_llama3-8b.jsonl#L11 "config_b32_p513_o256") | [256](data/measured/a100-80g_llama3-8b.jsonl#L11 "config_b32_p513_o256") | [1.04 s](data/measured/a100-80g_llama3-8b.jsonl#L11 "ttft_median_b32_p513_o256") | [14.2 ms](data/measured/a100-80g_llama3-8b.jsonl#L11 "tpot_median_b32_p513_o256") |
| [32](data/measured/a100-80g_llama3-8b.jsonl#L34 "config_b32_p2049_o128") | [2049](data/measured/a100-80g_llama3-8b.jsonl#L34 "config_b32_p2049_o128") | [128](data/measured/a100-80g_llama3-8b.jsonl#L34 "config_b32_p2049_o128") | [2.85 s](data/measured/a100-80g_llama3-8b.jsonl#L34 "ttft_median_b32_p2049_o128") | [30.2 ms](data/measured/a100-80g_llama3-8b.jsonl#L34 "tpot_median_b32_p2049_o128") |
| [32](data/measured/a100-80g_llama3-8b.jsonl#L10 "config_b32_p2049_o256") | [2049](data/measured/a100-80g_llama3-8b.jsonl#L10 "config_b32_p2049_o256") | [256](data/measured/a100-80g_llama3-8b.jsonl#L10 "config_b32_p2049_o256") | [2.83 s](data/measured/a100-80g_llama3-8b.jsonl#L10 "ttft_median_b32_p2049_o256") | [24.7 ms](data/measured/a100-80g_llama3-8b.jsonl#L10 "tpot_median_b32_p2049_o256") |
| [32](data/measured/a100-80g_llama3-8b.jsonl#L14 "config_b32_p7681_o128") | [7681](data/measured/a100-80g_llama3-8b.jsonl#L14 "config_b32_p7681_o128") | [128](data/measured/a100-80g_llama3-8b.jsonl#L14 "config_b32_p7681_o128") | [11.0 s](data/measured/a100-80g_llama3-8b.jsonl#L14 "ttft_median_b32_p7681_o128") | [101 ms](data/measured/a100-80g_llama3-8b.jsonl#L14 "tpot_median_b32_p7681_o128") |
| [32](data/measured/a100-80g_llama3-8b.jsonl#L15 "config_b32_p7681_o256") | [7681](data/measured/a100-80g_llama3-8b.jsonl#L15 "config_b32_p7681_o256") | [256](data/measured/a100-80g_llama3-8b.jsonl#L15 "config_b32_p7681_o256") | [11.0 s](data/measured/a100-80g_llama3-8b.jsonl#L15 "ttft_median_b32_p7681_o256") | [69.5 ms](data/measured/a100-80g_llama3-8b.jsonl#L15 "tpot_median_b32_p7681_o256") |
<!-- /berth-audit:appendix -->
