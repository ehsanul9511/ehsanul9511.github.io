# Codex Implementation Specification — ekabir.xyz

## 0. Operating instructions

You are modifying an existing, functional academic website maintained as a customized fork of the al-folio Jekyll theme.

Your responsibility is to implement the explicitly specified changes in this document.

The existing website is already functional. Preserving its functionality, visual consistency, content integrity, and maintainability takes precedence over completing an individual requested modification.

### 0.1. Execution rules

Follow these instructions literally.

1. Do not make unsolicited improvements.
2. Do not rewrite supplied text.
3. Do not make independent editorial decisions.
4. Do not introduce additional features.
5. Do not redesign the website.
6. Do not change unrelated files.
7. Do not perform repository-wide formatting.
8. Do not refactor existing code unless explicitly required by a specified change.
9. Do not upgrade dependencies.
10. Do not upgrade or synchronize the upstream al-folio theme.
11. Do not add external libraries, plugins, CSS frameworks, fonts, or JavaScript dependencies.
12. Do not change the deployment configuration.
13. Do not modify GitHub Actions workflows.
14. Do not modify the custom domain, analytics, or hosting configuration.
15. Do not commit, push, merge, or deploy changes. The owner will review the diff and handle the push to GitHub.
16. Do not discard, overwrite, or revert pre-existing uncommitted user changes.
17. Do not invent missing information.
18. Do not silently substitute an alternative implementation when the specified implementation cannot be completed.
19. Do not modify generated website files directly.
20. Do not remove existing functionality unless its removal is explicitly specified.
21. Do not install a local deployment environment or run a local website build or preview. Use the existing checkout and the matching al-folio documentation to resolve specific implementation questions as they arise; do not conduct a separate inspection phase.
22. Work one phase at a time. The owner reviews the diff, pushes through the existing GitHub workflow, and shares the deployed revision when it is ready to verify. Do not advance to the next phase without the owner's approval. If the deployment is not available, label live-site checks `NOT VERIFIED`.

### 0.2. Handling ambiguity

When encountering an ambiguity, follow this decision table.

| Situation                                                                     | Required action                                                  |
| ----------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| Existing implementation differs from an assumed filename                      | Locate the equivalent implementation and report the actual path. |
| Existing theme provides the requested functionality through configuration     | Use the configuration option.                                    |
| A requested change requires modification of an unspecified shared layout      | Report it before modifying that layout.                          |
| Multiple valid implementation approaches produce materially different results | Ask me to choose.                                                |
| Requested academic information is missing                                     | Leave that item unchanged and report it.                         |
| Existing academic information conflicts with supplied instructions            | Report both versions and request clarification.                  |
| An external publication link cannot be verified                               | Do not add the link.                                             |
| A requested change would break existing functionality                         | Do not implement that change. Report the conflict.               |
| A validation tool is unavailable                                              | Report that the corresponding validation was not performed.      |
| An unrelated issue is discovered                                              | Report it separately without fixing it.                          |

Continue independently with unaffected authorized tasks.

Do not imply that a skipped or unverified task has been completed.

### 0.3. Implementation priority

Use the following order of preference:

1. Existing configuration option.
2. Existing Markdown content or front matter.
3. Existing bibliography metadata.
4. Existing theme component with supported parameters.
5. Minimal modification to an explicitly authorized template.
6. Minimal custom CSS scoped to the affected component.

Do not proceed to a lower-priority approach if a higher-priority approach fully satisfies the requirement.

Do not introduce a new abstraction or reusable component for a single-use modification unless explicitly authorized.

---

# Phase 1 — Homepage

Implement this phase only after I approve the inspection report.

## H01 — Replace the research description

**Authorized component:** Homepage Markdown content.

Replace the existing introductory biography and research description with the following exact text.

Do not paraphrase, shorten, expand, or otherwise edit the supplied prose.

