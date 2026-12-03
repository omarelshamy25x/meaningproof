# MVP verifier: contract and report (version 0.1.0)

Status: Implemented in `crates/meaningproof-core` (engine 0.1.0). Not a published specification. The format may change incompatibly while the major version is 0.

## Scope

A command-line verifier takes a source JSON document, a target JSON document and a semantic contract, and reports whether the target preserves what the contract declares. It runs locally, needs no network, database or key material, and is deterministic.

Not implemented: signatures, fingerprints, proof bundles, Merkle structures, anchoring, UCUM, ISO 4217 registry checks, currency conversion, relationship rules, JSON Schema files for the contract, other languages.

## Outcomes

| Outcome | Meaning | CLI exit code |
|---|---|---|
| PASS | Every rule held. | 0 |
| FAIL | At least one rule was violated. | 1 |
| INDETERMINATE | A rule could not be decided (unsupported rule kind) and no rule failed. | 2 |
| ERROR | The contract or an input is malformed, or a value is unusable. | 3 |

### Aggregation policy

Rule outcomes are never altered or dropped. The headline outcome is chosen by precedence `FAIL > ERROR > INDETERMINATE > PASS`:

1. If any rule is FAIL, the headline is FAIL. A confirmed violation is not hidden by a rule that could not be evaluated.
2. Otherwise, if any rule is ERROR, the headline is ERROR: verification is incomplete and no pass can be claimed.
3. Otherwise, if any rule is INDETERMINATE, the headline is INDETERMINATE.
4. Otherwise the headline is PASS.

A malformed contract, an unsupported contract version, or a malformed or oversized input document stops verification before any rule runs: the headline is ERROR, `error` is set and `results` is empty. A contract with no rules is an ERROR, not a PASS.

`summary` counts rules per outcome, so an integration can distinguish "FAIL with additional ERROR rules" (`summary.error > 0`) from "FAIL only". Integrations that must treat incomplete evaluation as fatal should check `summary.error` and `summary.indeterminate` as well as the headline.

Rationale: the headline answers "is a violation proven?" first, then "can a pass be claimed?". Change from the earlier draft: previously ERROR outranked FAIL, so a rule with a malformed value could turn a proven violation into a headline ERROR. Exit codes are unchanged: 0 PASS, 1 FAIL, 2 INDETERMINATE, 3 ERROR. Exit code 64 is a usage error and 66 is an unreadable input file; neither produces a report.

## Input handling (trust boundary)

- Each input is limited in size (default 8 MiB, `--max-input-bytes`). Nesting depth: a string, number, boolean or `null` has depth 0; an array or object has depth 1 plus the deepest value inside it, and 1 if it is empty. An input of depth 128 or more is rejected (`NESTING_TOO_DEEP`); the deepest accepted input has depth 127. The limit applies to the contract too (its root object, `rules` array and a rule object are depth 1, 2 and 3).
- Input must be valid UTF-8 JSON. Duplicate object keys, including keys equal after escape decoding, are rejected.
- JSON numbers must be integers within the 64-bit range. Fractions, exponents, `-0` and larger integers are rejected. Decimal quantities are written as JSON strings.
- Decimal strings follow `-?(0|[1-9][0-9]*)(\.[0-9]+)?`. A decimal is accepted if its scale (digits after the point) is at most 28 and its coefficient (all digits as one integer, leading zeros ignored) is at most 2^96 - 1 = 79228162514264337593543950335. A value of up to 28 digits always fits; with 29 digits it fits only up to that number; with 30 or more it never does. Trailing zeros of a fraction count toward both limits and do not change the value. Larger values are rejected, never rounded. No exponent notation. Negative zero equals zero. The decision is [ADR-0006](../architecture/decisions/ADR-0006-decimal-semantics.md).
- Contracts are checked in stages: the JSON parse, then the envelope (`format`, then `version`, read before anything else), then the structure of the supported version. An unsupported `version` is reported as `UNSUPPORTED_CONTRACT_VERSION` even if the contract also has unknown members, because those are defined relative to a version. Every object of a 0.1.0 contract rejects members it does not define, including reserved rules (only `kind` and `id`), `rounding` of mode `none` and `representation` of type `decimal`. Contracts also reject unknown rule kinds, duplicate rule ids, invalid JSON Pointers (RFC 6901), more than 1000 rules, minor-unit exponents above 18 and rounding scales above 28.

