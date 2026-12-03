# Examples

Input files for `meaningproof verify`, small enough to read. Each directory pairs one `source.json` with one `contract.json` and a `targets/` directory of records to check against that contract.

Every fixture here is synthetic. The identifiers, weights and amounts are invented for these examples; nothing comes from a real company, product or person, and nothing here is a conformance vector. These files show what the tool checks and how a report looks. They do not define correct behavior.

## Directories

| Directory | What moves where |
| --- | --- |
| [`supply-chain/`](supply-chain/) | A product record from an ERP to a catalog: SKU, GTIN, net and gross weight in kg, width in mm, pack size, category code. Contract `example.supply-chain.erp-to-pim-product` |
| [`finance/`](finance/) | A payment record from minor units to a decimal amount. Contract `example.finance.payment-minor-to-decimal` |
| [`challenges/`](challenges/) | Cases that need a contract of their own, and the case list `cases.json` |

`supply-chain/` and `finance/` each hold:

- `contract.json`: the rules, that is which fields must be preserved and under which conversion.
- `source.json`: the record before the transformation.
- `targets/`: one file per case, named for the outcome it should produce.
- `contract-unsupported.json`: the same records with one extra rule of a kind this engine version does not implement, to show how an unsupported rule is reported instead of guessed at.

`challenges/` holds the case list and one directory per case that needs its own contract:

- `c001-rounding-policy/`: the same source and target under two contracts that differ only in the rounding mode, `half_up` and `half_even`, with a value that lands on the tie at the second decimal.
- `c002-lookalike-hyphen/`: an identifier where the target carries a look-alike character in place of the hyphen, and the two sides name the field differently.
- `c003-unsupported-relationship/`: a `relationship` rule the engine does not implement, with a target for each side of the question.

## File names

| Name | What it holds |
| --- | --- |
| `contract.json`, `source.json` | The rules, and the record before the transformation |
| `targets/pass.json`, `targets/pass-*.json` | A target the contract should report PASS for |
| `targets/fail-*.json` | A target that breaks at least one rule, so the report is FAIL |
| `targets/error-*.json` | A target that cannot be read as input, so the report is ERROR before any rule is evaluated |
| `targets/mixed-*.json` | A target with both a broken rule and an unreadable part |
| `contract-unsupported.json` | A contract with a rule kind the engine does not support, which gives INDETERMINATE and never PASS |

The rest of the name says what is wrong with that target: `fail-gtin-leading-zero-lost.json`, `error-weight-decimal-comma.json`. The question each case asks, and what the reference implementation reports today, are in [`challenges/cases.json`](challenges/cases.json). Which test covers which fixture is in the [verification case catalogue](../docs/architecture/VERIFICATION_CASE_CATALOG.md).

## Run one case

Build first, then name the contract, the source and one target. The report is JSON on standard output; the `jq` calls below only shorten it for the page, and `jq` is not needed to use the tool.

```sh
cargo build --release --locked
./target/release/meaningproof verify \
  --contract examples/supply-chain/contract.json \
  --source examples/supply-chain/source.json \
  --target examples/supply-chain/targets/fail-gtin-leading-zero-lost.json \
  --include-values > /tmp/report.json
echo "exit code: $?"
```

That prints `exit code: 1`, because the report is FAIL. `--include-values` adds the input values to the report; without it the report carries only rule ids, outcomes and reason codes. The report is JSON on standard output, so a short view of it:

```sh
jq '{outcome, summary, results: [.results[] | select(.outcome != "PASS")]}' /tmp/report.json
```

```json
{
  "outcome": "FAIL",
  "summary": {
    "pass": 6,
    "fail": 1,
    "indeterminate": 0,
    "error": 0
  },
  "results": [
    {
      "rule_id": "gtin-preserved",
      "kind": "identity",
      "outcome": "FAIL",
      "code": "VALUE_MISMATCH",
      "message": "identity value differs",
      "source_value": "\"09506000134352\"",
      "expected_target_value": "\"09506000134352\"",
      "target_value": "9506000134352"
    }
  ]
}
```

The GTIN was a string with a leading zero in the source and an integer in the target, so the identity rule reports the loss.

## The other outcomes

A passing target, which exits `0`:

```sh
./target/release/meaningproof verify \
  --contract examples/supply-chain/contract.json \
  --source examples/supply-chain/source.json \
  --target examples/supply-chain/targets/pass.json > /tmp/pass.json
echo "exit code: $?"
jq -c '{outcome, summary}' /tmp/pass.json
```

```text
exit code: 0
{"outcome":"PASS","summary":{"pass":7,"fail":0,"indeterminate":0,"error":0}}
```

An unreadable target, which exits `3` with no rule results:

```sh
./target/release/meaningproof verify \
  --contract examples/supply-chain/contract.json \
  --source examples/supply-chain/source.json \
  --target examples/supply-chain/targets/error-truncated.json > /tmp/error.json
echo "exit code: $?"
jq -c '{outcome, error}' /tmp/error.json
```

```text
exit code: 3
{"outcome":"ERROR","error":{"code":"INVALID_JSON","input":"target","message":"input is not valid JSON (line 5, column 0)"}}
```

A contract with a rule kind the engine does not implement, which exits `2`:

```sh
./target/release/meaningproof verify \
  --contract examples/finance/contract-unsupported.json \
  --source examples/finance/source.json \
  --target examples/finance/targets/pass.json > /tmp/unsupported.json
echo "exit code: $?"
jq -c '{outcome, results: [.results[] | {rule_id, outcome, code}]}' /tmp/unsupported.json
```

```text
exit code: 2
{"outcome":"INDETERMINATE","results":[{"rule_id":"transaction-id","outcome":"PASS","code":"OK"},{"rule_id":"to-reporting-currency","outcome":"INDETERMINATE","code":"UNSUPPORTED_RULE"}]}
```

The rules it can decide still run. The one it cannot is reported as INDETERMINATE, and the overall outcome is never PASS.

## A case with two contracts

`challenges/c001-rounding-policy/` asks the same question under two contracts. The width is 12.25 mm, which is 1.225 cm, and the target says 1.23 cm:

```sh
for mode in half-up half-even; do
  ./target/release/meaningproof verify \
    --contract examples/challenges/c001-rounding-policy/contract-$mode.json \
    --source examples/challenges/c001-rounding-policy/source.json \
    --target examples/challenges/c001-rounding-policy/target.json > /tmp/c001-$mode.json
  code=$?
  printf '%s: %s, exit %s\n' "$mode" "$(jq -r .outcome /tmp/c001-$mode.json)" "$code"
done
```

```text
half-up: PASS, exit 0
half-even: FAIL, exit 1
```

The contract you write decides the answer: rounding half up takes the tie to 1.23, rounding half to even takes it to 1.22. The tool applies the mode the contract declares and reports the mismatch, it does not choose one.

## The case list

[`challenges/cases.json`](challenges/cases.json) numbers the cases CH-001 to CH-033. Each entry names its files relative to this directory, the question it asks, and what the reference implementation reports today. That last part is the author's result, not an independent one. One entry in full:

```sh
jq -c '.cases[] | select(.id == "CH-017") | {id, theme, files, question, reference_result}' examples/challenges/cases.json
```

```text
{"id":"CH-017","theme":"decimal-precision-rounding","files":{"contract":"challenges/c001-rounding-policy/contract-half-up.json","source":"challenges/c001-rounding-policy/source.json","target":"challenges/c001-rounding-policy/target.json"},"question":"With ties away from zero, is 1.23 correct?","reference_result":{"outcome":"PASS","rules":[{"rule_id":"width","outcome":"PASS","code":"OK"}]}}
```

The `files` paths in an entry are relative to `examples/`, so from the repository root each one is prefixed with `examples/`, as in the commands above.

## Where to read next

- [Supply-chain use case](../docs/validation/SUPPLY_CHAIN_USE_CASE.md): the problem these product records come from, and what is and is not claimed about it.
- [Verification case catalogue](../docs/architecture/VERIFICATION_CASE_CATALOG.md): every implemented and research-only case, with the fixture and test for each.
- [Verification challenges](../docs/community/VERIFICATION_CHALLENGES.md): how to reproduce a result, dispute one, or write your own implementation and compare.
- [Contract and report format](../docs/design/MVP_CONTRACT_AND_REPORT.md): the rule kinds and report fields these files use.

Adding a case: give it a target named for the outcome you expect, and a contract only if the shared one cannot ask the question.
