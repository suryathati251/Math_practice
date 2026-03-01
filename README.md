# 🌟 Math Stars — Kids Math Practice App + Printable Worksheets

A fun, colorful math practice web app for kids and students from **4th Grade through 12th Grade**, plus **SAT Prep**!

## ✨ Features
- 🎓 **7 Grade Levels** — 4th, 5th, 6th, 7th, 8th, 12th Grade + SAT Prep
- 📚 **8 Topics per grade** — covering curriculum-aligned math skills
- ⏱️ **Timed Quizzes** — 30 seconds per question keeps things exciting
- 🏆 **Score Tracking** — scores saved locally so you can track progress
- 🥇 **Badges & Rewards** — earn Gold Star Master, Star Achiever, and more
- 🎉 **Confetti Celebration** — for scores 80% and above!
- 🖨️ **Printable Worksheets** — 20-question PDFs for every topic (with Answer Keys!)
- 📱 **Works on phones and tablets**

## 🖨️ Printable Worksheets

Every topic can generate a ready-to-print **Worksheet** and **Answer Key** PDF — right inside the browser, no Python or extra tools needed!

- Click any grade → tap **🖨️ Print Worksheets**
- Choose a topic and click **📄 Worksheet** or **✅ Answer Key**
- A fresh PDF with **20 randomly generated questions** downloads instantly
- Questions are different every time — unlimited unique worksheets!

> **Note:** The `generate_worksheets.py` script is no longer needed. PDF generation is now built directly into the app using [jsPDF](https://github.com/parallax/jsPDF).

## 📚 Topics by Grade

| Grade | Topics |
|-------|--------|
| 4th | Multiplication, Division, Fractions, Addition, Subtraction, Place Value, Area & Perimeter, Word Problems |
| 5th | Decimals, Fractions, Multiplication, Division, Geometry, Order of Operations, Volume, Percentages |
| 6th | Ratios, Integers, Expressions, Percentages, Area, Statistics, Fractions, Decimals |
| 7th | Algebra Basics, Negative Numbers, Proportions, Probability, Geometry, Percentages, Expressions, Inequalities |
| 8th | Linear Equations, Slope, Pythagorean Theorem, Systems, Exponents, Functions, Geometry, Scientific Notation |
| 12th | Trigonometry, Logarithms, Polynomials, Sequences, Statistics, Complex Numbers, Exponents, Pre-Calc |
| SAT | Heart of Algebra, Problem Solving, Data Analysis, Advanced Math, Geometry, Word Problems, Inequalities, Functions |

## 🚀 How to Use

### Option 1: Open directly
Just open `index.html` in any web browser — no setup needed!

### Option 2: GitHub Pages (share with family!)
1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Set source to `main` branch, `/ (root)` folder
4. Your app will be live at `https://yourusername.github.io/math-stars/`

## 📁 Files
```
math-stars/
├── index.html      ← The entire app (single file — just this is enough!)
└── README.md       ← This file
```
> No `worksheets/` folder needed — PDFs are generated on-demand in the browser!

## 🛠️ Built With
- Vanilla HTML, CSS & JavaScript — no frameworks needed
- Google Fonts (Baloo 2 + Nunito)
- localStorage for score persistence

---
Made with ❤️ for the family!
