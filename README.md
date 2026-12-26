# SectionCitationReceipt

[配布ZIPをダウンロード](./SectionCitationReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Offline evidence line-number audit and minimum approved GNU nl migration repair.**

MIT · Python 3.10+ standard library planner · existing GNU nl for actual output and byte restoration

日本語（配布ZIP内: `README.ja.md`） · Method and verification（配布ZIP内: `VALIDATION.md`）

## What this solves

When a numbered inspection report is regenerated, the same citation number can refer to two different original lines or no line at all. GNU nl recognizes logical-section markers, turns those marker lines into empty output lines, resets numbering unless told otherwise, and processes multiple input files as one logical stream. Blank grouping is also stateful.

This tool uses explicit old and revised files with stable row IDs, plus the old and current shared numbering settings. It records every printed number, section transition, original file/physical line and exact rendered text. A citation can be pinned to its old ordered sequence of original line IDs, rather than merely requiring that some line still has the same number. It selects the minimum authorized settings and joined/separate invocation changes across several jobs, then emits the actual native text and a reversible receipt.

## Try it

Extract the ZIP and open a terminal in the SectionCitationReceipt directory. On a system with Python and GNU nl installed:

    python section_citation.py plan examples/same-number-wrong-origins/contract.json --output reviewed.json > report.json
    python section_citation.py check examples/same-number-wrong-origins/contract.json reviewed.json
    python native_nl.py emit examples/same-number-wrong-origins/contract.json reviewed.json numbered
    python native_nl.py restore numbered restored

In this three-line example the baseline resets the counter at the body marker. Citation 1 now maps to both r0 and r2; citation 2 maps to nothing. The old continuous numbering resolved them independently. The smallest allowed repair is no_reset=true (GNU nl -p). The restored source includes the original section-marker line that native nl replaced with an empty line.

The example file-joined-to-separate shows another problem: processing two files in one invocation changes citations in the second file. The allowed separate route restores the file-scoped reference.

Read examples/blank-carry-marker/citation-trace.tsv for the blank grouping case. Native GNU nl 9.7 can retain the partial count of empty all-style lines across a section marker even when the number counter resets. The planner models and tests this separately.

There are 36 synthetic examples with actual receipts; 32 ready examples include verified native outputs and restored sources. Four deliberately hold.

## Input contract

Use a contract.json in examples as a starting point. The root has these fields:

- old_profile: complete old settings.
- current_profile: complete current settings.
- allow: one nonempty list of permitted values per settings field, including the current value.
- jobs: each has a unique name, old and new file arrays, old_route/current_route, allow_routes including current_route, and locks.

Each old/new file has a name and rows array of {"id":"r0","text":"inspection text"}. A text row has no newline; every row represents exactly one UTF-8 LF-terminated line. Empty files and empty lines are supported. IDs are supplied by the reviewer, unique within each job/side, and can persist over an insertion, deletion or reordering. The tool does not infer semantic identity or automatically read arbitrary binary/text files; the JSON contract is the source authority.

Every profile has these eleven fields:

| Field | Supported GNU nl option |
|---|---|
| delimiter | -d; empty disables markers, or two supported ASCII punctuation characters |
| header, body, footer | -h/-b/-f; a all (subject to blank grouping), t nonempty, n none |
| no_reset | -p when true |
| blanks | -l; 1..8 |
| start, increment | -v/-i; integer -10,000..10,000 (including zero) |
| width | -w; 1..12, minimum width rather than truncation |
| format | -n; ln, rn, rz |
| separator | -s; up to eight ASCII printable or TAB characters, empty permitted |

The supported delimiter characters are ASCII ! % & * + , : ; = @ ^ _ ~ backslash # ? and hyphen. See validation in section_citation.py. Use the default backslash-colon as JSON "\\:", or a pair such as "%%". Repeating the pair once marks footer, twice body, three times header. Marker text must occupy the whole line. Before the first marker the section is body.

joined means one invocation across all the ordered input files. separate invokes independently for each file with the same shared profile. Files always use LF; there is no implicit insertion or deletion of newline boundaries.

Example locks:

    {"kind":"citation","scope":"batch","number":1,"mode":"origins"}
    {"kind":"citation","scope":"file:part-b.txt","number":1,"mode":"origins"}
    {"kind":"line","id":"r2","mode":"number"}
    {"kind":"line","id":"r2","mode":"route"}
    {"kind":"line","id":"r2","mode":"render"}

A citation number is the numeric value as an integer, not the literal padded token. Citation origins compares ordered matching IDs, including collisions, missing and zero matches. count compares only the number of matching IDs. free reports the old and new matching IDs without constraining them. File scope uses precisely the given filename (not the same relative position); batch scope covers all files in that job.

A line number lock compares presence and the numeric number/null. A route lock compares marker status, section name, section epoch (number of marker transitions in its invocation, zero initial) and numeric number. It does not itself pin the file/stream identity. render compares the exact rendered line including the trailing LF. free reports route changes without constraining them. New and removed row IDs are listed. Lock mode and stable ID assignment are the reviewer's decisions.

## Review, emit, restore

The objective is lexicographic: minimize changed shared settings fields plus changed job invocation routes, then the number of common original IDs with changed marker/section/epoch/number tuples across the jobs, then the canonical profile JSON and ordered route-name tuple. The solver exhausts the allowed shared profiles subject to explicit resource limits; each job's routes are independently minimized for a fixed shared profile. A proposal binds the canonical contract SHA-256, chosen profile/routes, score and selected output digest. check recomputes all selections.

The native consumer recomputes the approved proposal and invokes GNU nl in the C locale, with authored temporary UTF-8 LF files. It refuses any byte mismatch. A new output directory holds one numbered .txt per job and manifest.json: file names, row mapping, exact prefix lengths, original marker texts, source/output SHA-256. It does not store the ordinary row texts in the manifest. Restore checks the emitted output hashes, accounts for each output line, strips the recorded ASCII prefixes, reinserts the known marker texts, and verifies each reconstructed source SHA-256. A trusted manifest is required; these hashes detect differences, not malicious replacement of both manifest and data.

Exit 0: match/repair/check/emit/restore successful. Exit 2: plan hold or hold_cap, no proposal. Exit 1: invalid input, stale proposal, I/O/native mismatch, or restoration mismatch. All output filenames/directories are new; stdout redirection itself can overwrite, so never redirect onto an input. Restore never writes to a source path specified in the contract.

## Limits

Supported: finite UTF-8 text rows with LF framing, no embedded CR/LF/NUL, deterministic GNU nl subset, C locale; ASCII two-character delimiter pairs or disabled matching; a/t/n styles only. Arbitrary basic regular expressions, alternate encodings, CRLF, missing final LF, raw byte streams, Windows-specific path rules, GNU versions other than the tested installed 9.7, and deployed performance are outside the verified scope. Source and manifest are local; no network or dependencies are installed. Input cap 4,096 total old/new rows, 16 jobs, 16 files per side/job, 256 locks per job, 12 choices per field, maximum JSON 8 MB. Profile limit 4,096; 65,536 route evaluations; 4,000,000 candidate row evaluations. Resource caps return hold_cap without claiming impossibility.

The tool preserves declared evidence bindings, not whether an inspection statement is true. It does not guess stable IDs, alter report content or establish product demand. Do not publish a receipt containing confidential real report text.

## Reproduce

    python -B tests/oracle.py
    python -B tests/oracle.py --pure
    python -B tests/guards.py
    python -B tests/fixtures.py

Fixture generation creates new example directories, so move the provided examples folder aside first. Tests require installed GNU nl; the planner/check alone use only standard Python. Recorded results are in verification/ and VALIDATION.md.
