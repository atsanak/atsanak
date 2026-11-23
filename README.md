# Angelos Tsanaktsidis

Systems and security engineer working in low-level C/C++ on Linux, embedded/RTOS,
post-quantum cryptography, secure transport, and kernel-bypass networking.

## About these repositories

The repositories here are public, demo/review versions of larger projects. The full
production and research codebases are private due to NDA, EU-consortium, startup, and
publication constraints, so the public code is meant to show the implementation and the
methodology rather than the complete system.

For the same reason, the results published in each repo come from a smaller public
subset, so some numbers will differ from those measured in the full private work. Each
repo points to the one result file it treats as its source of truth.

## Repositories

### A quick review path

1. [Zephyr/TF-M PQC measurement showcase](https://github.com/atsanak/zephyr-tfm-pqc-measurement-showcase): a small runnable, **synthetic** example of hash-bound power gates, 100 kS/s current integration and measurement-boundary checks. It contains no private traces or unpublished hardware results.
2. [Zephyr/QEMU PQC benchmarking](https://github.com/atsanak/zephyr-pqc-benchmarking): cross-ISA framework and public, **modelled-energy** results, now with stricter data validation.
3. [Kernel-bypass PQC benchmarking](https://github.com/atsanak/kernel-bypass-pqc-benchmarking): transport comparison with raw-file provenance and stronger result classification.
4. [Hybrid PQC TLS for UAV telemetry](https://github.com/atsanak/hybrid-pqc-tls-uav): runnable public transfer demo with matched client/server report validation.
5. [PQC edge AI co-optimization](https://github.com/atsanak/pqc-edge-ai-co-optimization): released dataset with duplicate-key and finite-metric checks.

6. [PQCP Zephyr trust stack](https://github.com/atsanak/pqcp-zephyr-trust-stack): the Zephyr integration of mlkem-native / mldsa-native with emulated constant-time testing and a fixed-latency mitigation, written up with its non-claims.
7. [P2P protocol-security testbed](https://github.com/atsanak/pqc-p2p-protocol-testbed): the 13 HTTP and CoAP configurations, classical and post-quantum.

The [embedded PQC engineering portfolio](https://github.com/atsanak/zephyr-embedded-pqc-benchmarking) includes the separately maintained ACVP/KAT work.

### Project index

- **zephyr-pqc-benchmarking** — embedded PQC benchmarking in C on Zephyr/QEMU across several ISAs.
- **kernel-bypass-pqc-benchmarking** — PQC-authenticated handshake and AES-GCM data plane over Linux, eBPF/XDP, DPDK, and userspace TCP stacks.
- **hybrid-pqc-tls-uav** — hybrid post-quantum TLS 1.3 (ECDH+ML-KEM, ECDSA+ML-DSA) for UAV telemetry.
- **pqc-edge-ai-co-optimization** — PQC-secured edge-to-cloud split inference.
- **pqcp-zephyr-trust-stack** — Zephyr module around mlkem-native / mldsa-native: constant-time leakage testing in an emulated whole-system image (QEMU plugin, declassification-aware, Cortex-M3/M4 latency models), a verified fixed-latency mitigation, fault-injection campaigns and a ratcheted assurance ledger. MIT, host and QEMU only, no hardware evidence.
- **pqc-p2p-protocol-testbed** — 13 HTTP and CoAP security configurations (classical and ML-KEM-768 + ML-DSA-65 over TLS, QUIC and DTLS) with per-exchange timing metrics.
- **zephyr-embedded-pqc-benchmarking** — Zephyr module with ACVP/KAT validation and a cost-of-assurance benchmark.

## Contact

angelostsanak@gmail.com · [linkedin.com/in/a-tsanak](https://www.linkedin.com/in/a-tsanak)
