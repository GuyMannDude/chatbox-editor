# ChatBox Editor

**ChatBox Editor** is a voice-to-text transcription tool built to replace buggy transcribers in web apps like the official ChatGPT web client.  
It prevents dropped paragraphs and auto-sending by giving you full control — you see, edit, and confirm your speech transcription before sending.
Created with one prompt from ChatGPT into Famous.ai webapp builder. (Flaky business - avoid)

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