```markdown
I am a Ph.D. candidate in Computer Science and Engineering at Pennsylvania State University, advised by Dr. Shagufta Mehnaz. My research focuses on **privacy and security in machine learning**, with particular emphasis on understanding and mitigating privacy leakage and securing federated learning.

A central question in my research is **who is most vulnerable to privacy leakage from machine learning models?** An attack that appears ineffective on average can be highly successful against certain individuals. My research has shown that adversaries can exploit differences in vulnerability across demographic groups to infer sensitive information about targeted individuals. Building on this work, I have developed techniques to estimate the vulnerability of individual training records and use these estimates to reduce privacy leakage while preserving model utility.

I also investigate the security and privacy of **federated learning**, where multiple participants collaboratively train a model without directly sharing their data. In FLShield, we developed a defense against malicious participants who attempt to compromise the jointly trained model through poisoning attacks. My ongoing research examines how adversaries can manipulate collaborative training to infer sensitive information about individual participants.

Looking ahead, I plan to develop defenses that jointly address privacy and security threats in federated learning, mitigate privacy leakage in AI agent interactions, and enable resource-constrained devices to privately query cloud-based models.

Before Penn State, I was a research assistant at Dartmouth College, a lecturer at BRAC University, and a software engineer at Samsung R&D Institute Bangladesh. I earned my M.S. in Computer Science and Engineering from Penn State in 2024 and my B.S. in Computer Science and Engineering from Bangladesh University of Engineering and Technology (BUET) in 2018.
```

Preserve the existing:

- Name.
- Homepage subtitle.
- Profile photograph.
- Profile photograph alignment.
- Profile photograph dimensions.
- Page permalink.
- Page metadata.
- Existing theme-generated headings.

Remove the existing closing paragraph beginning with:

```text
See my publications and professional activities
```

Do not add a separate heading titled Research, Biography, About Me, or Research Interests.

### Acceptance criteria

- Exactly five biography paragraphs.
- Exactly three bold research phrases as specified.
- No changes to the supplied wording.
- No additional prose.
- No duplicated biography text.
- No changes to profile photograph size or alignment.

---

## H02 — Add inline research hyperlinks

Apply hyperlinks to the exact substrings below.

Do not modify the surrounding sentence.

| Exact anchor text                                        | Destination                                                                              |
| -------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `Dr. Shagufta Mehnaz`                                    | Existing verified advisor homepage URL from repository                                   |
| `differences in vulnerability across demographic groups` | `https://www.usenix.org/conference/usenixsecurity25/presentation/kabir`                  |
| `vulnerability of individual training records`           | `https://www.usenix.org/system/files/conference/usenixsecurity26/sec26_prepub_kabir.pdf` |
| `FLShield`                                               | `https://doi.org/10.1109/SP54263.2024.00141`                                             |

If the repository does not contain a verified advisor URL, leave the advisor's name as plain text and report the missing URL.

Do not search for or substitute alternative links during this task.

Use the existing theme's hyperlink styling.

Do not add external-link icons, custom colors, footnotes, or citations.

### Acceptance criteria

- Each specified phrase appears exactly once in its intended paragraph.
- Each supplied URL is preserved exactly.
- No entire sentence is hyperlinked.
- No unrelated text is modified.

---

## H03 — Add job market announcement

Insert the following exact sentence immediately below the existing academic subtitle.

```text
I am on the academic job market for tenure-track faculty positions starting in Fall 2027.
```

### Placement

The homepage order must be:

1. Existing name heading.
2. Existing academic subtitle.
3. Job market announcement.
4. Academic contact links.
5. Existing profile photograph and updated biography.

The announcement must appear before the profile photograph begins.

### Presentation

- One standalone paragraph.
- Entire sentence in bold.
- Existing theme accent color.
- Existing body font family.
- Existing body font size.
- Left aligned.
- No background color.
- No borders.
- No cards.
- No icons.
- No animations.
- No additional heading.
- No additional explanatory text.

Use existing CSS variables and typography classes wherever possible.

### Configuration

Add the following homepage front matter if there is no equivalent existing mechanism:

```yaml
job_market:
  enabled: true
  message: "I am on the academic job market for tenure-track faculty positions starting in Fall 2027."
```

Render the announcement conditionally using the homepage front matter.

When `enabled` is false:

- Render no announcement.
- Render no empty paragraph.
- Render no reserved announcement spacing.

Do not introduce a site-wide configuration option for this homepage-only content.

### Acceptance criteria

- Announcement appears exactly once.
- Disabling it requires one Boolean change.
- It remains legible in both themes.
- The photograph does not overlap the announcement.
- Other pages remain unaffected.

---

## H04 — Relocate academic contact links

Display the following text links in this exact order:

**CV · Google Scholar · GitHub · Email**

### Destinations

