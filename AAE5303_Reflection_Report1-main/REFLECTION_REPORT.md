# AAE5303 Robust Control Technology in Low-Altitude Aerial Vehicle — Post-Lesson Reflection Report

**Student Name:** [WU Yumeng]  
**Student ID:** [25041985G]  
**Group Number:** [ChatGPT_spokesperson 13]  
**Date:** [2026.4.17]

---

## Section 1: AI Usage Experience

I used **Cursor** as my main assistant while building the **3D reconstruction** submodule for our group project (AMtown02 sequence, **OpenSplat** with COLMAP-format inputs). Usage was **frequent but task-focused**: several times per week when editing shell presets, Python summarization scripts, and long `README` / submission documentation—not for “every line” of code, but whenever I needed to keep paths, version labels (V0–V7), and hyperparameters consistent across JSON and Markdown.

Concrete tasks included: drafting and refactoring **`run_opensplat.sh`** presets (conservative sweeps vs **aggressive HQ2**), maintaining **`baseline_report.json`** and **`submission_template.json`**, writing **`summarize_results.py`**-compatible summaries, and preparing a **server upload** pack (`images` + `sparse/0`) aligned with the course OpenSplat server demo. The **chat** feature helped most when reconciling Git history (fork vs group `origin`) and when explaining why **disk PNG count ≠ registered COLMAP cameras**. **Inline completion** was useful for repetitive path edits and for small Bash/Python fixes. I used the **terminal** mainly to verify file sizes, run the summarizer, and sanity-check COLMAP binaries (e.g., confirming **622** registered images in `images.bin`).

Frequency was **higher during documentation and integration weeks** (merging metrics into Markdown tables, aligning V6 “selected final” wording with JSON) and **lower during long GPU training**, when the bottleneck was compute time rather than typing. I did **not** use AI to “replace” reading OpenSplat or COLMAP docs; I used it to **structure** what I had already measured.

---

## Section 2: Understanding AI Limitations

A clear failure mode was **over-scoped automation**. When I asked to “sync to GitHub,” the assistant attempted to **merge the group `origin/main`**, which pulled in **VO and segmentation** changes unrelated to reconstruction, created **merge conflicts**, and briefly derailed the branch—exactly what I did *not* want. Another issue was **packaging for upload**: a first script **rsync’d the entire image folder (~7500 PNGs)** instead of only **registered** frames, inflating staging to tens of gigabytes—wasteful and dangerous on a full disk. These were not “hallucinated facts” so much as **wrong assumptions about intent and scope**.

I detected the problems via **`git status` / conflict lists**, **`du -sh` on staging**, and by comparing **file counts** (`strings` on `images.bin` vs. `find` on disk). Fixes were: **aborting the bad merge**, restricting pushes to **my fork**, rewriting the packager to copy **only COLMAP-registered filenames**, and using **Python `zipfile`** when `zip` was missing on WSL.

---

## Section 3: Engineering Validation

I validated AI-assisted changes with **project-specific checks**, not trust alone:

1. **COLMAP consistency:** Confirmed **622** registered cameras and **50 000** sparse points for the VO graph by reading **`images.bin` / `points3D.bin` headers** with a short Python struct parse—matching documented **V0–V6** assumptions.
2. **Training outputs:** Ran **`summarize_results.py`** so `RESULT_SUMMARY.md` and `reconstruction_summary.json` reflected **actual `.ply` sizes and vertex counts** on disk; cross-checked against **`baseline_report.json`**.
3. **Ablation logic:** Verified **V6 vs V7** differed only in **COLMAP project** (`colmap_from_vo_amtown02` vs `colmap_from_amtown02`), not the **HQ2 OpenSplat flag block**, by direct diff of command lines in **`run_opensplat.sh`** and docs.
4. **Hardware limits:** Observed that an aggressive **`-d 1`** trial aligned with **preload OOM / kill on WSL**, so the reproducible recipe stayed at **`-d 2`**—a result only visible by **running** the job, not by reading suggestions.

