# Oxford Discover 6 • Units 7 & 8 Interactive Exam

![HTML5](https://img.shields.io/badge/HTML5-Single--File-E34F26?style=flat-square&logo=html5&logoColor=white)
![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero%20CDN-10B981?style=flat-square)
![Offline Ready](https://img.shields.io/badge/Offline-Ready-6366F1?style=flat-square)
![Questions](https://img.shields.io/badge/Questions-51%20Items-F472B6?style=flat-square)
![Mode](https://img.shields.io/badge/Default-Exam%20Mode-8B5CF6?style=flat-square)

A self-contained, **zero-CDN, offline-ready** HTML5 exam web application for **Oxford Discover 6 (Units 7 & 8)** featuring a **Modern Aesthetic Studio** pastel design, strict **Exam Mode** (answers locked until submission), custom inline SVG artwork, and local PNG scorecard verification. Built with pure Vanilla HTML, CSS, and JavaScript, it runs reliably whether hosted on GitHub Pages or shared directly as an `.html` file via Telegram or WhatsApp.

🔗 **Live Demo:** `https://mohammadjavadhn.github.io/oxford-discover-6-units-7-8/` *(update slug if you choose a different repository name)*

---

## Key Features

* **Zero-CDN & Offline-Ready Architecture:** Styles, JavaScript, icons (inline SVGs), 7 custom pastel-line illustrations, and scorecard rendering live inside a single HTML file with no external CDNs or frameworks required.
* **Strict Exam Mode (Answers Locked Until End):** Students can move freely with `← Previous` / `Next →`, track progress with the live `Answered: X / Y` indicator and numbered **Question Navigator Grid**, and review choices in a **Confirm Submission** modal before unlocking results.
* **Modern Aesthetic Studio Design:**
  * 6 rotating pastel-chic slide themes (*Rose Quartz & Berry*, *Lavender Mist & Iris*, *Sage & Eucalyptus*, *Peach Coral & Terracotta*, *Periwinkle & Twilight Blue*, and *Honey Butter & Amber Rose*).
  * Light Mode default with a deep jewel-plum Dark Mode toggle for comfortable study sessions.
* **UK / US Audio Playback & Pronunciation Safeguard:** Built-in `🇬🇧 UK` / `🇺🇸 US` `window.speechSynthesis` toggle with a Web Audio API chime fallback for sandboxed in-app viewers, plus a dedicated safeguard for `minute` (`/maɪˈnjuːt/`, meaning *"extremely tiny"*).
* **Academic Integrity & Verified Scorecard:**
  * **Focus Shield:** Logs tab-switching, copy, and capture alerts during the exam.
  * **Tamper-Evident Receipt:** Generates a deterministic verification code (`OD6-78-XXXX-XXXX`) tied to the submission details.
  * **Native HTML5 `<canvas>` Certificate:** Exports a `1000×1260` PNG scorecard locally (with a press-and-hold preview modal fallback for in-app browsers), alongside **Share on Telegram**, **Copy Text Receipt**, confetti for scores `≥ 80%`, and a filterable Answer Review drawer.
* **In-App Browser Detector:** Prompts students opening the file inside restricted Telegram/WhatsApp viewers to open it in Chrome or Safari for optimal audio and download support.

---

## Curriculum Blueprint

| Unit | Question Count | Sections & Skills Covered |
| :--- | :---: | :--- |
| **Unit 7** | **26** | **Part A:** Academic Vocabulary MCQs (4) • **Part B:** Illustrated Fill-in-the-Blanks with inline SVGs (4) • **Part C:** Letter-Tile Anagrams & Definition Match (8) • **Part D:** Defining Relative Pronouns `who` / `which` / `that` / `where` (6) • **Part E:** Question Word-Order Scrambles (4) |
| **Unit 8** | **25** | **Part A:** Vocabulary Word-Bank MCQs (4) • **Part B (`4-33`):** *Audio dictation omitted* (0) • **Part C:** Letter-Tile Anagrams & Definition Match (6) • **Part D:** Possessive `whose` Relative Clauses (4) • **Part E:** `who` / `which` / `whose` Completion (5) • **Part F:** Sentence Word-Order Scrambles & SVG Visual Match (6) |
| **Total** | **51** | Complete non-dictation coverage across Units 7 & 8 |

---

## Keyboard Shortcuts

| Key | Action |
| :--- | :--- |
| `1` – `4` | Select option A, B, C, or D |
| `R` | Play the current question aloud |
| `←` / `→` | Move to the previous or next slide |
| `Enter` | Advance to the next slide |

---

## Usage & Deployment

### Option 1: Direct Offline Sharing (Telegram / WhatsApp / USB)
1. Download `index.html` (or the original `oxford_discover_units7_8_quiz.html`).
2. Send the file directly to students.
3. Have students open the file in Chrome or Safari for full voice synthesis and PNG download support.

### Option 2: Host on GitHub Pages
1. Keep `index.html` and `.nojekyll` in the repository root.
2. Go to **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**, pick `main` and `/ (root)`, and click **Save**.

---

## License & Attribution

* **Code License:** Application code (HTML, CSS, JavaScript, and custom SVG illustrations) is licensed under the [MIT License](LICENSE).
* **Created by:** Mohammad Javad Hassani Nejad (**Teacher Hassani-Nejad**) • Diploma Language Center
* **GitHub:** [@mohammadjavadhn](https://github.com/mohammadjavadhn)

> **Instructional Use Notice:** Assessment prompts and test items are adapted for non-commercial classroom instruction from *Oxford Discover 6* (© Oxford University Press). Textbook content is not covered by the MIT License.