# TranslatePhaseReceipt 1.0

[配布ZIPをダウンロード](./TranslatePhaseReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Check character-replacement pipeline changes before generated characters are replaced again or normalization changes matching.** Swapping a and b with simultaneous `str.translate` differs from two successive `str.replace` calls. NFC/NFD placement can change whether a rule matches at all. A table built with duplicate character/ordinal rows can collapse them before translation. This offline tool records actual Python string behavior on explicit fixtures and finds the minimum *permitted* policy edits that preserve stated observations.

日本語（配布ZIP内: `README.ja.md`） · Sources and validation（配布ZIP内: `VALIDATION.md`） · [MIT](LICENSE)

## Try

Python 3.10+ intended; CPython 3.12.16 + Unicode database 15.0.0 verified. Main CLI and exported replay use only Python standard library: no installation, account, network, or paid API. Independent normalization tests additionally use an existing Node.js runtime, documented below. Extract all files and run from the project directory (use `py -3` on Windows if needed).

```sh
python3 -B translate_phase.py plan examples/01-swap-not-cascade.json --out receipt.json --export replay
python3 -B translate_phase.py check examples/01-swap-not-cascade.json receipt.json
python3 -B replay/replay.py replay/recipe.json > actual.json
```

actual.json equals replay/trace.json. The exported script is independently runnable, not an import of the planner. Paths must be new; pick different names for another run.

Example: input abba, table a→b, b→a. Actual simultaneous translate returns baab. Sequential forward replacements return aaaa. The declared old-text view selects translate in one edit rather than accepting the cascade. The detailed stage trace includes actual text, codepoints, byte length, mapping table, per-rule occurrence counts and normalization intermediates. See walkthrough/ and examples/index.json (36 synthetic cases).

## Input contract

Exactly version, steps, fixtures, views. Example:
```json
{
  "version":1,
  "steps":[{"old":{"op":"translate","before":"none","after":"none"},
    "choices":[{"op":"effective_forward","before":"none","after":"none"},
               {"op":"translate","before":"none","after":"none"}]}],
  "fixtures":{"Main":{"text":"abba",
    "tables":[{"kind":"pairs","rows":[["a","b"],["b","a"]]}],
    "probes":["a","b"]}},
  "views":[{"id":"keep","fixture":"Main","stage":1,"metric":"text","target":"old"}]
}
```

- version is integer 1. steps has 1–48 entries, each exactly old and choices. Choices has 1–5 distinct operation objects; index zero is current candidate. Old is permitted only if explicitly included.
- fixtures is 1–6 named fixtures, each with exactly text, tables, probes. Initial text ≤256 Unicode scalar values (including NUL/control/noncharacter scalar values, excluding isolated surrogates). Tables array exactly one table per step, even for noop. Each fixture has 0–16 distinct nonempty probes, each 1–8 scalar values, interpreted as literal substrings.
- Fixture and observation IDs: ASCII letter followed by up to 31 ASCII alphanumerics/underscore/hyphen. Whole UTF-8 JSON ≤6,000,000 bytes; unknown/duplicate object keys, nonfinite numbers, unknown policy, invalid lengths and non-scalar values rejected.

### Table definition

Two shapes:

1. `{"kind":"pairs","rows":[["a","b"],[97,"x"],["a","z"],["!",null]]}`.
   - 0–16 rows. Key must be a single Unicode scalar character or an integer Unicode scalar ordinal (0..0x10FFFF excluding surrogate interval). Value must be null (delete), integer scalar ordinal (one character), or a string of up to eight scalar values (empty deletes).
   - Actual effective table is built as `str.maketrans(dict(rows))`. Exact repeated keys in the input row sequence are collapsed by dict in their original insertion slot; character keys and matching integer ordinal keys are different in the dict but collapse when maketrans converts characters to ordinals. In the example, "a" has first slot with updated z, then 97 has later slot x; the effective rule for ordinal 97 is x, not z. This uses actual Python table construction. Duplicates in these row arrays are intentionally supported; duplicate *JSON object names* are rejected.
2. `{"kind":"xy","source":"aba","target":"bax","delete":"z"}`.
   - Source/target ≤16 scalars, equal lengths; delete ≤16 scalars. Calls actual three-argument str.maketrans. Duplicate source characters and deletion overlaps resolve according to actual ordered construction. A deletion can override a source mapping.

Effective rules are serialized as ordered [ordinal, value] pairs, retaining null/int/string distinction. For xy, the raw rules are aligned source/target character ordinals followed by delete entries. These ordered raw rules intentionally do **not** collapse duplicates. For pairs they are the original rows converted to ordinal keys. They are available to model mistakes in a repeated replacement implementation. Both table forms are validated even when a noop policy ignores them.

### Operation object

Exactly op, before, after. before and after are each "none", "NFC", "NFD", "NFKC", or "NFKD". They call native unicodedata.normalize at the corresponding phase (none skips). They can differ, be equal, or both skip. No implicit normalization; composition and compatibility replacement can change codepoint identity.

| op | execution between before/after |
|---|---|
| translate | actual str.translate with effective maketrans table; generated output not retranslated in that call |
| effective_forward | sequential actual str.replace per effective rule, in effective insertion order |
| effective_reverse | same, last effective rule first |
| raw_forward | sequential actual str.replace per original row order, including duplicates |
| raw_reverse | same, reverse raw row order |
| noop | no replacement; only explicitly requested normalization |

All replacements use a single scalar as old substring, not arbitrary regex or multi-character patterns. Python replace operates on the current text for that rule, so it can see generated keys from previous rules. Within one replace call, newly generated characters are not recursively consumed by that same call. The translation table is not a language translator.

### Stage trace and views

The trace stores status (initial/ok/limit/blocked), text, codepoints (ordered numerical ordinal list), length in scalars, utf8_bytes (byte count), counts of literal probes (non-overlapping str.count), table (effective table or null), events (applied ordinal key, actual replacement string, occurrence count), phases (before_text, middle_text) and limit_at. For translate, counts apply to the original after-before text; for sequential replacement, to the current text before each rule. A phase table with null or empty values maps to an empty replacement string in events; the table itself still differentiates them. State does not include an op name; it captures actual observations. No claim of per-grapheme offsets, character lineage, or visual equality.

views contains 1–60 observations, at least one hard target. Each has id, fixture, stage, metric, target. Stage 0 initial, n just after step n. target old preserves old behavior; candidate preserves choice-zero behavior; soft is only a secondary score. Metric state means the entire stage. Otherwise any trace field can be targeted by name: status, text, codepoints, length, utf8_bytes, counts, table, events, phases, limit_at. Metric count extra field probe must be a string present in that fixture's probes. Views use exact comparisons; arrays ordered, strings exact (no normalization at comparison time). A length-only view can miss different text; a text-only view may tolerate different rule application counts. Pick observations matching actual consumer needs.

A fixture text is limited to 2,048 scalars at every intermediate: before normalization result, each replacement action (or translation), and after normalization. The code checks the limit after each operation. Inputs to each native call are bounded and table expansions are bounded, so a call can overshoot before detection but there is no uncontrolled multi-rule expansion. A limit stage has null text/codepoints/length/bytes/counts, identifies limit_at and may include table and applied-event prefix, no clipped "successful" text. Later stages blocked. These are controlled audit limits, not actual Python text limits.

## Search and receipts

Actual native Python replays the old and choice-zero scenarios. If either reference exceeds the text limit, the plan is hold_reference_limit with no export. During alternative search, any exceeded limit disqualifies the vector even if a hard view asks only about an earlier stage. Search then enumerates increasing changed-step count, fully evaluates the first feasible depth, ranks by number of edited steps, number of declared views changing from candidate (hard or soft), then lexicographic full choice-index vector. Maximum 1–10,000 evaluated candidate vectors (--cap, default 10,000; choice-zero counts, old does not). If a depth is interrupted, hold_cap, no selected recipe. Exhaustion without feasible choice yields hold_infeasible. Nominal combinations are informational, not materialized.

Exit 0 match/repair, 3 any hold, 2 invalid, failed receipt, I/O or oversized receipt. Receipt has runtime (Python/UCD), canonical contract hash, old and candidate trace and observations, targets and count, selected trace/steps/views, edits and objective on success. check recomputes full receipt with recorded cap; valid holds also check. This is reproducibility, not a digital signature. Oversized receipts rejected instead of truncated. Search bounds are not wall-time guarantees.

Success --export writes replay.py, recipe.json, trace.json, observations.json. No overwrite; no external access or mutation. Input strings and all intermediate results appear in the receipt: do not include secrets/personal data in contracts you may share. No normalization or output is applied to source documents.

## Scope / verification

This is a restricted finite string experiment, not a full code refactoring tool, translation/language system, encoding detector, grapheme segmenter, accent-insensitive matcher, universal Unicode proof or security sanitizer. No bytes.translate, regex, custom mapping objects, arbitrary executable input, surrogate strings, or arbitrary multi-scalar replacement keys. Only tested Python/UCD and synthetic repertoire; other runtime versions may differ. No demand or novelty assertion.

Main use requires Python only. Independent tests additionally invoke an already installed Node.js (tested 24.24.0 / ICU 78.3 / Unicode 17.0) via local subprocess for normalization comparisons; no package installation or network. Pure translation/replace reference iterates codepoints independently; test repertoire is shared/stable across the two Unicode versions. See VALIDATION.md for details and coverage.

```sh
python3 -B tests/oracle.py
python3 -B tests/matrix.py
python3 -B tests/release.py
sha256sum -c SHA256SUMS
```
