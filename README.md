# LingoFix AI Pro

AI Language Translator Tool with Grammar Checker, Sentence Fix, and Paragraph Rewrite using Gemini AI.

Live site: https://learnwithusama.github.io/ai-translator-tool/

## Features

- **Translate** — translate text between Auto Detect, English, Urdu, Roman Urdu, Arabic, Hindi, Spanish, French, Chinese and German
- **Grammar Fix** — correct the grammar of your text
- **Sentence Fix** — fix a sentence and make it correct and natural
- **Rewrite** — rewrite a paragraph in better, clear and professional English
- **Dark Mode** — toggle a dark theme
- **Copy / Download** — copy the result or download it as a `.txt` file

## How to use

1. Open the live site (link above) or open `index.html` in your browser.
2. **Get a free Gemini API key** from Google AI Studio: https://aistudio.google.com/apikey
3. Paste your API key into the **API key field** at the top of the page and click **Save Key**.
   - The key is stored only in your own browser (localStorage) and is never uploaded anywhere.
   - Never share your key, and never commit a key into the code.
4. Type or paste your text, choose the From/To languages, and click Translate, Grammar Fix, Sentence Fix or Rewrite.

## Requirements

- A **Gemini API key** is required — the tool does not work without one. The page will tell you if the key is missing.
- Internet connection (the tool calls the Gemini API directly from your browser).

## Notes

- This version (Dec 2026 fix) replaces the old broken upload: the previous `index.html` in the repo was actually a PDF printout of the source code, so GitHub Pages showed only raw PDF text. This file is real plain-text HTML.
- The API key is no longer hardcoded in the code — it is entered by the user in the page.
- Uses the `gemini-flash-lite-latest` model (the old `gemini-1.5-flash-latest` model is legacy/retired; `gemini-2.0-flash` returns 404).