5. **Cross-run consistency:** For the VO line, I checked that **conservative** and **aggressive HQ2** runs shared the **same** `colmap_from_vo_amtown02` graph so that iteration sweeps (V0–V5) and the HQ2 final (V6) were **parameter-only** comparisons—otherwise any quality change could be wrongly attributed to OpenSplat flags.

---

## Section 4: Problem-Solving Process

A major challenge was **explaining and diagnosing a “bent” global shape in V7** compared to the VO-aligned **V6** result, despite **V7 using fewer registered cameras (292 vs 622)**. The AI could summarize “inputs differ,” but the **root cause** is engineering: **V7 swaps to a different COLMAP reconstruction** (poses + sparse geometry), which may not align as cleanly with the **VO-corrected** trajectory used for integration. I approached it by: (1) separating **hyperparameters** (same HQ2 recipe) from **inputs**; (2) comparing **camera counts and sparse point counts** documented in JSON; (3) relating qualitative warp to **weak or inconsistent global geometry / frame selection** in that COLMAP model, not to iteration count alone.

It was also easy to misread **file size and runtime**: **fewer cameras does not guarantee** a smaller `.ply` or a faster job, because the final asset is dominated by **how many Gaussians** are created and how **SH bandwidth** scales—not by camera count alone. That counter-intuitive outcome forced me to connect **optimization dynamics** (densification / pruning) to **inputs**, not only to “more views.”

AI helped draft one-sentence explanations for reports; I still had to **justify** them against our controlled variables (same OpenSplat flags, different `images.bin`).

---

## Section 5: Learning Growth

My strongest growth was in **end-to-end spatial perception**: connecting **bag extraction → COLMAP registration → OpenSplat optimization → `.ply` artifacts and metrics**. At the start, I treated “more PNGs on disk” as more training data; I now understand **training views are exactly `images.bin` entries**. I became comfortable with **WSL CUDA quirks** (library preload paths), **Git LFS / large-file rejection** on GitHub, and **documenting only lightweight summaries** while keeping multi-hundred-MB scenes local. I can read a **reconstruction table** (iterations, vertices, size) and say what actually changed between versions—something I could not do confidently before.

I also learned to treat **group integration** as a systems problem: my submodule had to remain **reproducible from text** (scripts + JSON summaries) even when multi-GB binaries could not live in Git. That constraint pushed me toward **automation** (`summarize_results.py`) instead of hand-maintained tables that drift out of date after every rerun.

---

## Section 6: Critical Reflection

AI **accelerated documentation and scaffolding** (scripts, tables, cross-links) and **hurt** when I let it **merge or copy too broadly** without restating narrow requirements. The net effect: faster iteration **if** I treated every suggestion as **hypothesis to verify**—especially for Git operations, disk-heavy copies, and “sync to whose remote.”

Next time I would: (1) state **remote name + branch + no unrelated modules** before any merge/push; (2) add **size caps** to packaging scripts up front; (3) keep a **personal checklist** (registered image list, `du`, `git diff --stat`) before trusting a “done” message.

I would also separate **“course server demo parameters”** from **“final report parameters”** earlier: small iteration jobs are great for throughput tests, but they are misleading if accidentally cited as final quality without relabeling.

---

## Section 7: Evidence (Optional)

**7.1 Example: HQ2 flags (V6) in `run_opensplat.sh` (excerpt)**  
`-n 35000 -d 2 --num-downscales 1 --resolution-schedule 1000 --sh-degree 3 --refine-every 50 --densify-grad-thresh 0.00015 -s 5000`

**7.2 Example: validation** — matching **622** registered images from `images.bin` header vs. unique filenames extracted for server packaging.

**7.3 Prompt pattern** — “Only push **my fork**; do **not** merge group `origin`” became a lesson after one over-broad merge attempt.

---

### Before You Submit

- Replace bracketed fields; paste into your **.docx** and delete template “example” paragraphs.  
- Target **800–1200 words** (this draft is about **1180** English words by `wc -w`; trim Section 7 slightly if your grader counts above 1200).  
- Submit per course **GitHub** instructions.