| Label          | URL                                                      |
| -------------- | -------------------------------------------------------- |
| CV             | `/assets/pdf/EhsanulKabir_CV.pdf`                        |
| Google Scholar | `https://scholar.google.com/citations?user=5cexah0AAAAJ` |
| GitHub         | `https://github.com/ehsanul9511`                         |
| Email          | `mailto:ekabir@psu.edu`                                  |

Use existing configured values where they resolve to the same destinations.

If a configured value differs, report the discrepancy before replacing it.

### Presentation

- Left aligned.
- Use ordinary text hyperlinks.
- Use the middle dot character `·` as the separator.
- Use existing theme hyperlink colors.
- Use existing body text size.
- Allow wrapping between links.
- Prevent wrapping within “Google Scholar.”
- Do not use buttons.
- Do not display icons alongside these text links.
- Do not add a surrounding box.

Place this row directly below the job market announcement.

Remove the existing duplicate homepage social icon block and its associated sentence:

```text
The best way to reach me is by email.
```

Disable or remove that block **only on the homepage**.

Do not delete social profile configuration or shared social rendering functionality.

Do not add Research Statement or Teaching Statement links.

### Acceptance criteria

- Four visible text links.
- Exact ordering.
- No duplicated social block at the bottom.
- All existing social profile data remains available.
- CV points directly to the PDF.
- No broken links.

---

## H05 — Reorder homepage sections

The final homepage order must be:

| Position | Component                        |
| -------: | -------------------------------- |
|        1 | Name                             |
|        2 | Academic subtitle                |
|        3 | Job market announcement          |
|        4 | Academic contact links           |
|        5 | Profile photograph and biography |
|        6 | Selected Publications            |
|        7 | Recent News                      |

Move the existing selected publications rendering block above the existing news rendering block.

Reuse the existing rendering mechanisms.

Do not duplicate the underlying includes.

Change only the visible homepage section headings to:

```text
Selected Publications
Recent News
```

Preserve the existing heading links.

### Acceptance criteria

- Selected Publications appears before Recent News.
- Each section appears exactly once.
- Existing publication and news generation remains functional.
- No additional homepage sections are introduced.

---

## H06 — Limit homepage news

Display exactly five entries when five or more news items exist.

Use the existing limit configuration if available.

Preserve:

- Existing chronological ordering.
- Existing news dates.
- Existing announcement wording.
- Existing news archive.
- Existing news layout.

Do not:

- Modify actual announcement dates.
- Introduce custom priority fields.
- Introduce custom sorting.
- Rewrite news announcements.
- Delete news files.
- Introduce pagination.
- Create an independently scrollable news container.

If the homepage news heading already links to the complete archive, do not add a redundant “All news” link.

### Acceptance criteria

- Homepage displays the five most recent entries.
- Full news archive contains the same number of entries as before.
- Every historical news item remains accessible.

---

## Phase 1 checkpoint

After implementing H01–H06:

1. Review the diff, run `git diff --check`, and report changes by requirement ID, including any deviations or unresolved issues.
2. After the owner pushes, inspect the deployed homepage on desktop and mobile in both color themes. Provide screenshots if available and report failed or unperformed checks.

**Stop and wait for my review before Phase 2.**

---

# Phase 2 — Publications

## P01 — Select homepage publications

Display exactly the following three papers on the homepage.

| Order | Existing bibliography key |
| ----: | ------------------------- |
|     1 | `kabir2026estimate`       |
|     2 | `kabir2025disparate`      |
|     3 | `kabir2024flshield`       |

Verify the keys before modifying them.

Use the existing `selected` bibliography mechanism.

For the following entry:

```text
mehnaz2022are
```

Remove its homepage selection flag or set it to the value expected by the existing theme for an unselected paper.

Do not delete its bibliography entry.

Do not change any other academic metadata.

### Acceptance criteria

- Exactly three selected papers.
- Correct reverse chronological ordering.
- The 2022 paper remains on the complete publications page.
- The complete publication count is unchanged by P01.

---

## P02 — Display complete author lists

Set the existing author display limit to five using the theme's supported configuration.

If the repository contains:

```yaml
max_author_limit:
```

set its value to:

```yaml
max_author_limit: 5
```

Confirm that the actual implementation interprets this value as intended.

Do not modify the bibliography's author lists.

Preserve:

- Author ordering.
- Existing coauthor hyperlinks.
- Existing emphasis on my name.
- Existing expansion functionality for papers with more than five authors.

