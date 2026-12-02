---
title: "SliceShare: Verifiable Slice-Level Outsourced Data Sharing with Lightweight User Recovery"
collection: publications
category: manuscripts
permalink: /publication/2026-11-30-sliceshare-verifiable-slice
excerpt: "This paper introduces SliceShare, a framework enabling verifiable, fine-grained slice-level outsourced data sharing with lightweight, pairing-free user recovery."
date: 2026-11-30
venue: "IEEE Transactions on Mobile Computing (TMC)"
doi: "TBD"
paperurl: "TBD"
citation: "Shuai Shang, Xiong Li, Changsong Jiang, Yicong Du, Chunhua Su, Xiaosong Zhang. SliceShare: Verifiable Slice-Level Outsourced Data Sharing with Lightweight User Recovery. IEEE Transactions on Mobile Computing. 2026, (Early Access)."
---
### Contributions & Highlights
- **Slice-Level Outsourced Sharing:** Formulated a fine-grained sharing model that enables users to recover only requested indexed slices from structured datasets while keeping undisclosed slices confidential.
- **Request-Bound Integrity & Lightweight Recovery:** Presented **SliceShare**, integrating **SliceProof** for request-bound response verification with **PVOD-KPABE**, a DDH-based, pairing-free KP-ABE scheme for privately verifiable outsourced recovery.
- **Formal Security & High Efficiency:** Formalized the security model, proved security under stated assumptions, and implemented a Rust prototype achieving **6.9×–15.2×** online speedups over existing adaptations while guaranteeing response integrity.
