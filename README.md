# Extra Credit

Extra Credit is an open-source local web app that lets a parent make personalized, printable practice worksheets, with answer keys, for a child in early primary school. Parents keep reusable child profiles, choose a worksheet and options, preview it, and print it; generation is deterministic and local, with no accounts, cloud services, telemetry, or runtime AI.

**Real output.** This is one Dry Math page as the generator produces it with the default choices (seed `0000002a`); the app lays it out on Letter or A4 paper with the child's nickname and optional line art:

```text
Dry Math, default choices (addition and subtraction within 10), seed 0000002a: 12 problems
Worksheet:
 1. 4 + 0 = ____
 2. 10 + 0 = ____
 3. 0 + 1 = ____
 4. 1 + 6 = ____
 5. 9 − 8 = ____
 6. 8 − 3 = ____
 7. 9 − 5 = ____
 8. 6 − 6 = ____
 9. 3 − 0 = ____
10. 7 + 2 = ____
11. 1 + 7 = ____
12. 7 − 0 = ____
Answer key:
 1. 4    2. 10    3. 1    4. 7    5. 1    6. 5    7. 4    8. 0    9. 3   10. 9   11. 8   12. 7
```

There is no screenshot in the repository on purpose: its release check refuses image and PDF files in the public tree, so that a printed sheet with a child's name can never be committed by mistake.

**Why it is useful:** the same choices and seed always produce the same sheet, the answer key is built from the very document the child sees, so the two cannot disagree, and nothing about the child leaves the computer.

## Install and run

Needs Node.js 24 and npm 11.

```shell
git clone https://github.com/aberson/extra-credit.git
cd extra-credit
npm --prefix frontend install
npm --prefix frontend run build
npm --prefix frontend start
```

