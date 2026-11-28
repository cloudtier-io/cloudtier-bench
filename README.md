# CloudTier Benchmarks

Open-source benchmarking suite for cloud infrastructure providers.

This repository contains benchmark scripts, test configurations, and tooling used to measure the performance of cloud infrastructure products and providers.

The collected results are used by [CloudTier](<https://cloudtier.io>) to provide transparent, consistent, and comparable performance benchmarks across cloud infrastructure providers.

## Purpose

CloudTier aims to make cloud infrastructure easier to compare through real-world performance data.

This repository provides the benchmarking tools used to evaluate infrastructure products across different providers, helping users make informed decisions based on measurable performance.

## What We Benchmark

Depending on the infrastructure product, benchmarks may cover:

- CPU — processing performance and computational workloads.
- Memory — memory bandwidth, latency, and throughput.
- Storage — sequential and random read/write performance, IOPS, and latency.
- Network — bandwidth, throughput, latency, and packet performance.
- Database — query performance and transaction throughput.
- Other workloads — specialized tests relevant to particular infrastructure products.

## Repository Structure

text

```text
.
├── benchmarks/
│   ├── cpu/
│   ├── memory/
│   ├── storage/
│   └── network/
├── scripts/
├── configs/
├── results/
├── docs/
└── README.md
```

The structure may evolve as new benchmark types and providers are added.

## How It Works

1. Select an infrastructure product and provider.
2. Provision the required environment.
3. Execute the corresponding benchmark scripts.
4. Collect and validate benchmark results.
5. Submit the results to the CloudTier platform.
6. Make benchmark data available for comparison.

## Benchmarking Principles

To ensure meaningful and comparable results, benchmarks should follow these principles:

- Reproducibility — tests should be repeatable using documented configurations.
- Consistency — equivalent workloads and parameters should be used when comparing products.
- Transparency — benchmark methodology and relevant configurations should be documented.
- Accuracy — results should reflect actual measured performance, without artificial optimization.
- Traceability — each result should include relevant hardware, software, and test environment information.

## Contributing

Contributions are welcome\!

If you want to add a benchmark, improve an existing test, or support a new infrastructure provider, feel free to open a pull request.

Please ensure that new benchmarks include:

- A description of the workload.
- Required dependencies and setup instructions.
- Execution instructions.
- Benchmark parameters and configuration.
- Expected output format.
- Relevant environment metadata.

## About CloudTier

[CloudTier](<https://cloudtier.io>) helps users discover, evaluate, and compare cloud infrastructure products using performance benchmarks and infrastructure data.

This repository is part of the CloudTier benchmarking ecosystem.

Website: [https://cloudtier.io](<https://cloudtier.io>)
