Build a rich, self-contained Business Analyst FIELD GUIDE as a single HTML file named BusinessAnalysis_FieldGuide.html. Take your time and make it genuinely substantial — this is a 5 to 10 minute build that should produce a polished, knowledge-base-style guide, not a quick page.

WHO IT'S FOR: I'm a learner in the Colaberry Enterprise AI Leadership Accelerator becoming an AI Solution Architect. I need the ~20% of business analysis required to DIRECT, EVALUATE, and APPROVE AI-generated requirements. I have no project yet — pick ONE example industry (Restaurant, Insurance, Healthcare, Retail, or Manufacturing), invent a believable initiative for it, and make every document concrete to that example.

MAKE IT A KNOWLEDGE BASE, not a brochure. Model it on a clean help-center / knowledge base (like a polished docs site): a left topic nav, a prominent SEARCH box, and an "Ask" assistant the learner can type questions into that answers FROM THE GUIDE'S OWN CONTENT (embed a small offline Q&A — match the question to the most relevant section/FAQ and show that answer; no external API; it must work offline).

BRANDING (MANDATORY — use these EXACT Colaberry specs, identical in every document; never invent, draw, recreate, or vary the logo or colors): LOGO: the ONLY logo is the official Colaberry logo at https://enterprise.colaberry.ai/colaberry-logo-transparent.png — fetch it and embed it inline as a base64 data URI (header top-left, about 38px tall, and on the print/PDF cover); if you cannot fetch it, reference that exact URL instead. Never draw, generate, or substitute a logo. COLORS (use ONLY these exact hex values, nothing else): Cherry Red #FB2832 is the fixed accent for primary buttons and key highlights and never changes; Berry Blue #367895 for headings and structure; Leaf Green #5BA63C for success and positive states; neutrals #1A1A1A text, #6B6B6B muted text, #E4E4E3 borders, #FFFFFF and #F8F8F7 surfaces; dark mode cherry #FF5960, berry #5EA9C4, leaf #8AC759 on #0F0F0F; Amber #E8920C for warnings only. FONTS: Roboto for headings and body, Roboto Mono for code and data/labels, with a system-ui/Arial fallback so it renders offline. No emoji. Voice: executive, calm, authoritative. Keep the file self-contained: inline all CSS and JS (only the logo image, and optionally the Roboto webfont, may load externally).

TEACH THE DISCIPLINE (concise): why BA exists; the 20% to know (functional vs non-functional, user stories, acceptance criteria, MoSCoW, personas, use cases, traceability); good vs bad requirements; KPIs; the architect's review lens.

THEN GENERATE THE DOCUMENTS — this is the heart of it. For the chosen example, produce REAL, substantial documents (not placeholders), each in its own searchable section, each individually DOWNLOADABLE. The PRIMARY format is a fully-styled, self-contained HTML file that must look like a genuine, reusable, professional deliverable - a branded cover with the Colaberry logo, a document-control strip (version, owner, status, date), styled section headers and navy tables, callouts, a sign-off block (Prepared / Reviewed / Approved), and a footer. Make each document EXTENSIVE and complete, not a summary. ALSO provide a Save-as-PDF that prints that SAME designed document, and an Excel-friendly .csv export for the tabular documents (user stories, stakeholder matrix, RTM). Do NOT default to plain .md:
  1. Business Requirements Document (BRD)
  2. Vision & Business Case
  3. User Stories with acceptance criteria (Given/When/Then)
  4. Use Cases (including alternate / unhappy paths)
  5. Personas (goals & frustrations, not demographics)
  6. Stakeholder Matrix
  7. Current-state & Future-state process
  8. Requirements Traceability Matrix
  9. A one-page Executive Summary

USE RICH VISUALS wherever they aid understanding: Mermaid-style diagrams (process / flow maps, sequence diagrams, ERDs) AND Power BI-style charts (KPI tiles, bar / line / donut) for anything quantitative (ROI, order mix, priority mix). Render ALL diagrams and charts as INLINE SVG (self-contained, no external libraries or CDNs) so the guide works offline. QUALITY BAR: requirements specific, testable, prioritized (MoSCoW), with non-functional targets and measurable numbers. No orphan requirements. No "everything is a Must." Every document must be findable via the search box and answerable by the Ask assistant.

EMBED metadata as a JSON script tag with id="deepdive-metadata": { guide_type:"Business Analyst Field Guide", curriculum_type:"deep_dive", week:1, discipline:"Business Analyst", student_id, project_id, repository, generated_by:"Claude Code", generated_date, version, build_number }.

When finished, open the file in the browser.
