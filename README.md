# Golio – Frontend Assessment

This project is a responsive frontend implementation based on a desktop-only Figma design.  
The goal of this assessment is to evaluate layout accuracy, responsiveness decisions, HTML/CSS skills, and effective use of AI tools.

---

## 🔗 Project Overview

- Desktop-first design provided via Figma
- Mobile-first implementation approach
- No backend integration
- Static/mock data only
- Focus on clean UI, responsiveness, and reasoning

---

## 🛠 Tech Stack

- HTML5
- CSS3 (Flexbox & Grid)
- No JavaScript (except browser default behavior)
- No CSS frameworks (pure CSS)

---

## 🚀 How to Run the Project

1. Clone or download the repository
2. Open the project folder
3. Open `index.html` in any modern browser (Chrome, Edge, Firefox)

_No build steps or dependencies required._

---

## 📱 Responsiveness Decisions (Mobile-First)

Since the design was desktop-only, the following assumptions were made:

### Mobile (≤768px)
- All sections stack vertically
- Navigation links are hidden
- Decorative elements (yellow arrow) are hidden
- Text wraps naturally for readability
- No horizontal scrolling

### Tablet (768px – 1024px)
- Two-column layouts where applicable
- Cards displayed in 2 columns
- Balanced spacing maintained

### Desktop (≥1024px)
- Layout closely matches the Figma design
- Multi-column grids enabled
- Full navigation visible

---

## 🤖 AI Usage (Mandatory)

AI tools (ChatGPT) were used during development for:
- Understanding layout structure
- Planning mobile-first responsiveness
- Generating initial HTML/CSS structure
- Refining spacing and alignment

All prompts, iterations, and manual changes are documented in  
👉 `prompts/prompts.md`

---

## ✍️ AI vs Manual Work

### AI-Generated
- Initial section structure (Hero, Services, Projects, etc.)
- Base CSS grid and flex layouts
- Responsive breakpoint suggestions

### Manually Edited / Improved
- Pixel-level spacing adjustments
- Alignment fixes to match images
- Responsive edge cases
- Cleanup of unused or conflicting styles
- Visual accuracy improvements

---

## 🔧 Improvements With More Time

1. Add JavaScript-based interactions:
   - Slider functionality (Testimonials, Team section)
   - Mobile hamburger menu
2. Improve accessibility:
   - ARIA labels
   - Better contrast & keyboard navigation

---

## 📂 Project Structure

