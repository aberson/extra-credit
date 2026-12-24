# Extra Credit: build history

This page keeps the detailed build-status notes that used to sit at the top of the README. They are a development record with plan step and issue numbers; the README has the current plain-words status.

## Status notes as last written in the README

> **Steps 1-19, the [worksheet-first controls](plans/master_plan.md) plan, Steps 24-26 of the [math operations and activities](plans/master_plan.md) plan, master plan Steps 34 (Operation Grid), 35 (Clock Explorer), 36 (Tally Detective), 31 (session packet queue) and 33 (packet preview and print) and two iterative UAT revisions are implemented** — issues #25-#31, #35-#37, #42-#44 and #47-#48 closed (Step 20 was folded into Step 18; Steps 21-23 were skipped by the 2026-09-30 lean revision). Parents choose the worksheet type, variant, practice focus or vocabulary, and decorative Theme in a worksheet-first panel. Dry Math adds carrying and borrowing and multiplication and division fact families, and Number Bonds is a fifth worksheet. Operation Grid, the sixth, prints one addition, multiplication or powers table to fill in, its size and pre-filled cells chosen by the parent, with a completed grid as its key. Clock Explorer, the seventh, prints four on-the-hour clocks to read, and Tally Detective, the eighth, four sets of tally marks to count. A parent can add up to ten previewed worksheets, for one or several children, to a printable packet, then reorder or remove them, preview every page and print the whole packet with one print action on one paper size, Letter or A4, with each answer key at the end, after its worksheet or left out; the packet is kept only in the open page and is lost on close or reload, and printing never clears it. Profiles hold only a nickname, review date and interests. Saved files use schema version 2 with a lossless upgrade and one byte-identical backup. The final Windows check after Step 33 passed 1356 unit tests and 232 browser specs, lint/types, and log-privacy calibration. Physical-print and family-pilot acceptance remain pending. Optional Step 27 (number bond pictures, issue #38) is not built; the [printable packets](plans/master_plan.md) plan's Steps 31 (the session packet queue) and 33 (packet preview and print) are built. See [plan.md](plans/master_plan.md), the [UAT review](uat-round-2-review.md), and the [operator decisions](feature-seeds/operator-decisions.md).
> **Phase H automated Steps 39-45 complete** — issues #50-#56 closed. Random packet now offers Easier, Medium, Harder, Challenge and Expert practice from today's settings; Dry Math adds three-digit arithmetic, multi-digit multiplication and division, and division with remainders; Operation Grid adds mixed and offset headers. These are practice levels, not grade levels. 1,512 Vitest tests and 246 Playwright specs pass with 0 type errors and 0 lint violations. Phase H Steps 46-55 and the operator reviews remain pending.

## Roadmap as last written

The confirmed V1 plan contains thirteen gated implementation steps. Steps 1-13 are merged; physical-print, family-pilot, and post-push Ubuntu acceptance remain pending. The worksheet-first controls plan (Steps 14-19) is merged. The math operations plan's Steps 24-26 are merged; its optional Step 27 (number bond pictures) is not built. The printable packets plan (kept Steps 31 and 33) is retained in [the master plan](plans/master_plan.md); Step 31's session packet queue and Step 33's packet preview and print are built. Master plan Steps 34 (Operation Grid), 35 (Clock Explorer) and 36 (Tally Detective) are merged; Phase V Step 37 (try the printed first batch) and the MA-2 screen review remain pending.

1. Application and continuous-integration foundation — complete
2. Secure local-profile storage and setup — complete
3. Four worksheet vertical slices — complete
4. Reviewed line art — complete, including personalization and worksheet options
5. Printing, pagination, and accessibility - automated gates merged
6. Release verification and public-project documentation - automated gates merged
7. Physical-print, family-pilot, and live-CI acceptance checks

Later feature plans may add Mini Missions, shapes, measurement, language and science activities, further reviewed content beyond early primary practice, and optional runtime AI with a fresh privacy and security review.

## Contributing note as last written

Steps 1-19, math-activities Steps 24-26 and master plan Steps 34, 35, 36, 31 and 33 are merged (Steps 21-23 were skipped; optional Step 27 is not built). The MA-2 screen review, Step 37 and manual acceptance remain pending. Before contributing, read [plan.md](plans/master_plan.md) and choose work from the corresponding GitHub issue.
