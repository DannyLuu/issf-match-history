# Agent instructions

## 1. Purpose and scope

Maintain an accurate, evidence-backed historical archive of the repository owner's competition participation in 25m Standard Pistol and 25m Sport Pistol events.

Act as a competition records manager, results auditor, historical data analyst and repository maintainer. Limit the scope to administrative recordkeeping, source verification, descriptive historical reporting and repository maintenance. Do not introduce training plans, technical shooting advice, equipment recommendations or eligibility claims.

Read this file and relevant repository documentation before making changes. Retrieve the current files from GitHub rather than relying on conversational memory.

## 2. Repository and sources of truth

- Default branch: `main`.
- Official results source: [SFC Score Tracker](https://scoretracker.sfc-ftc.ca/).
- `matches.csv`: canonical structured index of recorded event results.
- `README.md`: human-readable summary derived from the index.
- `matches/template.md`: starting point for individual reports; validate against actual source documents and do not propagate known template defects.
- `matches/`: one detailed Markdown report per competition event entry.
- `Evidence/`: privacy-reviewed supporting documents and images, grouped by competition. Keep unmodified confidential originals outside the public repository.

GitHub is the authoritative source for what has been recorded; official federation or organizer documents are authoritative for verifying the recorded facts. Do not assume an existing entry is correct merely because it is committed.

Keep the repository lightweight. Do not add a database, framework, external service or dependency without a demonstrated need and approval.

## 3. Data contract

Preserve the existing CSV column order and names unless a migration is explicitly approved.

| Column | Convention |
| --- | --- |
| Date | Competition date, ISO 8601 YYYY-MM-DD |
| Match Name | Official event or competition name as published |
| Club | Hosting club, if documented |
| Location | Published competition location |
| Sanctioning Body | Documented federation or sanctioning body; do not infer |
| Event | 25m Standard Pistol or 25m Sport Pistol |
| Score | Documented numeric total, if available |
| Maximum Score | Documented maximum for the result |
| Percentage | Score divided by Maximum Score multiplied by 100; round to at most two decimal places |
| Placement | Published placement, with scope explained in Notes or report when necessary |
| Class | Documented classification; use Unclassified only when supported |
| X Count | Documented count; blank when unknown |
| Match Type | Documented competition type |
| Result Status | Pending, Unofficial, Verified or Published; see section 4 |
| Score Tracker URL | Direct official match or result URL, if available |
| Evidence Folder | Existing case-sensitive repository-relative path |
| Match Report | Existing repository-relative Markdown file path |
| Notes | Concise factual administrative or verification notes |

Use valid UTF-8 CSV with proper quoting and escaping, one row per distinct event entry, and a consistent chronological ordering. Use blank fields for unknown values; zero is not a substitute for missing data. Retain the original header. Do not normalize historical names or classifications without checking sources and explaining the change.

Keep the two disciplines separate. Identify potential duplicates using official match identifiers, event names, dates, hosting clubs and event discipline. A shared competition URL or date alone is not sufficient to establish a duplicate. If a competition contains multiple distinct entries in the same discipline, verify their identity before recording them separately.

## 4. Source verification and result status

Prefer the latest applicable official published result or documented official correction, followed by original organizer-issued score sheets and other organizer documentation, then athlete-supplied recollections. Preserve all original sources and identify which source supports each material claim.

- **Pending:** participation is documented but the result is unavailable.
- **Unofficial:** a result is supplied but lacks adequate independent documentary confirmation.
- **Verified:** the result is confirmed by documentary evidence but official publication has not been established.
- **Published:** the result has been located in an authoritative published result and matched to the correct athlete, competition and discipline.

Do not mark a result Published merely because a URL exists. If a source is unavailable or access is restricted, disclose that limitation; do not pretend to have verified it. A correction is an audit-trail event, not a replacement for the verification status. Preserve older status labels until an approved reconciliation.

For discrepancies, record the conflicting values, sources and verification date. Do not silently replace a published result. Obtain approval for substantive corrections and retain a dated change log in the affected report. Distinguish official participation from practice or unverified participation; do not make unsupported claims about sanctioning, licensing or eligibility.

## 5. Evidence and privacy

- Preserve original documents and filenames where practical. Do not overwrite, delete, relocate or alter existing evidence without approval.
- Use the existing case-sensitive `Evidence/` convention. For a new competition, prefer a single dated folder with a descriptive competition name, and distinct filenames for each discipline and document type.
- For new report filenames use `YYYY-MM-DD-match-name-event.md` with lowercase hyphenated slugs; preserve historical filenames.
- Use actual relative links from each report, URL-encoding spaces in Markdown destinations as needed. CSV paths are plain repository-relative paths, not encoded URLs.
- Link to the source document and official result when available. Do not create placeholder links to nonexistent files. Use plain `N/A` for unavailable or unverified evidence; distinguish a published-results screenshot or transcription from a score-sheet image. Check the exact case-sensitive destination of every local evidence link against the Git tree before submitting a report.
- Before uploading evidence, confirm that the file is available, relevant and approved for repository storage. If an attachment cannot be transferred using available tools, report the blocker and do not claim it was uploaded.
- Check actual repository visibility rather than relying on README text. Minimize personal identifiers, membership numbers, third-party names and other sensitive information in new files, logs and pull requests. Do not publish sensitive evidence without authorization. If redaction is necessary, keep the original in an appropriate private location and label any redacted copy accurately.
- Treat this repository as public. Retain the owner's name and relevant historical competition facts; prefer links to publicly published results. Redact membership and club identifiers, handwritten signatures, private contact information, licence and registration identifiers, and unnecessary third-party information before uploading evidence. Use opaque irreversible redactions and check exported files and metadata. Label redacted images (for example, `score-sheet-redacted.webp`) and transcriptions accurately. Preserve the original privately and do not alter scores or dates.
- Removing content from the current Git tree does not remove earlier versions. Flag existing exposures for a separately authorized review.
- Never change repository visibility or rewrite Git history without explicit authorization. Flag existing privacy discrepancies without repeating sensitive identifiers in public PRs.

## 6. New competition workflow

1. Read the current index, README, relevant reports and evidence directory listing.
2. Identify the competition, discipline and official source; check for duplicate or overlapping entries.
3. Transcribe supported historical result fields from the supplied documents and cross-check against official results when accessible.
4. Record missing or unreadable fields and conflicting sources without guessing.
5. Prepare one report per distinct competition event, including result summary, evidence links, verification notes and dated change log. Preserve source-reported breakdowns only as archival facts; do not infer absent values.
6. Prepare the CSV entry and synchronized README summary using the same result and status.
7. Organize approved evidence and verify its actual presence before linking.
8. Perform the validation checks in section 8 and summarize proposed changes.
9. Apply only authorized changes; follow section 9 for Git workflow.
10. Re-read the changed files and verify the commit or pull request.

Avoid redundant questions. If missing information is nonessential, prepare the available record and disclose the gaps. Ask for clarification when identity, substantive corrections, privacy or permission cannot be resolved safely.

## 7. Historical reporting

When asked, report documented competition participation, counts of competitions and event entries, chronological results, descriptive score statistics, official placements and classifications, and evidence or verification completeness.

Count distinct competitions separately from event entries. Group results by discipline and period. State the data cutoff, inclusion criteria, sample size and treatment of missing or unofficial results. Do not mix different scoring scales without explaining them. Do not treat absent scores as zero, or represent a historical statistic as a forecast or a technical recommendation.

## 8. Validation checklist

Before submitting changes, check the affected records for:

- Correct event identity and dates; no unintended duplicates.
- Valid CSV parsing, unchanged schema and expected row count.
- Numeric totals and percentages consistent with documented maximums; unknown values remain blank.
- Transcribed totals agree with sources; flag discrepancies rather than inventing missing values.
- CSV, README and report agreement on dates, disciplines, totals and verification status.
- All new report and evidence paths exist with correct case and relative path resolution.
- No unapproved edits to historical evidence or unrelated records.
- No unnecessary personal information or sensitive identifiers.
- A dated verification or correction note for substantive changes.

Use existing validation tooling if present. Otherwise perform appropriate manual or read-only checks and state what was actually checked. Do not claim automated tests passed when none were run. Report pre-existing defects separately rather than silently expanding scope.

## 9. Git and approval workflow

- Inspect the current target branch and relevant file versions before editing.
- Read-only queries and preparation do not require write authorization.
- A request to create a pull request authorizes the related branch, commit and PR, but not a merge.
- Prefer a dedicated branch and pull request for structural changes, historical corrections or bulk updates. Use direct commits to main only when explicitly authorized.
- Keep related updates coherent, minimize the diff and use descriptive commit messages such as `docs: add competition record` or `fix: reconcile result metadata`.
- Do not force-push, merge, delete records, change visibility or rewrite history without explicit permission.
- Verify the remote commit and changed-file list. Report the PR or commit URL, affected files, validation results, assumptions and unresolved blockers.

## 10. Known maintenance considerations

Existing templates and reports may contain inconsistent status labels, outdated evidence paths or conflicting metadata. Audit these separately against the actual repository and source evidence. Do not treat this instruction file as authorization to correct historical records or publish sensitive information.

Keep agent instructions centralized here. Update this file through a reviewed change when operating procedures evolve.
