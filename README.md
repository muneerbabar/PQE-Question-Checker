PQE-Question-Checker
An unofficial, browser-based tool that checks OBA, SAQ and OSCE items against the MDC guidelines for the Professional Qualifying Examination (dental), or against published item-writing and Malaysian assessment standards for MBBS, Pharmacy, Nursing and Chiropractic, with justified findings and suggestions for improvement.
Status: work in progress (beta). The tool is not finished and its rules and wording may change.
Disclaimer: This is not an official product of the Malaysian Dental Council, the Malaysian Medical Council, the Pharmacy Board, the Nursing Board, the T&CM Council or the Malaysian Qualifications Agency, and none of them has endorsed it. It supports peer review and does not replace examiner or moderation committee judgement.
Live tool
https://YOUR-USERNAME.github.io/PQE-Question-Checker/
How to use
Open the tool in any modern browser (Chrome, Edge, Firefox or Safari).
Choose the standards profile at the top: Dental (MDC PQE), MBBS, or Allied Health (Pharmacy, Nursing, Chiropractic). Then choose the question type: OBA, SAQ or OSCE. Each type has its own colour.
Enter the question in one of three ways:
Paste the text into the box.
Upload a Word file (.docx).
Fill in the form fields one by one.
Check the details the tool has read from your text (competency for dental; for the other profiles type the programme learning outcome and pick the MQF domain; level, options, marks, answer scheme or checklist) and correct anything that was read wrongly.
Select Check question.
Read the report:
Quality index and verdict: Return to author, Major revision, Minor revision or Meets automated checks.
Findings: each is graded critical, major or minor, with the evidence, the reason it matters and a suggested fix.
Reviewer checklist: points that need a person to judge, such as clinical accuracy.
Revise the question and check it again. Use Copy report to share the feedback with the author.
Standards profiles
Dental: rules come from the MDC guideline (endorsed 7 April 2025), including the competency table and the OBA, SAQ and OSCE templates.
MBBS and Allied Health: most item checks come from the NBME Item-Writing Guide and MQA assessment guidance, and OSCE station checks from AMEE Guide 81 Part II. The Malaysian standards (MMC, Pharmacy Board, Nursing Board, MQA T&CM) are shown as programme level reminders because they set no item by item rules.
The Rules applied tab lists every check with its source. The About tab lists what could not be verified. MDC specific rules (four options, 10 mark SAQ, ten minute station, competency numbers) are not applied outside the dental profile.
Notes and limits
All checking runs in your browser. Question content is not uploaded or stored.
Checks are rule-based. Those marked "Heuristic, verify" need a human look.
Images cannot be seen, and clinical correctness is not judged.
PDF files are not supported. Paste the text or upload a .docx instead.
Reading a .docx file needs an internet connection the first time the page loads.
The example questions in the tool are illustrative and are not taken from PQE papers.
Run locally
Download `index.html` and open it in a browser. No installation or server is needed.
Publish on GitHub Pages
Create a public repository named `PQE-Question-Checker`.
Upload `index.html` and this README.
Go to Settings > Pages, choose Deploy from a branch, select `main` and `/ (root)`, then save.
The site is live after a minute or two.
Source
Based on the MDC document Guidelines for Developing Questions for Professional Qualifying Examination (endorsed 7 April 2025). Always refer to the original guideline for the authoritative requirements.
Web App Developed by: Prof Muneer Gohar Babar (IMU University)
