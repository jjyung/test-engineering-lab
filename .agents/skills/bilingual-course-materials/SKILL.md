---
name: bilingual-course-materials
description: Prepare course or certification study materials from official sources. Use when downloading a syllabus or sample exam, converting PDFs to chapter-based Markdown, cleaning page artifacts, or adding English and Traditional Chinese parallel text. 適用於整理官方課綱、樣題與繁體中文對照教材。
---

# Bilingual Course Materials

Work from the user's requested stage: source collection, Markdown conversion, chapter cleanup, or translation. For an existing course, inspect the current files and continue from there. Read the applicable `AGENTS.md` and use existing course materials as the local style reference. In Test Engineering Lab, use `ctfl/materials/` as the reference layout.

## 1. Collect official sources

- Identify the official course or certification page. Use the requested version, or the current official version if unspecified. Check that the sample questions and answers are compatible with the syllabus.
- Record the document titles, versions, official links, and attribution. Keep the original PDF for figures, complex layouts, and cross-checking. Check the source's reuse terms before deciding which files to track or publish.
- Follow the repository's existing structure. In Test Engineering Lab, put the syllabus PDF at the course root, chapter Markdown and its index under `materials/`, official question and answer pairs under `materials/sample-exams/set-a/` (one directory per set), and supporting documents under `materials/references/`. Follow the existing local-only convention for official sample exam files.

## 2. Convert and clean the Markdown

- Extract the text from the source and use its table of contents and section numbers to split the syllabus. Add or update the syllabus index with links to each chapter and its original PDF page range. Keep any existing index links working.
- Use chapter and subsection headings rather than `## Page` headings. Remove repeated PDF headers, footers, standalone page labels, per-page links, and layout-only line breaks or blank space. Keep chapter numbers, meaningful source references, examples, lists, and table relationships. Check the original PDF for ambiguous wraps or columns.
- Keep question and answer documents separate. When cleaning a question document, organize it by question number, retaining stems, options, scores, answer-selection instructions, and matching or ordering groups. Preserve the original question and option order. Keep alignment or use a Markdown table where column relationships carry meaning.

## 3. Add Traditional Chinese

- Keep the English excerpt complete and in source order. Use numbered bilingual headings, `English heading／繁體中文標題`.
- Start each content section or subsection with a separately labeled, one-sentence English `**Key takeaway:**`. Put the English excerpt next, then immediately append the matching translation:

  ```markdown
  <details>
  <summary>繁體中文對照</summary>

  繁體中文譯文。

  </details>
  ```

- Translate fully rather than summarizing. Keep paragraph, list, and table order, and preserve Learning Objective IDs, K-levels, Hands-on Objective IDs, and section references. Retain key English technical terms alongside the translations and use consistent Traditional Chinese terminology across chapters.
- For named principles or parallel concepts, provide a quick-reference list or table with each English name and one short Traditional Chinese cue. Keep the full excerpt and translation in the detailed section.

## 4. Verify and hand off

- Check section boundaries against the official contents, confirm the cleaned English retains all substantive text, and compare numbered questions, options, and learning objectives against the source.
- Check that local links resolve, every requested content section has a bilingual heading, takeaway, and closed translation block, and no page artifacts remain in cleaned files. Review extracted tables against the PDF.
- Report the index path, the exact chapters and question sets completed, and any missing sources or unverified extraction. Commit or push only when requested.
