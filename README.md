<div align="center">

# 📖 علم الصرف — Arabic Verb Conjugation (Gardan) & Trilingual Translation Engine
### *Interactive Dars-e-Nizami (نصاب الصرف) Learning Platform: Arabic • Urdu • English*

[![Live Demo](https://img.shields.io/badge/🚀_Live_Demo-Start_Learning_Now-10B981?style=for-the-badge)]([https://aliahmad-92.github.io/Arabic-Verbs-Gardan---With-Urdu-And-English/](https://aliahmad-92.github.io/Arabic-Verbs-Gardan---With-Urdu-And-English/))
![Abwab](https://img.shields.io/badge/Arabic_Abwab_(ابواب)-125-0EA5E9?style=for-the-badge)
![Gardans](https://img.shields.io/badge/Gardans_Per_Baab-36-8B5CF6?style=for-the-badge)
![Seeghas](https://img.shields.io/badge/Total_Seeghas_(صیغہ)-52%2C325-F59E0B?style=for-the-badge)
![Languages](https://img.shields.io/badge/Languages-Arabic_%7C_Urdu_%7C_English-EC4899?style=for-the-badge)

**Master Arabic Morphology (*Ilm-us-Sarf*) and learn how to accurately translate any Arabic *Gardan* and *Seegha* into both Urdu and English.**

[🌐 Launch Live Web App]([https://aliahmad-92.github.io/Arabic-Verbs-Gardan---With-Urdu-And-English/](https://aliahmad-92.github.io/Arabic-Verbs-Gardan---With-Urdu-And-English/)) • [📚 Curriculum Overview](#-8-step-structured-curriculum) • [📊 Dataset Architecture](#-massive-morphological-dataset) • [💻 Local Setup](#-how-to-run-locally)

</div>

---

### 🎯 About the Project

In traditional **Dars-e-Nizami** scholarship, **علم الصرف (*Ilm-us-Sarf* — Arabic Morphology)**, famously taught through **نصاب الصرف (*Nisab-us-Sarf*)**, forms the backbone of understanding how Arabic root letters transform into rich shades of meaning, tense, voice, and mood. 

While traditional students learn to translate Arabic verb forms (*Seeghas*) into Urdu, bridging that classical knowledge directly into **accurate English translation** can be challenging. This project solves that gap by combining:
1. **8 Progressive Urdu Lessons** teaching the core rules and patterns of translating Arabic *Gardans* into English.
2. **A Comprehensive Interactive Database of 53,250 Conjugated Forms (*Seeghas*)** across **125 Arabic *Abwab***, with instant **Arabic, Urdu, and English** translations for every single form.

---

### 🌐 Instant Access (GitHub Pages)

No installation, database setup, or configuration required. Click the link below to open the application directly in your browser and start learning immediately:

👉 **[Click Here to Launch the Live App](https://aliahmad-92.github.io/Arabic-Verbs-Gardan---With-Urdu-And-English/)**

---

### 📊 Massive Morphological Dataset

Every single verb root and *Baab* is systematically conjugated and mapped across three languages:

| Metric | Count / Details | Description |
| :--- | :---: | :--- |
| **Arabic Abwab (ابواب)** | **125** | Comprehensive coverage of *Thulathi Mujarrad*, *Mazeed Feeh*, and irregular patterns |
| **Gardans per Baab** | **36** | Complete morphological tables (*Mazi, Mudari, Amr, Nahi, Active, Passive, etc.*) |
| **Total Seeghas (صیغہ)** | **53,250** | Fully indexed and searchable conjugated Arabic verb forms |
| **Supported Languages** | **3** | **Arabic** (Original Script) • **Urdu** (Classical Dars-e-Nizami Translation) • **English** (Modern Equivalent) |
| **Custom Typography** | **2 Fonts** | Bundled `Arabic.woff` and `Urdu.woff` for crisp, authentic Nastaliq and Naskh rendering |

---

### 📚 8-Step Structured Curriculum

Designed in **Urdu** for clarity and depth, the built-in curriculum (`Lesson-01.md` to `Lesson-08.md`) guides learners step-by-step from foundational concepts to fluent English translation of complex Arabic verb forms:

| Lesson File | Focus & Learning Objective |
| :--- | :--- |
| **`Lesson-01.md`** | Introduction to *Ilm-us-Sarf* (*Nisab-us-Sarf*) & the core structure of Arabic *Seeghas* |
| **`Lesson-02.md`** | Understanding Person (*Ghā'ib, Hādir, Mutakallim*), Gender, and Number in English |
| **`Lesson-03.md`** | Translating Past Tense (*Al-Fi'l Al-Māḍī* — فعل ماضی) patterns accurately into English |
| **`Lesson-04.md`** | Translating Present & Future Tense (*Al-Fi'l Al-Muḍāri'* — فعل مضارع) nuances |
| **`Lesson-05.md`** | Active (*Ma'rūf* — معروف) vs. Passive (*Majhūl* — مجہول) voice transformations |
| **`Lesson-06.md`** | Negation (*Nafi* — نفی) and Emphasis (*Ta'keed* — تاکید) forms in English syntax |
| **`Lesson-07.md`** | Imperative (*Amr* — امر) and Prohibitive (*Nahi* — نہی) translation rules |
| **`Lesson-08.md`** | Advanced *Abwab* nuances, derived forms (*Mazeed Feeh*), and practical synthesis |

---

### ✨ Key Features

* **⚡ Zero-Latency Lookup across 53,250 Seeghas:** Instant filtering and navigation across all 125 *Abwab* and 36 *Gardans* powered by `all_gardans.json`.
* **🌍 Side-by-Side Trilingual Clarity:** View the Arabic *Seegha*, its classical Urdu translation, and its exact English grammatical translation together.
* **🖋️ Authentic Embedded Typography:** Includes custom web fonts (`Arabic.woff` & `Urdu.woff`) so Arabic diacritics (*Harakat*) and Urdu script render cleanly on every device without requiring system font installations.
* **📖 Built-In Markdown Lesson Reader:** Seamlessly study all 8 structured Urdu lessons directly inside the interface.
* **🚀 100% Static & Lightweight:** Pure HTML, CSS, JavaScript, and JSON—runs effortlessly on GitHub Pages or offline on any device.

---

### 📁 Project Structure

```text
Gardan/
├── index.html          # Main interactive web interface & search/display engine
├── all_gardans.json    # Complete database of 125 Abwab, 36 Gardans/Baab (52,325 Seeghas)
├── Arabic.woff         # Custom Arabic font for crisp Harakat & script rendering
├── Urdu.woff           # Custom Urdu Nastaliq font for authentic readability
├── Lesson-01.md        # Curriculum Lesson 1 (Urdu)
├── Lesson-02.md        # Curriculum Lesson 2 (Urdu)
├── Lesson-03.md        # Curriculum Lesson 3 (Urdu)
├── Lesson-04.md        # Curriculum Lesson 4 (Urdu)
├── Lesson-05.md        # Curriculum Lesson 5 (Urdu)
├── Lesson-06.md        # Curriculum Lesson 6 (Urdu)
├── Lesson-07.md        # Curriculum Lesson 7 (Urdu)
├── Lesson-08.md        # Curriculum Lesson 8 (Urdu)
└── README.md           # Project documentation
