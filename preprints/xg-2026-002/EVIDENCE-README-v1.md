# Evidence supplement for Existence and Nonexistence of Butson Hadamard Matrices

Xi Ge and Zihong Tian — public preprint v1, 29 December 2026.

## Download and verification

Download **all six evidence-v1-*.zip** files from https://gexi-hub.github.io/preprints/xg-2026-002/ and extract each ZIP into the same empty directory. The five separate large-table ZIPs contain portions of two certificate tables, and the core ZIP contains the other data, code, selected original proof extracts, instructions, and SHA-256 manifest. Run:

```sh
python3 assemble_gh_tables.py
sha256sum -c SHA256SUMS
python3 fixed/check_constructions.py
python3 check_analytic_R16.py
python3 check_independent_constructions_and_index.py .
python3 check_GH_analytic32_64.py
bash run_evidence.sh
```

Use Python 3.10+, NumPy, SymPy, Bash and GNU C++17; keep assertions enabled. The complete selected replay is computationally intensive. Verify hashes before running: the runner may overwrite generated logs and data. The stored log files record the screening replay made on 28 December 2026 in the preceding validation workflow (fourteen computational modules and two targeted checks, all exit status 0); a local directory prefix in one logged path was removed. The separate rational-bound log records the additional exact independent endpoint checks. The selected scientific input bytes and independent check code are preserved.

## Proof-source crosswalk and scope

The numbered references to the original GH proof source in the English paper retain their fixed numbering; see indices/GH_proof_locator_R16.csv. The publicly archived original proof modules and relevant original-language proof extracts suffice to locate the cited argument:

- Lemma 1 and Theorems 2--3: public modules character-map.tex and family.tex.
- Theorems 4, 5 and 7: public index12 and index12-certificates, plus the exact selected statement and construction excerpts.
- Lemmas 8--9: public thresholds.tex and the additional exact extracts for Theorems 13--15, including the analytic threshold proof and supporting moment estimates.
- Theorem 19: public asymptotic.tex.
- Theorem 23: exact index-20 proof extract.
- Theorems 26--27: exact index-28/36 and general-index excerpts; also run/GH28_GH36/Proof_CN.md and General_CN.md.
- Theorem 3 of the historical Hadamard extensions: the individual four-field proof extract (only its construction upper witness is used).
- Public proof modules are preserved under run/public/butson-hadamard-existence-survey/proofs from the fixed public repository snapshot https://github.com/GeXi-hub/butson-hadamard-existence-survey/tree/e2da723c39dd03b97242b5b8e8373352952a123b/proofs . The original proof source and its extracts use the original-language notation. The supplementary extracts are not independently compilable manuscripts. Original complete historical Chinese manuscripts, private review reports and correspondence are not part of this public supplement.

A citation correction concerning Dawson (1985), DOI 10.1016/0378-3758(85)90030-8: the specific four-block construction is for odd prime powers q>5. The q=3 and q=5 cases are not direct evidence from that construction. This does not change the q=81 to q=27 projection or the characteristic 5/7/3 projection arguments described in the paper.

The finite screening and replay verify specified witnesses, arithmetic conditions and exclusion routines; they are not formal proof-assistant verification, unrestricted exhaustive literature coverage, peer review, or a global novelty certificate. Sufficiency bounds need not be optimal. The indices summarize existing mathematical results without asserting that every listed parameter is independently novel. The 54 undetermined entries are not nonexistence claims. The older DOI 10.5281/zenodo.25692357 refers to the prior archive, not this preprint supplement.