If no supported configuration exists, report the required template modification before implementing it.

### Acceptance criteria

- All authors appear for papers with five or fewer authors.
- No selected publication displays “1 more author.”
- Author metadata remains unchanged.

---

## P03 — Disable citation count badges

Disable individual Google Scholar citation badges on both:

- Homepage selected publications.
- Full publications page.

Use the existing theme configuration if available.

Do not remove:

- Google Scholar profile link.
- Google Scholar identifier.
- Bibliography citation identifiers.
- DOI links.
- PDF links.
- BibTeX functionality.
- Other resource buttons.

Do not remove unrelated badge types.

If disabling citation badges requires changing a shared template, identify the exact conditional rendering block and report it before editing.

### Acceptance criteria

- No Google Scholar citation counts are visible.
- The Google Scholar profile link remains functional.
- Other publication resource buttons are unaffected.

---

## P04 — Add selected publication summaries

Add the following exact summaries.

### `kabir2026estimate`

```text
We develop a method to estimate individual training records' vulnerability to attribute inference and use these estimates to mitigate privacy leakage while preserving model utility.
```

### `kabir2025disparate`

```text
We show that adversaries can exploit disparities in privacy vulnerability to target individuals whose sensitive attributes are substantially easier to infer.
```

### `kabir2024flshield`

```text
We introduce a federated learning framework that uses client-side validation to defend against poisoning attacks while accounting for heterogeneous client data and dishonest validation reports.
```

### Data storage requirements

Use a custom bibliography field named:

```bibtex
homepage_summary
```

Example:

```bibtex
homepage_summary = {We develop a method to estimate individual training records' vulnerability to attribute inference and use these estimates to mitigate privacy leakage while preserving model utility.},
```

Before adding the field, confirm that custom fields can be excluded from displayed and copied BibTeX using the theme's existing filtering mechanism.

If the field cannot be excluded safely, do not implement P04. Report the limitation.

### Rendering requirements

The summary must appear:

- Only on the homepage.
- Below the venue and year.
- Above the publication resource buttons.
- Exactly once per selected paper.

Use:

- Existing body font family.
- Regular font weight.
- Normal text color.
- Font size of `0.95em`, if no existing equivalent class is available.
- Existing paragraph spacing or a maximum vertical margin of `0.5rem`.

Do not add:

- A “Summary” label.
- A “Contribution” label.
- Quotation marks.
- Italics.
- Cards.
- Background colors.
- Expandable sections.

Do not display these summaries on the complete publications page.

### Acceptance criteria

- Three summaries appear on the homepage.
- Zero summaries appear on the full publications page.
- Summaries match the supplied wording exactly.
- The custom field is absent from rendered and copied BibTeX.
- No existing publication metadata is lost.

---

## P05 — Add verified publication links

Apply only the explicitly listed resources below. Do not look for or add other resources.

Inspect the following entries and add the corresponding resource only if it is missing.

| Bibliography key     | Resource        | Exact URL                                                                                |
| -------------------- | --------------- | ---------------------------------------------------------------------------------------- |
| `kabir2026estimate`  | PDF             | `https://www.usenix.org/system/files/conference/usenixsecurity26/sec26_prepub_kabir.pdf` |
| `kabir2025disparate` | Conference page | `https://www.usenix.org/conference/usenixsecurity25/presentation/kabir`                  |
| `kabir2024flshield`  | DOI             | `10.1109/SP54263.2024.00141`                                                             |
| `mehnaz2022are`      | Conference page | `https://www.usenix.org/conference/usenixsecurity22/presentation/mehnaz`                 |

Use the existing field names and resource-rendering conventions.

Do not overwrite a different existing resource without reporting it.

Do not label a conference landing page as a PDF.

Do not create duplicate resource buttons.

---

## Phase 2 checkpoint

Review the diff and validate the publication changes on the deployed revision after the owner pushes. Report:

- Confirm the bibliography and full publication count were preserved; do not add the newly accepted USENIX Security 2027 paper or change how publication metadata is sourced.
- Selected publication count before and after.
- Resources added.
- Missing metadata.
- BibTeX export verification.
- Homepage and full publications page screenshots.
- Complete list of modified files.

**Stop and wait for my review before Phase 3.**

---

# Phase 3 — Navigation, teaching, service, and personal page

