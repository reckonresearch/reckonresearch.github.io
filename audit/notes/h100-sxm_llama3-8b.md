<!-- berth-audit:header written by berth, not by the model -->
# Audit note: h100-sxm_llama3-8b

| | |
| --- | --- |
| cell | `h100-sxm_llama3-8b` |
| file | `data/measured/h100-sxm_llama3-8b.jsonl` |
| raw_md5 | `b13a63efb064d5084105b90438393bab` |
| model | `claude-opus-5-5` |
| generated | 2026-11-28 |
| link base | repository root |
| schema | [schema 5](data/measured/h100-sxm_llama3-8b.jsonl#L1 "schema") |
| source | [measured](data/measured/h100-sxm_llama3-8b.jsonl#L1 "label_source") |
| precision | [bf16](data/measured/manifest.json#L52 "label_precision") |
| batch sizes | [1, 4, 8, 16, 32](data/measured/h100-sxm_llama3-8b.jsonl#L1 "batch_sizes") |
| prompt tokens | [513, 2049, 7681 tokens](data/measured/h100-sxm_llama3-8b.jsonl#L1 "prompt_tokens") |
| output tokens | [128, 256 tokens](data/measured/h100-sxm_llama3-8b.jsonl#L1 "output_tokens") |

Every figure in the body is a cited row of the facts table, written exactly as the table writes it. Each link opens the first source line. Links are relative to the repository root. Reproduce the table with `berth audit h100-sxm_llama3-8b --facts-only`.
<!-- /berth-audit:header -->

## What the run shows

The cell holds 60 records [record_count](data/measured/h100-sxm_llama3-8b.jsonl#L1) (measured) of llama3-8b [label_model](data/measured/h100-sxm_llama3-8b.jsonl#L1) (measured) on h100-sxm [label_silicon](data/measured/h100-sxm_llama3-8b.jsonl#L1) (captured). The silicon identity is marked captured [label_silicon_provenance](data/measured/h100-sxm_llama3-8b.jsonl#L1) (captured) on every record.

Each median below is taken over the records of a single configuration, and each configuration holds 2 records [records_per_config_min](data/measured/h100-sxm_llama3-8b.jsonl#L8) (measured). Median time to first token ranges from 60.2 ms [summary_ttft_median_low](data/measured/h100-sxm_llama3-8b.jsonl#L23) (measured) at batch 1, 513 prompt tokens, 256 output tokens [config_b1_p513_o256](data/measured/h100-sxm_llama3-8b.jsonl#L23) (measured) to 7.84 s [summary_ttft_median_high](data/measured/h100-sxm_llama3-8b.jsonl#L14) (measured) at batch 32, 7681 prompt tokens, 128 output tokens [config_b32_p7681_o128](data/measured/h100-sxm_llama3-8b.jsonl#L14) (measured). Median time per output token ranges from 9.06 ms [summary_tpot_median_low](data/measured/h100-sxm_llama3-8b.jsonl#L1) (measured) at batch 1, 2049 prompt tokens, 128 output tokens [config_b1_p2049_o128](data/measured/h100-sxm_llama3-8b.jsonl#L1) (measured) to 37.3 ms [summary_tpot_median_high](data/measured/h100-sxm_llama3-8b.jsonl#L15) (measured) at batch 32, 7681 prompt tokens, 256 output tokens [config_b32_p7681_o256](data/measured/h100-sxm_llama3-8b.jsonl#L15) (measured).

Repeated records do not agree tightly everywhere. The widest spread in time to first token between repeats is 19.3% [spread_ttft_widest](data/measured/h100-sxm_llama3-8b.jsonl#L33) (measured), at batch 4, 513 prompt tokens, 128 output tokens [config_b4_p513_o128](data/measured/h100-sxm_llama3-8b.jsonl#L33) (measured). The widest spread in time per output token is 8.70% [spread_tpot_widest](data/measured/h100-sxm_llama3-8b.jsonl#L27) (measured), at batch 4, 7681 prompt tokens, 128 output tokens [config_b4_p7681_o128](data/measured/h100-sxm_llama3-8b.jsonl#L27) (measured).

## What the run does not show

The records do not show the following.

- On energy, power draw was not recorded [absent_power](data/measured/h100-sxm_llama3-8b.jsonl#L1).
- On correctness, output quality was not recorded [absent_quality](data/measured/h100-sxm_llama3-8b.jsonl#L1).
- On latency distribution, per-request timing was not recorded [absent_per_request](data/measured/h100-sxm_llama3-8b.jsonl#L1). Tail latency therefore cannot be read from this cell.

With 2 records [records_per_config_min](data/measured/h100-sxm_llama3-8b.jsonl#L8) (measured) per configuration, a median here is a thin basis for judging run-to-run variation.

## Where this stops

This note covers only the cell file migrated from the source identified by hash b13a63efb064d5084105b90438393bab [label_raw_md5](data/measured/manifest.json#L56) (manifest). It says nothing about other silicon, other models, other software stacks or other runs.

## Unverified

The wider spreads at small batch sizes may reflect warm-up or scheduling effects rather than steady-state behaviour, but the records do not establish this.

<!-- berth-audit:appendix written by berth, not by the model -->
## Every configuration

One row per configuration, from the facts table. Each figure links to the first source line of its configuration; hover a link for its fact id. Provenance of every figure in this table: measured.

| batch | prompt tokens | output tokens | median TTFT | median TPOT |
| ---: | ---: | ---: | ---: | ---: |
| [1](data/measured/h100-sxm_llama3-8b.jsonl#L8 "config_b1_p513_o128") | [513](data/measured/h100-sxm_llama3-8b.jsonl#L8 "config_b1_p513_o128") | [128](data/measured/h100-sxm_llama3-8b.jsonl#L8 "config_b1_p513_o128") | [62.9 ms](data/measured/h100-sxm_llama3-8b.jsonl#L8 "ttft_median_b1_p513_o128") | [9.16 ms](data/measured/h100-sxm_llama3-8b.jsonl#L8 "tpot_median_b1_p513_o128") |
| [1](data/measured/h100-sxm_llama3-8b.jsonl#L23 "config_b1_p513_o256") | [513](data/measured/h100-sxm_llama3-8b.jsonl#L23 "config_b1_p513_o256") | [256](data/measured/h100-sxm_llama3-8b.jsonl#L23 "config_b1_p513_o256") | [60.2 ms](data/measured/h100-sxm_llama3-8b.jsonl#L23 "ttft_median_b1_p513_o256") | [9.16 ms](data/measured/h100-sxm_llama3-8b.jsonl#L23 "tpot_median_b1_p513_o256") |
| [1](data/measured/h100-sxm_llama3-8b.jsonl#L1 "config_b1_p2049_o128") | [2049](data/measured/h100-sxm_llama3-8b.jsonl#L1 "config_b1_p2049_o128") | [128](data/measured/h100-sxm_llama3-8b.jsonl#L1 "config_b1_p2049_o128") | [110 ms](data/measured/h100-sxm_llama3-8b.jsonl#L1 "ttft_median_b1_p2049_o128") | [9.06 ms](data/measured/h100-sxm_llama3-8b.jsonl#L1 "tpot_median_b1_p2049_o128") |
| [1](data/measured/h100-sxm_llama3-8b.jsonl#L7 "config_b1_p2049_o256") | [2049](data/measured/h100-sxm_llama3-8b.jsonl#L7 "config_b1_p2049_o256") | [256](data/measured/h100-sxm_llama3-8b.jsonl#L7 "config_b1_p2049_o256") | [107 ms](data/measured/h100-sxm_llama3-8b.jsonl#L7 "ttft_median_b1_p2049_o256") | [9.21 ms](data/measured/h100-sxm_llama3-8b.jsonl#L7 "tpot_median_b1_p2049_o256") |
| [1](data/measured/h100-sxm_llama3-8b.jsonl#L29 "config_b1_p7681_o128") | [7681](data/measured/h100-sxm_llama3-8b.jsonl#L29 "config_b1_p7681_o128") | [128](data/measured/h100-sxm_llama3-8b.jsonl#L29 "config_b1_p7681_o128") | [309 ms](data/measured/h100-sxm_llama3-8b.jsonl#L29 "ttft_median_b1_p7681_o128") | [9.59 ms](data/measured/h100-sxm_llama3-8b.jsonl#L29 "tpot_median_b1_p7681_o128") |
| [1](data/measured/h100-sxm_llama3-8b.jsonl#L24 "config_b1_p7681_o256") | [7681](data/measured/h100-sxm_llama3-8b.jsonl#L24 "config_b1_p7681_o256") | [256](data/measured/h100-sxm_llama3-8b.jsonl#L24 "config_b1_p7681_o256") | [307 ms](data/measured/h100-sxm_llama3-8b.jsonl#L24 "ttft_median_b1_p7681_o256") | [9.68 ms](data/measured/h100-sxm_llama3-8b.jsonl#L24 "tpot_median_b1_p7681_o256") |
| [4](data/measured/h100-sxm_llama3-8b.jsonl#L33 "config_b4_p513_o128") | [513](data/measured/h100-sxm_llama3-8b.jsonl#L33 "config_b4_p513_o128") | [128](data/measured/h100-sxm_llama3-8b.jsonl#L33 "config_b4_p513_o128") | [121 ms](data/measured/h100-sxm_llama3-8b.jsonl#L33 "ttft_median_b4_p513_o128") | [10.4 ms](data/measured/h100-sxm_llama3-8b.jsonl#L33 "tpot_median_b4_p513_o128") |
| [4](data/measured/h100-sxm_llama3-8b.jsonl#L5 "config_b4_p513_o256") | [513](data/measured/h100-sxm_llama3-8b.jsonl#L5 "config_b4_p513_o256") | [256](data/measured/h100-sxm_llama3-8b.jsonl#L5 "config_b4_p513_o256") | [116 ms](data/measured/h100-sxm_llama3-8b.jsonl#L5 "ttft_median_b4_p513_o256") | [10.5 ms](data/measured/h100-sxm_llama3-8b.jsonl#L5 "tpot_median_b4_p513_o256") |
| [4](data/measured/h100-sxm_llama3-8b.jsonl#L6 "config_b4_p2049_o128") | [2049](data/measured/h100-sxm_llama3-8b.jsonl#L6 "config_b4_p2049_o128") | [128](data/measured/h100-sxm_llama3-8b.jsonl#L6 "config_b4_p2049_o128") | [284 ms](data/measured/h100-sxm_llama3-8b.jsonl#L6 "ttft_median_b4_p2049_o128") | [11.2 ms](data/measured/h100-sxm_llama3-8b.jsonl#L6 "tpot_median_b4_p2049_o128") |
| [4](data/measured/h100-sxm_llama3-8b.jsonl#L26 "config_b4_p2049_o256") | [2049](data/measured/h100-sxm_llama3-8b.jsonl#L26 "config_b4_p2049_o256") | [256](data/measured/h100-sxm_llama3-8b.jsonl#L26 "config_b4_p2049_o256") | [282 ms](data/measured/h100-sxm_llama3-8b.jsonl#L26 "ttft_median_b4_p2049_o256") | [11.2 ms](data/measured/h100-sxm_llama3-8b.jsonl#L26 "tpot_median_b4_p2049_o256") |
| [4](data/measured/h100-sxm_llama3-8b.jsonl#L27 "config_b4_p7681_o128") | [7681](data/measured/h100-sxm_llama3-8b.jsonl#L27 "config_b4_p7681_o128") | [128](data/measured/h100-sxm_llama3-8b.jsonl#L27 "config_b4_p7681_o128") | [1.04 s](data/measured/h100-sxm_llama3-8b.jsonl#L27 "ttft_median_b4_p7681_o128") | [13.0 ms](data/measured/h100-sxm_llama3-8b.jsonl#L27 "tpot_median_b4_p7681_o128") |
| [4](data/measured/h100-sxm_llama3-8b.jsonl#L28 "config_b4_p7681_o256") | [7681](data/measured/h100-sxm_llama3-8b.jsonl#L28 "config_b4_p7681_o256") | [256](data/measured/h100-sxm_llama3-8b.jsonl#L28 "config_b4_p7681_o256") | [1.02 s](data/measured/h100-sxm_llama3-8b.jsonl#L28 "ttft_median_b4_p7681_o256") | [12.5 ms](data/measured/h100-sxm_llama3-8b.jsonl#L28 "tpot_median_b4_p7681_o256") |
| [8](data/measured/h100-sxm_llama3-8b.jsonl#L46 "config_b8_p513_o128") | [513](data/measured/h100-sxm_llama3-8b.jsonl#L46 "config_b8_p513_o128") | [128](data/measured/h100-sxm_llama3-8b.jsonl#L46 "config_b8_p513_o128") | [175 ms](data/measured/h100-sxm_llama3-8b.jsonl#L46 "ttft_median_b8_p513_o128") | [11.4 ms](data/measured/h100-sxm_llama3-8b.jsonl#L46 "tpot_median_b8_p513_o128") |
| [8](data/measured/h100-sxm_llama3-8b.jsonl#L31 "config_b8_p513_o256") | [513](data/measured/h100-sxm_llama3-8b.jsonl#L31 "config_b8_p513_o256") | [256](data/measured/h100-sxm_llama3-8b.jsonl#L31 "config_b8_p513_o256") | [173 ms](data/measured/h100-sxm_llama3-8b.jsonl#L31 "ttft_median_b8_p513_o256") | [11.7 ms](data/measured/h100-sxm_llama3-8b.jsonl#L31 "tpot_median_b8_p513_o256") |
| [8](data/measured/h100-sxm_llama3-8b.jsonl#L4 "config_b8_p2049_o128") | [2049](data/measured/h100-sxm_llama3-8b.jsonl#L4 "config_b8_p2049_o128") | [128](data/measured/h100-sxm_llama3-8b.jsonl#L4 "config_b8_p2049_o128") | [511 ms](data/measured/h100-sxm_llama3-8b.jsonl#L4 "ttft_median_b8_p2049_o128") | [13.3 ms](data/measured/h100-sxm_llama3-8b.jsonl#L4 "tpot_median_b8_p2049_o128") |
| [8](data/measured/h100-sxm_llama3-8b.jsonl#L19 "config_b8_p2049_o256") | [2049](data/measured/h100-sxm_llama3-8b.jsonl#L19 "config_b8_p2049_o256") | [256](data/measured/h100-sxm_llama3-8b.jsonl#L19 "config_b8_p2049_o256") | [518 ms](data/measured/h100-sxm_llama3-8b.jsonl#L19 "ttft_median_b8_p2049_o256") | [13.2 ms](data/measured/h100-sxm_llama3-8b.jsonl#L19 "tpot_median_b8_p2049_o256") |
| [8](data/measured/h100-sxm_llama3-8b.jsonl#L2 "config_b8_p7681_o128") | [7681](data/measured/h100-sxm_llama3-8b.jsonl#L2 "config_b8_p7681_o128") | [128](data/measured/h100-sxm_llama3-8b.jsonl#L2 "config_b8_p7681_o128") | [2.01 s](data/measured/h100-sxm_llama3-8b.jsonl#L2 "ttft_median_b8_p7681_o128") | [16.3 ms](data/measured/h100-sxm_llama3-8b.jsonl#L2 "tpot_median_b8_p7681_o128") |
| [8](data/measured/h100-sxm_llama3-8b.jsonl#L54 "config_b8_p7681_o256") | [7681](data/measured/h100-sxm_llama3-8b.jsonl#L54 "config_b8_p7681_o256") | [256](data/measured/h100-sxm_llama3-8b.jsonl#L54 "config_b8_p7681_o256") | [2.00 s](data/measured/h100-sxm_llama3-8b.jsonl#L54 "ttft_median_b8_p7681_o256") | [16.5 ms](data/measured/h100-sxm_llama3-8b.jsonl#L54 "tpot_median_b8_p7681_o256") |
| [16](data/measured/h100-sxm_llama3-8b.jsonl#L9 "config_b16_p513_o128") | [513](data/measured/h100-sxm_llama3-8b.jsonl#L9 "config_b16_p513_o128") | [128](data/measured/h100-sxm_llama3-8b.jsonl#L9 "config_b16_p513_o128") | [307 ms](data/measured/h100-sxm_llama3-8b.jsonl#L9 "ttft_median_b16_p513_o128") | [14.0 ms](data/measured/h100-sxm_llama3-8b.jsonl#L9 "tpot_median_b16_p513_o128") |
| [16](data/measured/h100-sxm_llama3-8b.jsonl#L16 "config_b16_p513_o256") | [513](data/measured/h100-sxm_llama3-8b.jsonl#L16 "config_b16_p513_o256") | [256](data/measured/h100-sxm_llama3-8b.jsonl#L16 "config_b16_p513_o256") | [299 ms](data/measured/h100-sxm_llama3-8b.jsonl#L16 "ttft_median_b16_p513_o256") | [14.2 ms](data/measured/h100-sxm_llama3-8b.jsonl#L16 "tpot_median_b16_p513_o256") |
| [16](data/measured/h100-sxm_llama3-8b.jsonl#L52 "config_b16_p2049_o128") | [2049](data/measured/h100-sxm_llama3-8b.jsonl#L52 "config_b16_p2049_o128") | [128](data/measured/h100-sxm_llama3-8b.jsonl#L52 "config_b16_p2049_o128") | [976 ms](data/measured/h100-sxm_llama3-8b.jsonl#L52 "ttft_median_b16_p2049_o128") | [16.5 ms](data/measured/h100-sxm_llama3-8b.jsonl#L52 "tpot_median_b16_p2049_o128") |
| [16](data/measured/h100-sxm_llama3-8b.jsonl#L48 "config_b16_p2049_o256") | [2049](data/measured/h100-sxm_llama3-8b.jsonl#L48 "config_b16_p2049_o256") | [256](data/measured/h100-sxm_llama3-8b.jsonl#L48 "config_b16_p2049_o256") | [981 ms](data/measured/h100-sxm_llama3-8b.jsonl#L48 "ttft_median_b16_p2049_o256") | [16.7 ms](data/measured/h100-sxm_llama3-8b.jsonl#L48 "tpot_median_b16_p2049_o256") |
| [16](data/measured/h100-sxm_llama3-8b.jsonl#L17 "config_b16_p7681_o128") | [7681](data/measured/h100-sxm_llama3-8b.jsonl#L17 "config_b16_p7681_o128") | [128](data/measured/h100-sxm_llama3-8b.jsonl#L17 "config_b16_p7681_o128") | [3.98 s](data/measured/h100-sxm_llama3-8b.jsonl#L17 "ttft_median_b16_p7681_o128") | [24.3 ms](data/measured/h100-sxm_llama3-8b.jsonl#L17 "tpot_median_b16_p7681_o128") |
| [16](data/measured/h100-sxm_llama3-8b.jsonl#L32 "config_b16_p7681_o256") | [7681](data/measured/h100-sxm_llama3-8b.jsonl#L32 "config_b16_p7681_o256") | [256](data/measured/h100-sxm_llama3-8b.jsonl#L32 "config_b16_p7681_o256") | [4.02 s](data/measured/h100-sxm_llama3-8b.jsonl#L32 "ttft_median_b16_p7681_o256") | [25.0 ms](data/measured/h100-sxm_llama3-8b.jsonl#L32 "tpot_median_b16_p7681_o256") |
| [32](data/measured/h100-sxm_llama3-8b.jsonl#L39 "config_b32_p513_o128") | [513](data/measured/h100-sxm_llama3-8b.jsonl#L39 "config_b32_p513_o128") | [128](data/measured/h100-sxm_llama3-8b.jsonl#L39 "config_b32_p513_o128") | [556 ms](data/measured/h100-sxm_llama3-8b.jsonl#L39 "ttft_median_b32_p513_o128") | [19.4 ms](data/measured/h100-sxm_llama3-8b.jsonl#L39 "tpot_median_b32_p513_o128") |
| [32](data/measured/h100-sxm_llama3-8b.jsonl#L11 "config_b32_p513_o256") | [513](data/measured/h100-sxm_llama3-8b.jsonl#L11 "config_b32_p513_o256") | [256](data/measured/h100-sxm_llama3-8b.jsonl#L11 "config_b32_p513_o256") | [562 ms](data/measured/h100-sxm_llama3-8b.jsonl#L11 "ttft_median_b32_p513_o256") | [20.0 ms](data/measured/h100-sxm_llama3-8b.jsonl#L11 "tpot_median_b32_p513_o256") |
| [32](data/measured/h100-sxm_llama3-8b.jsonl#L34 "config_b32_p2049_o128") | [2049](data/measured/h100-sxm_llama3-8b.jsonl#L34 "config_b32_p2049_o128") | [128](data/measured/h100-sxm_llama3-8b.jsonl#L34 "config_b32_p2049_o128") | [1.90 s](data/measured/h100-sxm_llama3-8b.jsonl#L34 "ttft_median_b32_p2049_o128") | [24.5 ms](data/measured/h100-sxm_llama3-8b.jsonl#L34 "tpot_median_b32_p2049_o128") |
| [32](data/measured/h100-sxm_llama3-8b.jsonl#L10 "config_b32_p2049_o256") | [2049](data/measured/h100-sxm_llama3-8b.jsonl#L10 "config_b32_p2049_o256") | [256](data/measured/h100-sxm_llama3-8b.jsonl#L10 "config_b32_p2049_o256") | [1.92 s](data/measured/h100-sxm_llama3-8b.jsonl#L10 "ttft_median_b32_p2049_o256") | [24.4 ms](data/measured/h100-sxm_llama3-8b.jsonl#L10 "tpot_median_b32_p2049_o256") |
| [32](data/measured/h100-sxm_llama3-8b.jsonl#L14 "config_b32_p7681_o128") | [7681](data/measured/h100-sxm_llama3-8b.jsonl#L14 "config_b32_p7681_o128") | [128](data/measured/h100-sxm_llama3-8b.jsonl#L14 "config_b32_p7681_o128") | [7.84 s](data/measured/h100-sxm_llama3-8b.jsonl#L14 "ttft_median_b32_p7681_o128") | [36.7 ms](data/measured/h100-sxm_llama3-8b.jsonl#L14 "tpot_median_b32_p7681_o128") |
| [32](data/measured/h100-sxm_llama3-8b.jsonl#L15 "config_b32_p7681_o256") | [7681](data/measured/h100-sxm_llama3-8b.jsonl#L15 "config_b32_p7681_o256") | [256](data/measured/h100-sxm_llama3-8b.jsonl#L15 "config_b32_p7681_o256") | [7.77 s](data/measured/h100-sxm_llama3-8b.jsonl#L15 "ttft_median_b32_p7681_o256") | [37.3 ms](data/measured/h100-sxm_llama3-8b.jsonl#L15 "tpot_median_b32_p7681_o256") |
<!-- /berth-audit:appendix -->
