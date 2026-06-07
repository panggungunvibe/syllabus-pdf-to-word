---
name: syllabus-pdf-to-word
description: Process Chinese university course-syllabus PDFs into two polished Word documents. Use when the user provides a PDF teaching syllabus/course outline, especially Chinese medical or health-science syllabi, and asks to revise, standardise, translate, convert to Word, or produce both Chinese and English Word versions. The default deliverables are a clean Chinese revised DOCX following Chinese university syllabus conventions and a sequence-preserved English DOCX in Australian course outline style.
---

# Syllabus PDF to Word

## Core Contract

Create two final `.docx` deliverables from the user-provided PDF:

1. A clean Chinese revised Word document, formatted as a Chinese university course syllabus.
2. A clean English Word document, translated from the revised Chinese version and formatted in an Australian course outline style.

Keep the English document in the same content order as the Chinese syllabus unless the user explicitly asks for restructuring. Do not move assessment, contact hours, teaching methods, resources, chapters, or exercises into a different order just because Australian outlines often group them differently.

Also use the `documents` skill for DOCX creation and render/visual QA. If full DOCX rendering fails because the local LibreOffice/renderer is unavailable or broken, run structural checks and a fallback preview, then disclose the limitation in the final response.

## Required Reference

Read `references/terminology-and-standards.md` before translating or finalising the documents. It contains the preferred medical/biochemical terminology, Chinese layout rules, Australian-style English layout rules, and QA checklist.

## Workflow

1. **Prepare inputs**
   - Work from the provided PDF path.
   - If a revised Chinese DOCX from the same PDF already exists in the workspace, use it as the source for the English translation rather than re-extracting raw PDF text.
   - Extract text and tables with reliable PDF tools; inspect pages visually when extraction looks noisy.

2. **Research and verify**
   - Use authoritative sources when revising specialist content: official course handbooks/outlines, recognised textbooks, professional society resources, academic/medical references, and reputable university materials.
   - Use sources to verify terminology and obvious content problems only. Do not expand the syllabus beyond the source structure.
   - Provide links in the final response if web sources were used.

3. **Create the Chinese revised DOCX**
   - Preserve the original section order, chapter order, teaching requirements, teaching content, exercises, contact-hour tables, assessment, resources, notes, and revision records unless the source is clearly wrong.
   - Remove Chinese-characteristic or political content by default, then revise the surrounding sentence so it remains grammatical and professional.
   - Directly fix typos, OCR errors, missing characters, inconsistent punctuation, awkward wording, colloquial phrasing, incorrect terminology, broken headings, table irregularities, and obvious logical disorder.
   - Check total hours against lecture/practical tables. If a conflict can be resolved from context, fix it; if it cannot be resolved confidently, mark the issue clearly in red or with an inline note and mention it in the final response.
   - Do not make major content, strategic, or curricular changes without asking the user first.
   - Use formal Chinese syllabus formatting: A4 page, clear title, course information table, Chinese heading hierarchy, Songti body text, Heiti headings, consistent tables, explicit borders, compact but readable spacing, and real Word heading styles.

4. **Create the English DOCX**
   - Translate from the revised Chinese DOCX, not from the uncleaned PDF extraction.
   - Use Australian English and Australian course outline styling, but preserve the source sequence.
   - Translate section headings in the original order, for example:
     - Course Basic Information
     - Course Description
     - Course Nature, Purpose and Tasks
     - Basic Teaching Requirements
     - Teaching Content and Requirements
     - Laboratory Practical Classes
     - After-class Exercises and In-class Discussion
     - Teaching Methods and Learning Activities
     - Contact Hours
     - Assessment
     - Recommended Textbooks and References
     - Notes
     - Main Revisers and Reviewers of the Syllabus
   - Translate “掌握/熟悉/了解” as learning-depth expectations such as “Core”, “Working knowledge”, and “Introductory knowledge”, or use a short explanatory table.
   - Keep chapter/module order and internal teaching-requirement/content order unchanged.
   - Use Australian/biomedical terminology consistently: Australian spellings such as “haem”, “tumour”, “signalling”, “organisation”, “practical classes”, and “course learning outcomes” when appropriate.
   - Avoid adding prerequisites, policies, graduate attributes, attendance rules, or administrative statements that are not present in the source. If a field is useful for Australian-style formatting but not specified, write “Not specified in the source syllabus”.

5. **Validate**
   - Confirm the Chinese document has the same logical section/chapter order as the source.
   - Confirm the English document has the same section/chapter order as the Chinese revised document.
   - Confirm the English document has no unintended Chinese-character residue, except source names if the user explicitly wants them retained.
   - Confirm hour totals and assessment percentages.
   - Confirm Word styles use real headings and table geometry uses explicit widths/borders.
   - Run `unzip -t` on each DOCX.
   - Run the `documents` skill render workflow. If it fails due to environment limitations, use a fallback preview such as QuickLook and disclose the render limitation.

## Output Naming

Use clear names based on the source file or chapter number:

- Chinese: `<source_stem>_中文修订版.docx`
- English: `<source_stem>_English_Australian_Format_Sequence_Preserved.docx`

If the user asks for download packaging, create a ZIP containing only the final DOCX files unless they ask for intermediates.

## Final Response

Link only the final Chinese and English DOCX deliverables unless the user asks for intermediate files. Briefly state what was checked, and explicitly mention any unresolved content conflicts or render limitations.