## N01 — Update navigation

Use this exact navigation order and capitalization.

| Order | Label        | Destination      |
| ----: | ------------ | ---------------- |
|     1 | About        | `/`              |
|     2 | Publications | `/publications/` |
|     3 | Teaching     | `/teaching/`     |
|     4 | Service      | `/service/`      |
|     5 | CV           | `/cv/`           |
|     6 | Personal     | `/misc/`         |

Preserve the existing CV page and its URL.

The homepage CV link must continue to point directly to the PDF.

Use existing front matter and navigation ordering mechanisms.

Preserve:

- Search icon.
- Search functionality.
- Theme switcher.
- Mobile navigation.
- Active-page styling.
- Existing website title.

Do not add dropdown menus.

Do not change the underlying `/misc/` permalink.

Do not modify navigation typography, colors, or spacing unless a specific rendering defect is demonstrated and reported.

---

## T01 — Create Teaching page

Create:

```text
_pages/teaching.md
```

Use the existing standard page layout.

Use the following front matter if compatible with the repository:

```yaml
---
layout: page
title: Teaching
permalink: /teaching/
nav: true
nav_order: 2
---
```

Adjust `nav_order` only as required to achieve the exact navigation order in N01.

Use the following content.

```markdown
## Teaching Experience

### Pennsylvania State University

- **CSE 543 – Computer Security**, Guest Lecturer — Fall 2026
- **Introduction to Systems Programming**, Teaching Assistant — Fall 2025
- **Computer Security**, Teaching Assistant — Spring 2024
- **Programming and Computation II: Data Structures**, Teaching Assistant — Spring 2023

### Dartmouth College

- **Discrete Mathematics**, Teaching Assistant — Summer 2022, Fall 2022
- **Security and Privacy of Machine Learning**, Teaching Assistant — Fall 2021

### BRAC University

- **Computer Graphics**, Lecturer — Fall 2019–Summer 2021
- **Discrete Mathematics**, Lecturer — Spring 2021, Summer 2021
- **Data Structures**, Lecturer — Fall 2019
- **Algorithms**, Lecturer — Spring 2020

## Course Development

### Backdoor Attacks in Machine Learning

_Computer Security, Pennsylvania State University_

I designed a graduate-level course project on backdoor attacks in machine learning. Students implemented attacks using different triggers and investigated patterns in the sensitivity of backdoored models. The project combined implementation with open-ended investigation, encouraging students to formulate hypotheses based on their experimental observations.
```

Do not add a teaching philosophy, personal introduction, course descriptions, or student evaluations.

Do not create a mentoring section yet. Report available mentoring information separately for my review.

### Acceptance criteria

- Three institutions.
- Ten teaching entries.
- One course development entry.
- No invented course numbers.
- No empty sections.
- No custom CSS required.

---

## S01 — Create Service page

Create:

```text
_pages/service.md
```

Use the existing standard page layout.

Use the following content.

```markdown
## Program Committees

- USENIX Security Symposium — 2027 (Cycle 2)
- IEEE Conference on Secure and Trustworthy Machine Learning (SaTML) — 2027

## Artifact Evaluation Committees

- USENIX Security Symposium — 2026, 2027

## Poster Committees

- IEEE Symposium on Security and Privacy — 2026
```

Before publishing the USENIX Security 2027 Program Committee entry, report any discrepancy between an invitation and a confirmed appointment.

Do not independently promote an invitation to a confirmed appointment.

Do not add external reviewing activities during this phase.

Instead, separately report any documented reviewing experience that may be suitable for inclusion.

### Acceptance criteria

- Correct categorization of service.
- No duplicate entries.
- No confidential review information.
- No unsupported appointment claims.
- No empty section headings.

---

## N02 — Preserve the Professional Activities URL

Do not delete the existing Professional Activities page.

Keep its current permalink:

```text
/professional-activities/
```

Remove it from the navigation using the existing front matter mechanism.

Replace its body with the following:

```markdown
Information about my teaching experience and professional service is available on the following pages:

- [Teaching]({{ '/teaching/' | relative_url }})
- [Service]({{ '/service/' | relative_url }})
```

Preserve the existing page title.

Do not implement JavaScript redirects.

Do not install a redirect plugin.

### Acceptance criteria

- Existing bookmarks remain functional.
- Both destination pages are accessible.
- The page is absent from the main navigation.
- No historical teaching or service information is lost during migration.