## Contract

```json
{
  "format": "meaningproof.semantic-contract",
  "version": "0.1.0",
  "id": "example.finance.payment-minor-to-decimal",
  "rules": [ ... ]
}
```

Locations are JSON Pointers. A pointer that does not resolve means "absent"; an explicit `null` is a different state.

| Rule kind | Checks | Status |
|---|---|---|
| `identity` | String or integer is byte-identical in source and target. No normalization. | Implemented |
| `monetary` | Amount (minor units with declared exponent, or decimal) equals the target after the rounding policy; currency present in both, three uppercase ASCII letters, identical. No tolerance. | Implemented |
| `quantity` | Declared unit labels match the data; `target = round(source * factor)` with a contract-supplied exact factor. The product is exact or the rule is an ERROR (`NUMERIC_OVERFLOW`); only the contract's rounding policy rounds. | Implemented |
| `currency_conversion`, `relationship` | Reserved. Always INDETERMINATE. | Reserved, not implemented |

Rounding: `none` (default, exact equality), `half_even` or `half_up` with a `scale`.

Presence (all kinds; `optional` and `nullable` default to false):

| Source | Target | Result |
|---|---|---|
| value | value | rule evaluated |
| absent | absent | PASS if `optional`, else FAIL |
| null | null | PASS if `nullable`, else FAIL |
| absent or value | the other state | FAIL (absent, unexpected value or null mismatch) |

### Worked example for each rule kind

Each rule below is quoted from an example contract in this repository, with the command that checks it and the lines the report returns for it. The commands write the report to `/tmp/report.json` and then select one rule result from it; the report itself is JSON on standard output, and `jq` is only here to shorten it. Piping into `jq` replaces the exit code with `jq`'s, so the exit codes quoted below are `verify`'s own, read from a run without the pipe. Build first with `cargo build --release --locked`.

**`identity`.** This is `rules[0]` of [`examples/supply-chain/contract.json`](../../examples/supply-chain/contract.json). The source SKU is compared with the field the target calls `product_id`:

```json
{ "kind": "identity", "id": "sku-preserved", "source": "/sku", "target": "/product_id" }
```

```sh
./target/release/meaningproof verify \
  --contract examples/supply-chain/contract.json \
  --source examples/supply-chain/source.json \
  --target examples/supply-chain/targets/fail-sku-case-changed.json \
  --include-values > /tmp/report.json
jq '.results[] | select(.rule_id == "sku-preserved")' /tmp/report.json
```

```json
{
  "rule_id": "sku-preserved",
  "kind": "identity",
  "outcome": "FAIL",
  "code": "VALUE_MISMATCH",
  "message": "identity value differs",
  "source_value": "\"ACME-1001\"",
  "expected_target_value": "\"ACME-1001\"",
  "target_value": "\"acme-1001\""
}
```

The comparison is byte for byte, so a change of case is a mismatch. `verify` exits 1 here, because the report is FAIL. With `targets/pass.json` the same rule reports `PASS` / `OK`, and an integer identity is compared the same way: `units-per-case` puts 12 against 12.

**`monetary`.** This is `rules[1]` of [`examples/finance/contract.json`](../../examples/finance/contract.json). The source amount is minor units with exponent 2, the target is a decimal:

```json
{
  "kind": "monetary",
  "id": "payment-amount",
  "source": {
    "amount": "/amount_cents",
    "currency": "/currency",
    "representation": { "type": "minor_units", "exponent": 2 }
  },
  "target": {
    "amount": "/amount",
    "currency": "/currency",
    "representation": { "type": "decimal" }
  }
}
```

```sh
./target/release/meaningproof verify \
  --contract examples/finance/contract.json \
  --source examples/finance/source.json \
  --target examples/finance/targets/fail-scaling.json \
  --include-values > /tmp/report.json
jq '.results[] | select(.rule_id == "payment-amount")' /tmp/report.json
```

```json
{
  "rule_id": "payment-amount",
  "kind": "monetary",
  "outcome": "FAIL",
  "code": "VALUE_MISMATCH",
  "message": "target amount differs from the expected value",
  "source_value": "12.50 USD",
  "expected_target_value": "12.50 USD",
  "target_value": "1250.00 USD"
}
```

