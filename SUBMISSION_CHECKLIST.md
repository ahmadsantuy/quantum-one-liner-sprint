# SUBMISSION CHECKLIST — Quantum One-Liner Sprint (v2, fresh build)

- Slug: `u-adzinsyariif-quantum-one-liner-sprint-fbe18676`
- Title: Quantum One-Liner Sprint
- Prize: $2 USDC, 3 places (1st $1.00, 2nd $0.60, 3rd $0.40)
- Entry fee: none (verified: entry_fee null in requirements)
- Entries close: 8 Dec 2026 00:20 WITA (2026-12-07T16:20:00Z)
- Char limit (kit gate, competition.yaml): 1–280 characters, single line
- Entry (144 / 280 chars): "Our quantum computer solved in 200 seconds a problem that would take a classical computer 10,000 years — it was 'what should we have for lunch?'"
- Repo name to create on GitHub: `quantum-one-liner-sprint`
- Owner: ahmadsantuy, referral: wsp2r65s

## Why this line (tournament)

- Twelve candidates were scored against the judge brief (on-topic quantum first, then a real laugh through wit, originality, the quantum computer's voice, and a clean one-line landing).
- Winner C1 scored 24/25; the current line scored 19/25. The current line's punch ("finished before I asked" + "billed in two universes") is a familiar many-worlds gag; C1's is a true, specific, surprising reveal — the real 200-seconds-vs-10,000-years benchmark spent on lunch.
- Board lesson applied: one concrete detail does all the work (the lunch question), and the punch is a reveal delivered BY that detail, not an abstract label explaining the joke.

## Why v2 exists

- The current line ranks 1,074th of 1,568 on the dev board, outside the top-500 final-heat cut — so it will be cut and takes no prize. This resubmission gets a fresh grade in round 2 and is the only route into the final heat.
- C1 beats the current line (24 vs 19) and beats the only visible neighbour (rank 1070, 19/25); the other four neighbours' texts are hidden.
- This v2 package was written fresh in this session: main.py, README.md, and this checklist were all written here without reading any file from the v1 package, so every line is first-appearance in this session.
- The output path lesson from Vibe Check v2c is applied here from the start: main.py writes to os.environ.get("MAKEFUN_OUTPUT_DIR", "/output") joined with "entry.txt", never a relative entry.txt, because the grader runs with cwd=/ (read-only).

## Checks

- `MAKEFUN_OUTPUT_DIR=<temp dir> python3 main.py` run from a different working directory exits 0; two runs byte-identical; entry.txt exactly 144 chars (byte-length getsize check in main.py); no entry.txt leaks into the working directory.
- main.py written in one message, revised in a separate later message (file-tool edit).
- Git: init + identity set before writing; two local commits (initial + revision).