---

## M01 — Update Personal page

Keep the existing permalink:

```text
/misc/
```

Change the visible title and navigation label to:

```text
Personal
```

Replace the introductory paragraph with the following exact text:

```text
Outside of research, I enjoy photography, particularly when the weather is warm. I also enjoy playing chess from time to time, although I am still working on my game. Here are a few samples of my photography.
```

Apply only these specific caption replacements.

| Find                        | Replace                       |
| --------------------------- | ----------------------------- |
| `Heavy cropped image`       | `Heavily cropped image`       |
| `captured with Sony A7 III` | `captured with a Sony A7 III` |
| `Cracker Barrell`           | `Cracker Barrel`              |
| `at Spring 2024`            | `in spring 2024`              |
| `sitting in the bench`      | `sitting on the bench`        |

Replace the final photograph caption with:

```text
State College, Pennsylvania, spring 2024. That is my lovely wife sitting on the bench. She is also the model in more than 90% of my photographs.
```

Preserve:

- All existing photographs.
- Image URLs.
- Image ordering.
- Image resolution.
- Image captions outside the specified replacements.
- Photography equipment details.
- External photography links.
- Existing gallery functionality.

Do not resize, recompress, regenerate, rename, or move image files.

---

## Phase 3 checkpoint

Review the diff for N01, T01, S01, N02, and M01. After the owner pushes, verify navigation, new pages, and the legacy URL on the deployed revision, and confirm that the photo gallery is unchanged. Report checks by requirement ID. Stop for review before Phase 4.

---

# Phase 4 — Accessibility and final validation

## A01 — Profile photograph alternative text

Replace the homepage profile photograph's filename-based alternative text with:

```text
Ehsanul Kabir
```

Prefer an existing supported front matter property.

If this requires changing the shared image-rendering component, report the necessary modification before proceeding.

Do not change the image file itself.

---

## A02 — Homepage search metadata

Inspect the existing generated HTML metadata before modifying anything.

The desired homepage metadata is:

**Title**

```text
Ehsanul Kabir | Machine Learning Security and Privacy
```

**Description**

```text
Ehsanul Kabir is a Ph.D. candidate at Penn State studying privacy leakage, attribute inference attacks, and secure federated learning.
```

Apply only if this can be accomplished through existing supported configuration or homepage front matter without changing:

- Visible homepage name.
- Navigation label.
- Other page titles.
- Other page descriptions.
- Canonical URL generation.
- Existing social sharing functionality.

If the theme automatically constructs titles in a way that prevents these changes, report the limitation instead of modifying global SEO logic.

Do not introduce structured data, new plugins, tracking scripts, or additional SEO functionality.

---

# V01 — Mandatory regression testing

## Deployment verification

Do not run a local build. After the owner pushes, confirm that the existing GitHub deployment completed and that the live site reflects the intended revision before running the checks below. If deployment status or the revision cannot be confirmed, mark affected checks `NOT VERIFIED`. Report any observed deployment errors without changing the workflow.

## Page validation

Verify every URL below.

| URL                               | Expected result           |
| --------------------------------- | ------------------------- |
| `/`                               | Updated homepage          |
| `/publications/`                  | Complete publication list |
| `/teaching/`                      | Teaching page             |
| `/service/`                       | Service page              |
| `/professional-activities/`       | Compatibility page        |
| `/cv/`                            | Existing CV page          |
| `/misc/`                          | Personal page             |
| `/news/`                          | Complete news archive     |
| `/assets/pdf/EhsanulKabir_CV.pdf` | Existing CV document      |

Verify that each expected page renders successfully.

## Functional validation

Check each item individually.

- [ ] Homepage announcement appears once.
- [ ] Homepage academic links appear in the correct order.
- [ ] Biography contains the exact approved wording.
- [ ] Profile photograph remains correctly positioned.
- [ ] Selected Publications precedes Recent News.
- [ ] Exactly three selected publications appear.
- [ ] Exactly three publication summaries appear.
- [ ] Summaries are absent from the complete publications page.
- [ ] Summaries are absent from copied BibTeX.
- [ ] All selected publication authors are visible.
- [ ] Individual citation badges are absent.
- [ ] Five recent news entries appear.
- [ ] Historical news entries remain accessible.
- [ ] All existing publications remain accessible.
- [ ] Teaching and Service pages appear in navigation.
- [ ] Professional Activities compatibility page works.
- [ ] Personal photographs remain unchanged.
- [ ] CV PDF opens.
- [ ] Search functionality works.
- [ ] Theme switching works.
- [ ] Mobile navigation works.
- [ ] BibTeX expansion works.
- [ ] BibTeX copying works.
- [ ] No new broken internal links exist.
- [ ] No new browser console errors are introduced.

