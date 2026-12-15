# Working in Test Engineering Lab

- Before editing, review the current task, repository structure, and any existing tool configuration. Follow established conventions.
- Write public-facing root documents in English. Learning notes may use Traditional Chinese; keep technical terms in English.
- For each test case, record the requirement it covers, its preconditions, inputs, and expected results. Record specification gaps as open questions; do not treat assumptions as requirements. Preserve the links from requirements to cases and automated results.
- For each GenAI experiment, retain the input specification, exact prompt, model name and version when available, generated output, and human review conclusions. Compare the output with the manual baseline and note additional scenarios, omissions, and unsupported assumptions.
- Use original case studies and synthetic data. Link to official study materials and sample exams. Keep company data, customer information, and credentials out of public files, prompts, and experiment logs.
- When changing test code, run the relevant existing repository checks and report the actual outcomes, including anything you could not run. When adding a command or tool, update its configuration and documentation alongside the implementation.

## Bilingual study materials

- For English source material translated into Traditional Chinese, keep section numbers and use bilingual headings so readers can scan the document.
- Start each content section or subsection with a one-sentence English takeaway, labeled separately from the source. Then present the complete English excerpt for that section, preserving its paragraph and list order.
- Put the Traditional Chinese translation immediately after the English excerpt in a collapsed `<details>` block with the summary `繁體中文對照`. Keep the corresponding paragraph and list order, retain key technical terms in English, and use matching references in longer sections if needed.
- For lists of named principles or similarly parallel concepts, add a quick-reference list or table with the English names and one short Traditional Chinese cue per item. Keep the detailed English text and the full translation below it.

## Slide production

- Use the `ui-ux-pro-max` skill before designing or restyling slides, including slides rendered into instructional videos.
- Use the CTFL 1.1 video as the visual reference: Swiss minimalism, a light background, deep blue headings, purple highlights, generous spacing, and clear typography.
- Use Traditional Chinese as the primary language for slides. Wherever practical, retain the original English technical terms alongside their Traditional Chinese equivalents, especially in headings, comparisons, and key takeaways. Match official syllabus terminology and use it consistently in slides and practice questions so learners can map each question to the concept it assesses.
- Use side-by-side layouts for concepts learners need to distinguish, and reserve space below the content for captions in video slides. Check text contrast and legibility at the final output size.
- Draft lesson content and narration in Markdown before rendering videos. Include a dedicated chapter-summary page with key takeaways and links to the relevant Learning Objectives or practice questions.
- Keep CTFL video scripts, subtitles, and local renders in `ctfl/video/`. Version the Markdown and subtitles; ignore rendered media in Git and use YouTube for publishing.
- Publish one video per CTFL chapter. Keep lesson sections in the Markdown and list section timestamps with Traditional Chinese and English terms in the video index.
