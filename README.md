# Mohammed Aliuddin Hyder: Portfolio

Personal portfolio website for **Mohammed Aliuddin Hyder**, Data Engineer. It showcases data engineering projects, professional experience, certifications, and contact details.

🔗 **Live site:** https://mdaliuddinhyder04.github.io

## Preview

- Animated medallion pipeline (Bronze → Silver → Gold → BI)
- Typing hero animation
- Dark and light theme with a toggle (saved in the browser)
- Responsive layout with a mobile menu
- Scroll progress bar and reveal-on-scroll animations
- Contact form powered by Formspree

## Sections

| Section | Content |
|---|---|
| About | Focus areas, key stats, and current location |
| Experience | Everlytics Data Engineering Bootcamp, SmartInternz, AWS Academy |
| Projects | E-Commerce ETL pipeline, CommerceStream (Kafka), IoT Resource Intelligence, Customer Segmentation |
| Skills | Languages, data platforms, databases, engineering practices, tools, analytics and BI |
| Education | M.Tech CSE (CGPA 9.15/10), B.Tech CSE (CGPA 7.7/10) |
| Contact | Email, LinkedIn, GitHub, resume download, and contact form |

## Tech Stack

- **Markup and styling:** HTML5, CSS3 (custom properties, Grid, Flexbox)
- **Scripting:** Vanilla JavaScript (IntersectionObserver, Fetch API)
- **Fonts:** Google Fonts (Inter, Space Grotesk, JetBrains Mono)
- **Form handling:** Formspree
- **Hosting:** GitHub Pages

No frameworks or build tools are required.

## Project Structure

```
.
├── index.html       # Entire site (HTML, CSS, and JS in one file)
├── resume.pdf       # Downloadable resume (add this yourself)
└── README.md
```

## Running Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/mdaliuddinhyder04/mdaliuddinhyder04.github.io.git
   cd mdaliuddinhyder04.github.io
   ```
2. Add your `resume.pdf` to the project root.
3. Open `index.html` in your browser, or run a local server:
   ```bash
   python -m http.server 8000
   ```
   Then visit http://localhost:8000.

## Deploying to GitHub Pages

1. Create a repository named `mdaliuddinhyder04.github.io` (or any name, if you're using a project page).
2. Push `index.html` and `resume.pdf` to the `main` branch.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, then save.
5. Your site will be live at `https://<username>.github.io` within a few minutes.

## Customization

- **Contact form:** Replace the Formspree endpoint in the `<form id="contact-form">` tag with your own form ID from [formspree.io](https://formspree.io).
- **Colors:** Edit the CSS variables in `:root` (accent colors, background, and text) to change the theme.
- **Content:** Update the sections in `index.html` directly. Projects, experience, skills, and education are each in their own block.
- **Resume:** Replace `resume.pdf` with your latest version.

## Notes

- Theme preference is stored in `localStorage`, so it persists between visits on the same browser.
- The site respects `prefers-reduced-motion` and disables animations for users who request it.

## Contact

- **Email:** mohammedaliuddinhyder04@gmail.com
- **LinkedIn:** [mdaliuddinhyder04](https://www.linkedin.com/in/mdaliuddinhyder04/)
- **GitHub:** [mdaliuddinhyder04](https://github.com/mdaliuddinhyder04)

## License

This project is open source under the [MIT License](LICENSE). Feel free to use it as a template, but please replace the personal content with your own.
