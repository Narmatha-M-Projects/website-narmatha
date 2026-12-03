# Narmatha M: Portfolio Website

A personal portfolio website presenting my experience in software quality engineering and test automation, selected projects, education, skills and contact details.

🔗 **Live site:** https://narmatha-m-projects.github.io/Personal-Portfolio-Website/ 

## Features
- Responsive single-page layout
- Sections for experience, projects, education, skills and contact
- Scroll-based animations and smooth navigation
- Contact form with server-side validation (PHP mail handler)
- Direct email and LinkedIn contact links
- Mobile orientation adjustments

## Tech Stack

| Area | Technology |
|---|---|
| Markup and styling | HTML5, CSS3, Bootstrap |
| Behaviour | JavaScript, jQuery |
| Animation | ScrollReveal, Waypoints, Counter-Up |
| Backend | PHP (contact form mail handler only) |

No application framework or build system is used. It is a static site served by a web server.

## Project Structure

```
index.html             Main portfolio page (styles and some responsive behaviour are inline)
photo.png              Profile image
assets/
  css/                 Bootstrap and template stylesheets
  fonts/               Icon and slider fonts
  images/              Page and template images
  js/                  jQuery, Bootstrap and UI helper scripts
  send_mail.php        PHP email handler
README.md              Project description
```

## How It Works
1. The browser loads `index.html`, which defines the sections and main styling.
2. Inline JavaScript adjusts the layout for mobile orientation.
3. `assets/js/custom.js` handles scrolling and animation behaviour.
4. When the contact form is submitted, `assets/send_mail.php` validates the name, email and message fields before attempting to send the email.

## Run Locally

Serve the repository root as static files:

```bash
git clone https://github.com/Narmatha-M-Projects/website-narmatha.git
cd website-narmatha
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

### Contact form (optional)
The contact form needs a PHP-capable server and a working mail configuration. To test it locally:

```bash
php -S localhost:8000
```

Without mail configured, the form will validate input but the email will not be sent. Set the recipient address in `assets/send_mail.php` before deploying.

## Deployment
- **Static hosting only** (for example GitHub Pages): everything works except the contact form, so use the email and LinkedIn links instead.
- **PHP hosting:** upload the whole repository to enable the contact form.

## Contact
- 📧 Email: narmathaofficial18@gmail.com
- 💼 LinkedIn: [Narmatha M](https://linkedin.com/in/narmatha18)
- 🐙 GitHub: [Narmatha-M-Projects](https://github.com/Narmatha-M-Projects)

## Acknowledgements
Built on a Bootstrap-based template, with jQuery, ScrollReveal, Waypoints and Counter-Up for UI behaviour.