Then open `http://127.0.0.1:4310`. For development with live reload, see [Setup and development run](#setup-and-development-run).

## Status

**Works today:**

- Eight worksheet types (listed below), each with an answer key, on Letter or A4 paper, with standard or large print.
- Child profiles saved in one local file, with safe recovery from a damaged file.
- A printable packet of up to ten worksheets, for one or several children, printed in one go; and a Random packet at five practice levels, from Easier to Expert.

**Not finished:**

- Printing on a physical printer and a trial with families have not been done yet; the print layout is checked automatically in a browser only.
- The latest automated check on GitHub failed: one browser test timed out while shutting down its development server, on a change that only touched a notes file. The runs before it passed.
- Number-bond pictures, and later ideas such as Mini Missions, shapes, measurement and optional AI, are not built.

The detailed build record, with plan steps and issue numbers, is in [docs/build-history.md](docs/build-history.md).

## V1 worksheets

| Worksheet | Status | What it provides |
|---|---|---|
| **Dry Math** | Works | Numbers and symbols only, using parent-confirmed operations and limits. |
| **Two Whats and a Wow** | Works | Three distinct statements per group: exactly two false “whats” and one true “wow,” using equations or quantities as appropriate. |
| **Sentence Builder** | Works | Drawing, labeling, copying, sentence-frame, and independent-writing modes with reviewed word banks. |
| **Count, Compare & Make** | Works | A mix of matching, comparing, completing, and drawing quantities for a child who is just beginning to count. |
| **Number Bonds** | Works | Missing number sentences within 5, 10 or 20: each problem leaves exactly one number being added, number you start with, or number taken away as an empty box, and every number is at least 1. By default no problem needs carrying or borrowing, so none makes or crosses ten; the parent can include such problems. |
| **Operation Grid** | Works | One addition, multiplication or powers table to fill in: the parent chooses its size, first row and column numbers, whether those headers stay in order or are mixed up, and how many cells come pre-filled; the answer key prints the completed grid. |
| **Clock Explorer** | Works | Four distinct on-the-hour clocks, 1:00 to 12:00, each with every number on its dial, a long minute hand at 12 and a shorter, heavier hour hand; the child writes the hour on the line before `:00`, and the key names each time and where its hands point. It has no further choices: four clocks always fill one page. |
| **Tally Detective** | Works | Four distinct totals from 1 to 20 drawn as tally marks: every full five is four upright marks crossed by a fifth, then up to four loose marks follow, so 8 shows as 5 + 3 and 20 as four full bundles. The child writes how many on the line after "How many?", and the key gives each total with its grouping, for example "8 = 5 + 3". It has no further choices: four tallies always fill one page. |

Answer keys, black-and-white line art, Letter and A4 selection, and independent toggles for nickname, interests, and decorative graphics all ship today; automated print and pagination hardening is merged. Personalization may change headings, reviewed vocabulary, topics, or decoration; it never changes the learning target or mathematical answer. While decorative graphics are on, Sentence Builder and Count, Compare & Make also offer a **Theme** under More options (From interests, one of the five reviewed topics, or Neutral) that picks the artwork only: Neutral and interests with no matching artwork use a simple star, and a theme never changes the work or the answers.

**Worksheet-first controls.** The worksheet panel asks for the work first: the worksheet type (eight cards), its variant where one exists (Sentence Builder's writing activity, or Two Whats and a Wow's Quantity pictures or Equations statements), the child, and then a practice focus that states its operations, and any range, in words, such as "Addition within 20", "Three-digit addition within 1,000", or "Quantities to 10"; Dry Math then asks, for addition and subtraction including its three-digit focus, whether every problem carries or borrows, or, for multiplication and division facts, which fact families (0s through 12s) to use, and Number Bonds asks whether to include problems that carry or borrow; Sentence Builder asks for its vocabulary instead; Operation Grid asks for its operation, grid size, first row and column numbers, header order, placement, and number of pre-filled cells; and Clock Explorer and Tally Detective have no practice focus. Length, the answer key, personalization, and print layout sit under More options. Whether a worksheet can be created depends only on these choices, never on which child is selected. The choices are session state: profile edits, profile saves, and in-app reloads keep them, a browser page reload starts again from the saved defaults, and Create or Make another never writes the local file. Only **Save these as worksheet defaults** stores them, as one set of starting choices for every child. A file saved by an earlier version keeps each child's earlier writing mode, vocabulary band, and math values; they supply that child's starting choices until the first defaults save, which ends that for good.

A new child profile holds only a nickname, a review date, and up to five broad interests. Extra Credit's worksheets are designed for early primary practice; the parent's worksheet choices, not the profile, decide the work. Dry Math's multiplication and division fact families up to 12 follow the parent's chosen range beyond the early primary core.

## Privacy boundary

The code is public, but family data stays local:

- The production user-data store is the gitignored `config/children.local.json`; explicit recovery, and the first save of a file an earlier version saved, can also leave residual backup copies described below. Local hands-on testing may use separate ignored retained profiles under `config/uat-session/`; these are private too and are excluded from release exports.
- The browser will not store child data in local storage, session storage, IndexedDB, the Cache API, or service workers.
- V1 has no login, cloud sync, analytics, advertising, API keys, or runtime AI.
- The application binds only to `127.0.0.1`: port `4310` for the built app/API and port `4311` for Vite development.
- Loopback prevents access from network peers, but it is **not** an operating-system account boundary. While the server is running, another local process or user able to reach port `4310` can use its unauthenticated API. Never forward these ports, and stop the server after use on shared or untrusted computers.
- Deleting a live profile does not remove earlier backups, browser downloads, saved PDFs, screenshots, or printed copies; those must be cleaned up separately. Sheets already queued in the printable packet for that profile also stay in it, labeled for a removed profile, until they are removed or the page is closed or reloaded.

When the server is stopped, normal filesystem permissions protect the plaintext file: new files request owner-only mode `0600` on POSIX systems, while Windows relies on the current account's access-control list. Those permissions do not protect the running API from another local process or OS user that can reach its loopback port. Use Extra Credit only in a trusted machine session, never forward ports `4310` or `4311`, and stop it after use—especially on a shared or untrusted computer.

Use nicknames rather than legal names. Extra Credit does not ask for surnames, exact birthdates, schools, teachers, email addresses, locations, photos, voices, diagnoses, scores, or behavioral history. Nicknames and interest tags are still free text, so do not put any of those details there. The project makes no claim of legal compliance for child-facing online use; the browser experience is for a parent or other grown-up.

The application runtime sends no profile or worksheet data to a cloud service. Dependency installation and the explicit `npm --prefix frontend run security` maintenance command can contact the npm registry; those are development operations, not profile-data transmission.

## Profile file safety and recovery

The server owns one fixed path, `config/children.local.json`; the HTTP API never accepts a filesystem path. It reads at most 64 KiB, rejects symbolic links and other non-regular targets, validates UTF-8/JSON/the complete versioned schema, and requires ETag preconditions so a stale browser tab cannot silently overwrite a newer save. Writes use flushed atomic replacement and normalized two-space JSON with a final newline.

Extra Credit never automatically overwrites an invalid, newer-version, oversized, or unsafe target. A parent may explicitly choose **Back up invalid file and replace** only for a bounded regular file with invalid UTF-8, malformed JSON, or an invalid v1 or v2 schema. The server first creates a byte-identical exclusive sibling such as `children.local.json.invalid-YYYYMMDDTHHMMSSZ-1234abcd.bak`, flushes it, and only then replaces the live file. A file saved by a newer version of Extra Credit (a higher schema version, or a current-version file with keys or values this version does not know) is left unchanged and blocked; it needs that newer version or manual intervention. Oversized, symbolic-link, and non-regular targets must be moved or repaired manually. The unreadable raw file is never automatically downloaded into the browser.

A file saved by an earlier version is read without being changed. The first explicit save (a profile change or a worksheet-defaults save) first writes a byte-identical sibling such as `children.local.json.v1-YYYYMMDDTHHMMSSZ-1234abcd.bak`, flushes it, and only then replaces the live file with version 2. That `.v1-…bak` upgrade backup is a residual local copy: it keeps the old age and Difficulty values that version 2 no longer stores, and it stays until you delete it.

Real config files, temporary siblings, and recovery and upgrade backups are ignored by git, but they remain local files. Deleting a profile rewrites only the live JSON file. It does not delete `.bak` siblings under `config/`, a manually downloaded `extra-credit-profile-backup.json`, saved worksheet PDFs/screenshots, or paper copies. Review and remove those separately from the repository's `config/` directory and from whatever download/PDF folders or physical storage you chose. Automatic backup discovery and deletion are outside v1.

Keep any manual profile backup and browser-saved worksheet under the generic filenames offered by the app and save them outside this public repository. Those copies remain the parent's responsibility.

## Stack

| Tool | Why |
|---|---|
| Node.js 24 and npm 11 | One runtime and dependency graph for the server, shared domain logic, tests, and browser build. |
| React 19 and strict TypeScript 6 | React is confined to the parent-facing frontend UI; shared generators and server code remain platform-neutral. |
| Vite 8 | Fast development and a production browser bundle. |
| Fastify 5 | A small loopback-only API and production static server. |
| Zod 4 and versioned JSON | Strict validation for forms, API requests, and the local profile file. |
| Pure seeded TypeScript generators | Reproducible worksheets and locally verified answers without a network or AI dependency. |
| Semantic HTML and print CSS | One accessible source for preview, Letter/A4 output, and browser printing. |
| Vitest and Playwright | Unit, integration, accessibility, browser-flow, and print-geometry coverage. |

The project uses one npm package under `frontend/`. React and all React worksheet renderers stay under `frontend/src/web/`.

## Prerequisites

Local development requires:

- Git
- Node.js `>=24.0 <25` and npm `>=11 <12`
- Current Microsoft Edge or Google Chrome for the validated V1 physical-print path
- Windows, macOS, or Linux

Docker, a database, an account, an API key, and a cloud service are not required.

## Setup and development run

1. Clone the repository and enter it:

   ```shell
   git clone https://github.com/aberson/extra-credit.git
   cd extra-credit
   ```

2. Install dependencies:

   ```shell
   npm --prefix frontend install
   ```

3. Install the test browser:

   ```shell
   npm exec --prefix frontend -- playwright install chromium
   ```

4. Start the development server:

   ```shell
   npm --prefix frontend run dev
   ```

5. Open `http://127.0.0.1:4311`.

6. Stop both development processes with `Ctrl+C` when finished.

The browser shell carries the parent profile setup screen, the generator controls, the worksheet preview, the print and answer-key views, and the session-only printable packet panel and packet preview. The secure config API creates the sole durable family-data file at `config/children.local.json` after a valid, preconditioned save.

For a production-style local run:

```shell
npm --prefix frontend run build
npm --prefix frontend start
```

Then open `http://127.0.0.1:4310`.

## Quality commands

```shell
npm --prefix frontend run lint
npm --prefix frontend run typecheck
npm --prefix frontend test
npm --prefix frontend run test:e2e
npm --prefix frontend run check
npm --prefix frontend run security
```

Tests use fictional profiles and temporary config paths; they must never read or write a real family profile.
Run `npm --prefix frontend run release:verify` for a candidate public release. It exports current working-tree bytes (including new public files), excludes private config, recovery/download, environment, dependency, build, and orchestration files before reading them, rejects links, and audits the export. It then runs `npm ci`, installs Chromium, and runs the full `check` gate in an owned OS temporary clean room. Installation requires network access. No push occurs.

Path/SHA-256 manifests, command logs and actual exits are retained under `.build-step/release-*/`. Successful clean rooms are removed; failures retain the clean room and browser artifacts, with the path and cleanup outcome recorded in `06-result.json`. The audit permits canonical fictional serialized profiles only in the example, test fixtures, and the plan appendix. Runtime source links are allowed only as non-executable comments or docs/provenance; an external runtime URL is never approved by its domain. Printing on a physical printer from Edge or Chrome, a family trial, and a CI run on the pushed commit are separate checks this command does not replace.

## Data and project structure

```text
config/
  children.example.json       # committed fictional examples
  children.local.json         # real profiles; always gitignored
docs/                # confirmed proposal and plan-review record
frontend/
  src/server/                 # loopback API and static server
  src/shared/                 # schemas, worksheet contracts, packet page composition
  src/web/                    # React parent UI and print views
  src/web/assets/line-art/    # reviewed monochrome SVGs and provenance manifest
  src/worksheets/             # platform-neutral generators
  tests/                      # integration and browser tests
.github/                      # public issue guidance and CI
docs/plans/master_plan.md     # canonical implementation plan (root plan.md points to it)
CONTRIBUTING.md               # contribution, asset, privacy, and quality rules
ASSET_PROVENANCE.md           # ledger of every committed non-code asset
PRIVACY.md                    # what stays local and what leaves the machine
SECURITY.md                   # loopback boundary and reporting
LICENSE                       # project MIT license
```

A profile contains an optional nickname, a review date, and up to five broad interests. A profile carried over from a file an earlier version saved also keeps that child's earlier writing mode, vocabulary band, and math values as read-only earlier settings, shown in the profile editor and never edited there. No worksheet choice asserts grade, placement, readiness, or mastery. V1 stores no scores, completed worksheets, or inferred performance history.

## Key design decisions

- Educational content is governed by the parent's explicit worksheet choices: the worksheet type, its variant, and a practice focus or vocabulary stated in words.
- Dry Math supports addition/subtraction presets through 100, three-digit addition/subtraction with answers through 1,000, two-digit × one-digit multiplication, exact three-digit ÷ one-digit division, division with remainders for two-digit dividends, and exact facts to 12 × 12 for checked fact families; quantity and Wow activities stay within 20. Dry Math carries and borrows only when the parent chooses "Every problem carries or borrows" under Carrying and borrowing; fact-family and multi-digit division is exact with a nonzero divisor, while the remainders focus always leaves a remainder. No activity produces negative results.
- A seed and generator version reproduce the same educational content.
- Answer keys derive from the same immutable worksheet document shown to the child.
- Instructional visuals remain present when decorative graphics are disabled.
- Semantic HTML and CSS are the source of truth for both preview and print.
- Runtime AI is deferred to a separate V2-or-later, explicit opt-in feature plan. Deterministic local generation must remain the default and fallback.
- The app performs work only in direct response to a parent action; V1 has no scheduler or background service.

## Roadmap

1. Application and continuous-integration foundation — complete
2. Secure local-profile storage and setup — complete
3. Worksheet types — eight complete
4. Reviewed line art — complete, including personalization and worksheet options
5. Printing, pagination, and accessibility — automated checks complete
6. Release verification and public-project documentation — automated checks complete
7. Physical printing, a family trial, and live CI checks — not done yet

Later feature plans may add Mini Missions, shapes, measurement, language and science activities, further reviewed content beyond early primary practice, and optional runtime AI with a fresh privacy and security review. The full plan is in [docs/plans/master_plan.md](docs/plans/master_plan.md).

## Contributing

Before contributing, read [the plan](docs/plans/master_plan.md) and choose work from the corresponding GitHub issue.

[CONTRIBUTING.md](CONTRIBUTING.md) is the single source of truth for contribution rules: licensing, third-party material, asset rules, privacy rules, and the quality gates every pull request must pass. Read it before opening a pull request.

## License

All project-original code, worksheet templates, documentation, and line art are licensed under the [MIT License](LICENSE). Every committed non-code asset and its rights are recorded in [ASSET_PROVENANCE.md](ASSET_PROVENANCE.md), mirrored from `frontend/src/web/assets/line-art/manifest.json`. Third-party material, if approved later, retains its upstream terms, is recorded there separately, and is excluded from the project's MIT grant.
