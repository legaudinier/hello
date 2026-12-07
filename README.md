# Lindsay Gaudinier — Resume & Portfolio (`hello`)

A lightweight, accessible, single-file HTML5 and CSS3 personal resume and portfolio website hosted on GitHub Pages with zero external dependencies.

🔗 **Live Site:** [legaudinier.github.io/hello](https://github.io)

## ✨ Features

- **Zero Dependencies:** Built entirely with semantic HTML5 and modern CSS3—no frameworks, bundlers, or external stylesheets required.
- **Accessibility First (WCAG AA):**
  - High-contrast color palette (`#6300A6` accent on `#ffffff` background) meeting WCAG AA contrast standards.
  - Keyboard-accessible skip-to-main-content link (`.skip-link`) and clear focus rings (`#0284c7`).
  - Respects user motion preferences via `@media (prefers-reduced-motion: reduce)`.
  - Structured semantic landmarks and anchor navigation (`Experience`, `Skills`, `Education`, `Presentations`, `Personal`).
- **Self-Contained Assets:** Uses an inline SVG data-URI favicon (`LG`) so the entire page loads in a single HTTP request.
- **Print- & Mobile-Ready:** Responsive layout designed for both screen reading and clean resume printing.

## 📑 Sections Included

- **Header & Contact:** Quick links to email, [GitHub](https://github.com), and [LinkedIn](https://linkedin.com), plus section jump links.
- **Experience:** Career history spanning Technical Lead & Staff Software Engineer at Premier Inc., Senior Software Engineer at Medpricer / Conductiv, and Fullstack Software Engineer at Hook 42.
- **Skills:** Categorized technical stack across Languages, Frameworks & Libraries, Architecture & Practices, and Tools & Cloud.
- **Education:** B.A. in History (*cum laude*, with Distinction) from UC Santa Barbara and Computer Science coursework at Chabot College.
- **Presentations & Speaking:** Conference talks from GovCon, Stanford Drupal Camp, BadCamp, and Drupal North with links to slides, recordings, and code repositories.
- **Community & Personal:** Volunteer leadership, personal projects ([Data Visualization](https://github.com) and [Swim Workout Generator](https://github.com)), and U.S. Masters Swimming achievements.

## 🛠️ Tech Stack

- **Markup:** Semantic HTML5
- **Styling:** CSS3 (Custom Properties, Responsive Layout, Reduced-Motion & Print Media Queries)
- **Hosting:** GitHub Pages

## 🚀 Local Development

Because there is no build step, you can preview the site locally in seconds:

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd hello
   ```

2. **Open in your browser:**
   - Open `index.html` directly in any browser, or
   - Serve locally via Python:
     ```bash
     python3 -m http.server 8000
     ```
     Then visit `http://localhost:8000`.

## 🎨 Customization

All theme colors and typography are managed via CSS custom properties in `:root`:

```css
:root {
  --bg-color: #ffffff;
  --surface-color: #f8fafc;
  --text-primary: #0f172a;
  --text-secondary: #334155;
  --accent-color: #6300A6;
  --accent-hover: #450073;
  --border-color: #cbd5e1;
  --focus-ring: #0284c7;
}
```

## 📄 License

© 2026 Lindsay Gaudinier. Built with semantic HTML5 and CSS.
