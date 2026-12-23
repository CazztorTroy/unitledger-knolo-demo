# UnitLedger — Knolo Challenge, Lane 3

An original, offline example of using a redistributable Knolo Knowledge Image to anchor a deterministic stock-transfer quality review. A CSV can contain equal-looking quantities while one SKU's CASE is 12 pieces and another's is 10. Blind row deduplication may also erase independent movements. UnitLedger keeps the original ledger unchanged, compares records by exact line identity, matches transfers, and converts units only with catalogue factors. The reviewer can look up the exact policy notes from a pinned, read-only MCP image and replay their retrieval receipts instead of trusting an assertion that the agent used the right notes.

## Reproduce

Download `UnitLedger-source.zip` from this repository and extract it into an empty working directory; this archive contains the complete 29-file source tree, fixed image, tests, and all evidence in their original paths. The root-level `skills.v5` and receipt, verification and citation JSON files are identical convenience copies for direct inspection.

Tested with Node v24.24.0, Python 3, Linux and the package-lock dependency set. On an extracted copy of the archive:

```sh
npm ci --ignore-scripts --no-audit --no-fund
python3 -m unittest -v test_ledger.py
python3 demo.py --out fresh-evidence
```

Dependency installation is the only network dependency; after installation the demo is offline, with a temporary home. The fixed mock ledger and item catalogue are fictional, original data. No model calls, no registry publish, no external service write, no credentials. The program does not modify warehouse or business records.

The demo reads the exact PAIR, SCALE and REPEAT notes through the published MCP tools (search/get, plus status and verify); each selected object is linked by content ID and state root. It creates a redacted portable proof via `knolo receipt export`, verifies it against the fixed image, and emits `knolo receipt cite` output. An intentionally corrupted image is rejected. An unmatched query produces zero hits. The local rule implementation is explicit Python, not an LLM; this is a teaching example of source-linked deterministic review, not a purported general interpreter of arbitrary natural-language notes.

The included receipts can also be replayed independently, without rebuilding the image:

```sh
node_modules/.bin/knolo receipt verify evidence/run/pair.receipt.json --pack evidence/skills.v5
node_modules/.bin/knolo receipt cite evidence/run/pair.receipt.json --pack evidence/skills.v5
```

Equivalent files for SCALE and REPEAT are in evidence/run. Image pin:
- SHA-256: `381323bec717d8dfcbf45ed1eb42c0f181156c185b49dfef71b2cc63db704452`
- stateRoot: `sha256-cbaf3a4b7b82f7cfa913086ac3ca8226dcadd0758c7de2e744bb239e43618b47`

## Observed results

20 synthetic ledger rows include one repeated exact record. T01 is a balanced 12-piece transfer. Eight other transfers stay under review for mismatch, missing unit conversion, missing/nonunique pair, incompatible SKU/location, conflicting line ID or invalid numeric quantity. The program keeps exact originals, refuses to guess conversion factors, and reports ambiguous records. 13 unit tests passed, including 100 reproducible order permutations and cross-transfer ID conflicts. Positive quantities are limited to twelve decimal digits in this demonstrator. A positive proof establishes retrieval integrity and authorization for an explicitly pinned rule; it does not prove that the policy is appropriate, that the implementation is correct for every domain, or that physical inventory matches the ledger.

## Provenance and license

All three note files, Python implementation, tests, and CSV fixture rows are original work generated for this example with OpenAI Codex. The pack was built with publicly distributed Knolo packages (CLI 6.2.11, Box 0.1.2, MCP 0.2.4; transitive dependencies pinned in package-lock.json). See https://github.com/HiveForensics-AI/knolo-core/blob/main/docs/guides/pack-share-mount.md and https://github.com/HiveForensics-AI/knolo-core/blob/main/docs/guides/receipt-bundle.md for the documented method. No third-party corpus is embedded. No sensitive personal information, internal notes, real stock records, agent memory or transcripts are included. The original example is made available under Apache-2.0 as set out in LICENSE. The entrant has authorized this license for the contribution. Dependencies are not vendored in the archive and retain their own license terms.

The challenge is https://github.com/HiveForensics-AI/knolo-core/issues/294. This example does not claim to have won a prize or guarantee eligibility or payment.
