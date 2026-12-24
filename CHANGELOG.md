# Changelog

What changed in each release, and why. Newest first.

## 0.2.0 (2026-12-24, tag `v0.2.0`): works with vsl-core 0.6

**Before:** vsl-agt had its own check that an Invariant rule returns a boolean. It refused NumPy's `True` and `False`, and required vsl-core `>=0.4,<0.6`.

**After:** it uses vsl-core's `require_bool`, so all adapters agree, and NumPy's booleans count. It requires vsl-core `>=0.6,<0.7`, where a Gamma threshold must be greater than 1.

## 0.1.2 (2026-12-23, tag `v0.1.2`): Apache License 2.0

**Before:** the MIT License.

**After:** the Apache License 2.0, which also gives users a licence to any patents contributors hold on their work. Nothing else changes: the code behaves as in 0.1.1.

Versions up to 0.1.1 stay under the MIT License.

## 0.1.1 (2026-12-13, tag `v0.1.1`): works with vsl-core 0.5

**Before:** vsl-agt required vsl-core `>=0.4,<0.5`, so it could not be installed next to
vsl-core 0.5.0.

**After:** it requires `>=0.4,<0.6`. vsl-core 0.5.0 adds governance specs (`vsl_core.spec`) and
changes nothing this package uses; the test suite passes against both 0.4 and 0.5. No code
changes.

## 0.1.0 (2026-11-27, tag `v0.1.0`): first version, published on PyPI

**Before:** VSL gates could run in Microsoft's Agent Governance Toolkit only by hand, outside its
interception chain, and nothing tied AGT's audit trail to the VSL ledger.

**After:**
- `VSLInterceptor`: an Agent Hooks (`agent-hooks/0.1`) interceptor. At `pre_tool_call` it runs the
  tool's PreNodes and Invariants, records each decision, and allows or denies; at `post_tool_call`
  it records that the tool ran. Denials are closed in the ledger, an Invariant can enter a Terminal
  State released only by a named human, and every entry names the host record it belongs to. The
  Terminal State is read back from the ledger at start, so it survives a restart.
- `VSLToolCallInterceptor`: AGT's own `ToolCallInterceptor` protocol, for `CompositeInterceptor`
  chains and the adapters that call interceptors. `track(fn)` records each run of a gated tool
  automatically, pairing it with the allowed intercept before it; a run with none is recorded as
  unmediated, which `enforcement()` reads as `AFTER_ACTION`.
- `AGTAdapter`: vsl-core's `VSLAdapter`, conformance-suite clean.

Requires `super-semantics-vsl>=0.4,<0.5` and `agent-hooks-sdk==0.1.0b3`; the `agt` extra adds
`agent-governance-toolkit-core>=5,<6`.

**Why:** AGT decides whether a call may run; VSL adds gates on measured thresholds, hard rules with a
human-released Terminal State, and a hash-chained record of whether each gate decided before its
action ran.

**Tests:** 36 pass against agent-hooks-sdk 0.1.0b3 and agent-governance-toolkit-core 5.0.0 (20,
and the AGT-native tests skipped, without AGT installed).