The exponent conversion is the point: 1250 minor units at exponent 2 is 12.50, and the target scaled it a second time. There is no tolerance. A reversed sign reports `SIGN_CHANGE` (`targets/fail-sign.json`) and a changed currency reports `CURRENCY_MISMATCH` (`targets/fail-currency.json`), both FAIL.

**`quantity`.** This is `rules[2]` of [`examples/supply-chain/contract.json`](../../examples/supply-chain/contract.json). The net weight moves from kg to g under the contract's factor:

```json
{
  "kind": "quantity",
  "id": "net-weight",
  "factor": "1000",
  "source": { "value": "/net_weight", "unit": "/net_weight_unit", "expected_unit": "kg" },
  "target": { "value": "/net_weight_g", "unit": "/net_weight_unit", "expected_unit": "g" }
}
```

```sh
./target/release/meaningproof verify \
  --contract examples/supply-chain/contract.json \
  --source examples/supply-chain/source.json \
  --target examples/supply-chain/targets/fail-net-weight-unconverted.json \
  --include-values > /tmp/report.json
jq '.results[] | select(.rule_id == "net-weight")' /tmp/report.json
```

```json
{
  "rule_id": "net-weight",
  "kind": "quantity",
  "outcome": "FAIL",
  "code": "VALUE_MISMATCH",
  "message": "target quantity differs from the expected value",
  "source_value": "2.5 kg",
  "expected_target_value": "2500.0 g",
  "target_value": "2.5 g"
}
```

The factor is exact: 2.5 × 1000 = 2500, and the target changed the unit label without converting the number. A wrong or missing unit label reports `UNIT_MISMATCH` instead (`targets/fail-net-weight-unit-label.json`), and the value is not compared under a label that does not match.

## Report

Fields: `report_format`, `report_version`, `engine_version`, `contract` (id, version), `outcome`, `disclosure` (`redacted` or `full`), `summary` (counts per outcome), `error` (code, input, message, and `detail` in full disclosure; only for input-level errors), `results[]` (`rule_id`, `kind`, `outcome`, `code`, `message`, and in full disclosure `source_value`, `expected_target_value`, `target_value`, `detail`). Serialization order is fixed and the report contains no timestamps or host data, so equal inputs produce identical bytes. Reason codes and error codes are stable identifiers; messages are for people.

### Reason codes

Every rule result carries one reason code. This table is the registry; the spelling rules are in [naming conventions](../architecture/NAMING_CONVENTIONS.md), and the spellings are pinned by `crates/meaningproof-core/tests/report_format.rs`. Removing or renaming a code is a breaking change and needs a changelog entry.

| Code | Outcome | Meaning |
|---|---|---|
| `OK` | PASS | The rule held, or an optional value is absent in both documents, or a nullable value is null in both. |
| `VALUE_MISMATCH` | FAIL | The target value differs from the source (identity) or from the expected value (monetary, quantity). |
| `SIGN_CHANGE` | FAIL | The target equals the expected value with its sign reversed. |
| `CURRENCY_MISMATCH` | FAIL | The currency differs between source and target. |
| `CURRENCY_MISSING` | FAIL | A currency is absent or null in the source or the target. |
| `UNIT_MISMATCH` | FAIL | A unit label is missing, or differs from the unit the contract expects. |
| `REQUIRED_VALUE_ABSENT` | FAIL | A required value is absent in both documents. |
| `TARGET_VALUE_ABSENT` | FAIL | The value is present in the source and absent in the target. |
| `TARGET_VALUE_UNEXPECTED` | FAIL | The value is absent in the source and present in the target. |
| `NULL_MISMATCH` | FAIL | The value is null in one document and a value in the other. |
| `NULL_NOT_ALLOWED` | FAIL | The value is null in both documents and the rule is not nullable. |
| `MALFORMED_VALUE` | ERROR | A value cannot be used: wrong type, invalid decimal literal, a decimal outside the limits above, or a currency that is not three uppercase ASCII letters. |
| `NUMERIC_OVERFLOW` | ERROR | The exact product `source * factor` is not representable: after the trailing zeros of its fraction are removed it still needs more than 28 decimal places or a coefficient above 2^96 - 1. The engine never rounds a product silently, and a product that is representable is never refused because of the size of an intermediate value. |
| `UNSUPPORTED_RULE` | INDETERMINATE | The rule kind is reserved and not implemented. Never PASS. |