Mark unperformed checks as **NOT VERIFIED**, never PASS.

## Visual validation

Inspect these viewport sizes.

| Viewport    | Light    | Dark     |
| ----------- | -------- | -------- |
| 375 × 812   | Required | Required |
| 390 × 844   | Required | Required |
| 768 × 1024  | Required | Required |
| 1366 × 768  | Required | Required |
| 1920 × 1080 | Required | Required |

Check for:

- Horizontal overflow.
- Clipped navigation items.
- Overlapping text.
- Photograph overlap.
- Broken links wrapping.
- Unreadable text.
- Unexpected blank space.
- Distorted images.
- Misaligned publication resource buttons.
- Unintended changes to unrelated components.

Visual differences are permitted only where required by this specification.

Do not add new testing dependencies to the repository.

---

# V02 — Final Git review

Before declaring completion, run:

```bash
git status --short
git diff --stat
git diff --check
git diff
```

Compare the current changes with the requested scope and preserve pre-existing changes. If other working-tree changes are present, report them separately rather than altering them.

For newly created files, inspect their contents separately because ordinary `git diff` may omit untracked files.

Verify:

- No unauthorized file changes.
- No lost pre-existing user changes.
- No dependency changes.
- No deployment changes.
- No generated build artifacts accidentally included.
- No unrelated formatting changes.
- No accidental changes to publication metadata.
- No accidental modifications to photographs or PDF files.

---

# V03 — Mandatory final report

Return a final report using the following structure.

## 1. Requirement status

| ID  | Requirement             | Status | Files modified | Verification |
| --- | ----------------------- | ------ | -------------- | ------------ |
| H01 | Biography               |        |                |              |
| H02 | Research hyperlinks     |        |                |              |
| H03 | Job market announcement |        |                |              |
| H04 | Academic links          |        |                |              |
| H05 | Homepage ordering       |        |                |              |
| H06 | News limit              |        |                |              |
| P01 | Selected publications   |        |                |              |
| P02 | Author visibility       |        |                |              |
| P03 | Citation badges         |        |                |              |
| P04 | Publication summaries   |        |                |              |
| P05 | Publication resources   |        |                |              |
| N01 | Navigation              |        |                |              |
| T01 | Teaching page           |        |                |              |
| S01 | Service page            |        |                |              |
| N02 | Legacy URL preservation |        |                |              |
| M01 | Personal page           |        |                |              |
| A01 | Alternative text        |        |                |              |
| A02 | Search metadata         |        |                |              |
| V01 | Regression testing      |        |                |              |
| V02 | Git review              |        |                |              |

Use only the following status values:

- `COMPLETED AND VERIFIED`
- `IMPLEMENTED BUT NOT VERIFIED`
- `PARTIALLY COMPLETED`
- `BLOCKED`
- `AWAITING APPROVAL`
- `NOT STARTED`

## 2. Implementation decisions

Report every implementation decision that was not explicitly prescribed in this specification.

For each decision, provide:

- The decision made.
- Why it was necessary.
- The file affected.
- Whether it changes existing behavior.
- Whether it affects future upstream merges.

If no such decisions were made, explicitly state:

```text
No additional implementation decisions were made.
```

## 3. Deviations

Report every deviation from the specification, including minor deviations.

Do not group deviations under generic descriptions such as “minor adjustments” or “miscellaneous improvements.”

## 4. Remaining issues

List:

- Missing information.
- Unverified external links.
- Failed checks.
- Skipped tasks.
- Unavailable validation tools.
- Items requiring my decision.

## 5. Review materials

Provide:

- Deployed URL and revision, if verified.
- Modified file list.
- Diff statistics.
- Desktop homepage screenshot.
- Mobile homepage screenshot.
- Dark-mode homepage screenshot.
- Publications page screenshot.
- Teaching page screenshot.
- Service page screenshot.

Do not commit, push, or deploy.

**End of implementation specification.**
