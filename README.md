# ChatBox Editor

**ChatBox Editor** is a voice-to-text transcription tool built to replace buggy transcribers in web apps like the official ChatGPT web client.  
It prevents dropped paragraphs and auto-sending by giving you full control — you see, edit, and confirm your speech transcription before sending.
Created using one prompt from ChatGPT into famous.ai the webapp builder (Flaky business - avoid)

---

## 🎯 Why ChatBox Editor?

- Some built-in transcribers drop entire sentences / paragraphs  
- Some versions auto-send text before you can review  
- ChatBox Editor ensures you always get a chance to review  
- Lightweight, browser-based, minimal dependencies, fallback-ready  

---

## ✨ Features

- Speech → text transcription  
- Editable text before sending  
- Works as fallback when built-in voice features misbehave  
- Browser-based, easy to integrate into your workflow  

---

## 🖥️ Browser Compatibility & Support

ChatBox Editor relies on the **Web Speech API (SpeechRecognition interface)**, which is unevenly supported:

- Chrome / Chromium-based browsers: best support  
- Firefox: limited / experimental speech recognition features  
- Mobile browsers: varying support depending on OS & browser  
- Some browsers won’t support continuous dictation or final transcription reliably  

**Tip:** For best results, use the latest version of Chrome, Edge, or another Chromium-derived browser. If speech doesn’t work, switch browsers or allow microphone access.

---

## 🛠 Installation & Usage

1. Clone or download the repo  
2. Open `index.html` in a compatible browser  
3. Click the mic / start button and speak  
4. Text appears in the edit area  
5. Review and hit **Send** (or copy to your target app)

---

## 📁 File Structure (Example)

chatbox-editor/
│ index.html
│ styles.css
│ script.js
│ README.md
│ LICENSE
│ assets/
│ tests/ ← optional

yaml
Copy code

---

## ⚠ Known Limitations

- Depends on browser speech recognition — accents, slang, or noise may be misinterpreted  
- Some browsers may not support continuous dictation or produce only interim text  
- This tool doesn’t automatically send — you must invoke sending  
- It’s intended as enhancement / fallback, not a full replacement  

---

## 📜 License

This project is licensed under the **MIT License**. See the `LICENSE` file for full terms.

---

## 🤝 Contribution

- Pull requests, bug reports, and suggestions welcome  
- Focus areas: browser compatibility, error recovery, continuous mode  
- If you contribute, please preserve copyright + license notice  

---

## 👀 Acknowledgements

If you based parts on other open-source tools or code, name them here with attribution.

LICENSE file (drop this into LICENSE or LICENSE.txt in your repo)
text
Copy code
MIT License

Copyright (c) 2025 [Your Name or Alias]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the “Software”), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies
of the Software, and to permit persons to whom the Software is furnished to do
so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED “AS IS”, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.