### Error codes

An error code appears in the report's `error` member when verification stops before any rule runs. The headline outcome is then ERROR and `results` is empty. The `input` member names the document: `contract`, `source` or `target`.

| Code | Meaning |
|---|---|
| `INPUT_TOO_LARGE` | The input exceeds the size limit. |
| `INVALID_ENCODING` | The input is not valid UTF-8. |
| `INVALID_JSON` | The input is not valid JSON (including trailing content). The message gives the line and column; the parser's explanation is in `detail`. |
| `DUPLICATE_KEY` | An object contains the same key twice. |
| `NESTING_TOO_DEEP` | The input exceeds the nesting limit. |
| `UNSUPPORTED_NUMBER` | A JSON number is not an integer within the 64-bit range. |
| `INVALID_CONTRACT` | The contract is structurally or semantically invalid. |
| `UNSUPPORTED_CONTRACT_VERSION` | The contract version is not supported by this engine. |

## Compatibility (version 0.1.0)

The formats are unstable while the major version is 0: any change may be incompatible and is recorded in the changelog. Today the contract `version` must equal the engine's exactly (`UNSUPPORTED_CONTRACT_VERSION` otherwise), unknown members and unknown rule kinds are rejected, reserved rule kinds give INDETERMINATE, and the report has `report_version` with no negotiation. A proposed compatibility model for later versions is in [RFC 0001](../rfcs/0001-contract-and-report-compatibility.md) (Draft; not decided).

## Disclosure and privacy

Reports can contain business data, so the default is `redacted`. Library callers get the same default (`Options::default()`); the CLI requires `--include-values` for full disclosure.

| Report content | Redacted (default) | Full |
|---|---|---|
| `source_value`, `expected_target_value`, `target_value` | omitted | included |
| `detail` fields (unit labels, duplicate keys, serde and contract explanations, input sizes: anything taken from or measured on an input) | omitted | included |
| `message` | fixed text per cause; contains no input-derived text or values. The only variable parts are the line and column numbers of a JSON syntax error | same |
| `error.code` and `error.input` | included | included |
| rule ids, kinds, outcomes, reason codes, counts, contract id and version | included | included |
| CLI stderr | file paths and usage messages only | same |

Limitations: reason codes and rule ids still disclose which attribute failed and how; counts disclose how many rules failed. Contract content is treated as non-sensitive. Redaction removes values from the report only; it does not make the inputs anonymous, and it is not a claim of compliance with any privacy law. Full-disclosure reports must be handled like the source data. Both modes are deterministic.

## Minimum supported Rust version

1.88, declared in `Cargo.toml` as `rust-version`. Verified on 2026-12-02 by `cargo +1.88.0 test --locked` (55 tests passed at that time; the CI job for the minimum supported version runs the current suite) and by building with the stable toolchain. Rust 1.80, the previously declared value, fails: with the committed `Cargo.lock`, `toml_edit 0.25.21` (a build-time dependency) requires Cargo's `edition2024` feature, which Cargo 1.80 does not support. Dependency metadata states that the normal dependency tree needs at least 1.85; the test dependency `proptest 1.12.0` needs 1.88. Versions between 1.80 and 1.88 were not tested and are not claimed. No `rust-toolchain.toml` is used; developers choose their own toolchain at or above the minimum.

## Known limitations

- Quantity conversion factors are supplied by the contract author. The verifier does not check dimensional correctness or consult a unit registry. An established units implementation (UCUM) has not been integrated; this is an open decision, not a claim of unit-safety.
- Currency codes are format-checked, not looked up in ISO 4217. Minor-unit exponents are declared in the contract, not derived from the currency.
- Equal strings are compared byte-for-byte; visually identical Unicode strings with different code points do not match.
- Decimals are limited to a scale of 28 and a coefficient of 2^96 - 1 (the storage format of the decimal library). This is not "28 significant digits": see ADR-0006.
- Correctness of the output depends on correctness of the contract. A report states what was checked, not that either document is true.

## Proof boundary (designed, not implemented)

The report is a pure value produced by the core with deterministic serialization. A later proof layer is expected to bind: contract fingerprint, source fingerprint, target fingerprint, the report bytes and signature metadata. That requires a canonicalization decision for the contract and input documents, which is undecided. No fingerprint or signature code exists.
