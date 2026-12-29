# ⚡ OneClickFiller

**Your college feedback. Filled in seconds.**

OneClickFiller is a lightweight Chrome extension designed to make repetitive college feedback forms easier to complete. Choose your preferred ratings, select Yes/No responses, add a custom comment, and fill the entire form with a single click.

Built by students of **Amity University**, for students who value their time.

---

## 🚀 What Can It Do?

| Feature | Description |
|---|---|
| 🎯 Quick Ratings | Automatically select ratings from Strongly Agree to Strongly Disagree. |
| 👍 Yes / No Selection | Fill Yes/No questions instantly. |
| 💬 Smart Comments | Add one custom comment to all text fields. |
| ⚡ Auto Submit | Optionally submit the form after filling. |
| 💾 Saved Preferences | Remembers your previous selections using Chrome Storage. |
| 🎨 Modern Interface | Enjoy a vibrant UI with gradients, glass effects, and animations. |
| 🌐 Broad Compatibility | Supports feedback forms using standard HTML radio buttons and labels. |

---

## 🖥️ Platform Compatibility

OneClickFiller is designed primarily for desktop browsers.

| Browser | Support |
|---|---|
| Google Chrome | ✅ Supported |
| Microsoft Edge | ✅ Supported |
| Brave | ✅ Supported |
| Arc | ✅ Supported |
| Opera | ✅ Supported |
| Vivaldi | ✅ Supported |
| Firefox | ⚠️ Temporary add-on via `about:debugging` |
| Safari | ❌ Not supported |

**Operating Systems:** Windows, macOS, Linux, and ChromeOS (where supported).

**Mobile:** Not supported.

---

## 📥 Getting Started

Follow these steps to install OneClickFiller manually:

1. Download `oneclickfiller.zip` from the project website or GitHub repository.
2. Extract the ZIP file to a folder on your computer.
3. Open Chrome and navigate to `chrome://extensions`.
4. Turn on **Developer mode**.
5. Select **Load unpacked**.
6. Choose the extracted folder containing `manifest.json`.
7. Pin OneClickFiller to your browser toolbar.
8. Open your college feedback form and launch the extension.

**That's it!** Configure your responses and click **Fill the Form**.

> **Installation tip:** If you encounter a "Manifest file is missing or unreadable" error, make sure you select the folder that directly contains `manifest.json`.

---

## 🧰 Built With

The project uses a combination of lightweight browser technologies and modern frontend tools.

| Technology | Purpose |
|---|---|
| JavaScript | Extension functionality |
| HTML & CSS | Extension interface |
| Chrome Manifest V3 | Browser extension architecture |
| React 19 | Landing page UI |
| TanStack Start | Web application framework |
| Tailwind CSS v4 | Styling |
| Vite 7 | Development and build tooling |
| Lovable Cloud | Hosting |

---

## 📂 Repository Structure

```text
OneClickFiller/
│
├── extension/
│   ├── manifest.json
│   ├── popup.html
│   ├── popup.css
│   ├── popup.js
│   └── icon.png
│
├── public/
│   └── oneclickfiller.zip
│
├── src/
│   └── routes/
│       └── index.tsx
│
└── README.md
```

---

## ⚙️ Local Development

**Prerequisites**
- Bun installed on your system.
- Git installed on your system.
- Google Chrome for extension testing.

**1. Clone the repository**

```bash
git clone <your-repository-url>
cd OneClickFiller
```

**2. Install dependencies**

```bash
bun install
```

**3. Start the landing page**

```bash
bun run dev
```

**4. Package the Chrome extension**

Whenever you modify files inside the `extension` directory, regenerate the ZIP package:

```bash
cd extension
zip -r ../public/oneclickfiller.zip .
```

**5. Reload the extension**

Navigate to `chrome://extensions`, locate OneClickFiller, and click the reload icon.

---

## 🔒 Responsible Usage

OneClickFiller is intended to simplify repetitive form interactions, not to replace genuine student opinions.

Feedback plays an important role in improving teaching quality and the overall academic experience. Students should select responses that honestly represent their experiences.

The developers are not responsible for misuse, inaccurate submissions, or consequences resulting from automated form filling.

---

## 👨‍💻 About the Project

Created by students of **Amity University** with one simple goal:

**Spend less time filling repetitive forms and more time on things that matter.**

Made with 💜 for the student community.

---

## 📜 License

License information will be added soon.

---

## 🏷️ Repository Information

**Suggested Description:**

A modern Chrome extension that automates repetitive college feedback forms with one-click ratings, Yes/No selections, and custom comments.

**GitHub Topics:**

`chrome-extension` `manifest-v3` `javascript` `productivity` `student-project` `feedback-automation` `amity-university` `browser-extension`