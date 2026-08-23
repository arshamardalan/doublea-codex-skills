# Database Selection Guide

Start from workload evidence.

Compare only credible options across:
- data model and relationship complexity;
- transactional guarantees;
- query/search requirements;
- consistency and concurrency;
- read/write throughput and latency;
- operational burden;
- backup/restore maturity;
- cost and vendor lock-in;
- realistic growth.

Do not add a vector database unless semantic retrieval is actually required.
Do not add distributed storage for imaginary scale.
