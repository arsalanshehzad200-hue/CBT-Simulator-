# Medical CBT Simulator

## Run locally
Open `index.html` in a modern browser. For best results, serve the folder through a local static server or use GitHub Pages. DOCX import loads Mammoth.js from jsDelivr, so an internet connection is required for DOCX parsing. JSON import and the rest of the site work in-browser.

## Upload to GitHub Pages
1. Create a new public GitHub repository.
2. Upload `index.html` (and this README).
3. Open repository Settings -> Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Select `main` and `/ (root)`, then Save.
6. Open the published URL after GitHub finishes deployment.

## Supported JSON format
The simplest format is:
[
  {
    "question": "Which organism causes typhoid?",
    "options": ["Salmonella Typhi", "E. coli", "Shigella", "Vibrio cholerae"]
  }
]

For this format, the first option is treated as correct. You can also provide `correctIndex` (zero-based), `answerIndex`, `correctAnswer`, or `answer` to identify a different correct option.

## DOCX formatting
Use one question per paragraph, followed by options on separate paragraphs:
Which organism causes typhoid fever?
A) Salmonella Typhi
B) Escherichia coli
C) Shigella dysenteriae
D) Vibrio cholerae

The first option is stored as the correct answer before the site shuffles options. Keep question and option text as ordinary paragraphs; avoid multi-column tables and complex layouts for best parsing.

## Important notes
- Questions are saved in IndexedDB in the current browser on the current device. They are not uploaded to a server and do not automatically sync to other devices.
- Test history is stored locally in browser storage.
- The timer is 15 seconds per question. Selecting an option immediately advances; timeout advances unanswered.
- This is a client-side starter implementation. Review imported questions before relying on them for exam preparation, especially if your DOCX uses unusual formatting.
