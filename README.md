# PQE-Question-Checker

An unofficial, browser-based tool that checks OBA, SAQ and OSCE items against the MDC guidelines for the Professional Qualifying Examination, with justified findings and suggestions for improvement.

**Disclaimer:** This is not an official MDC product and has not been endorsed by the Malaysian Dental Council. It supports peer review and does not replace examiner or moderation committee judgement.

## Live tool

https://YOUR-USERNAME.github.io/PQE-Question-Checker/

## How to use

1. Open the tool in any modern browser (Chrome, Edge, Firefox or Safari).
2. Choose the question type: **OBA**, **SAQ** or **OSCE**. Each type has its own colour.
3. Enter the question in one of three ways:
   - Paste the text into the box.
   - Upload a Word file (.docx).
   - Fill in the form fields one by one.
4. Check the details the tool has read from your text (competency, level, options, marks, answer scheme or checklist) and correct anything that was read wrongly.
5. Select **Check question**.
6. Read the report:
   - **Quality index and verdict:** Return to author, Major revision, Minor revision or Meets automated checks.
   - **Findings:** each is graded critical, major or minor, with the evidence, the reason it matters and a suggested fix.
   - **Reviewer checklist:** points that need a person to judge, such as clinical accuracy.
7. Revise the question and check it again. Use **Copy report** to share the feedback with the author.

## Notes and limits

- All checking runs in your browser. Question content is not uploaded or stored.
- Checks are rule-based. Those marked "Heuristic, verify" need a human look.
- Images cannot be seen, and clinical correctness is not judged.
- PDF files are not supported. Paste the text or upload a .docx instead.
- Reading a .docx file needs an internet connection the first time the page loads.
- The example questions in the tool are illustrative and are not taken from PQE papers.

## Run locally

Download `index.html` and open it in a browser. No installation or server is needed.

## Publish on GitHub Pages

1. Create a public repository named `PQE-Question-Checker`.
2. Upload `index.html` and this README.
3. Go to **Settings > Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. The site is live after a minute or two.

## Source

Based on the MDC document *Guidelines for Developing Questions for Professional Qualifying Examination* (endorsed 7 April 2025). Always refer to the original guideline for the authoritative requirements.
