# Ankitha S N | Portfolio & Resume Website
A responsive, single-page personal portfolio and resume website for Ankitha S N, a Computer Science and Design Engineering student (Class of 2027) focused on full-stack development, cybersecurity and AI/ML.

Built with HTML5, CSS3, JavaScript and Bootstrap 5, with a mint and blue editorial theme, smooth scroll animations and a built-in portfolio chatbot.
Live demo: https://ankithasn22.github.io/Portfolio2005/ 


Table of Contents
Features
Page Sections
Tech Stack
Project Structure
Getting Started
Deploying with GitHub Pages
Customization
Browser Support and Accessibility
Contact
License
Features

Design and theme

Consistent dark-navy, blue and mint colour palette, defined as CSS variables in :root
Space Grotesk for headings and Plus Jakarta Sans for body text, with tuned spacing
Rounded, soft-edged cards, subtle shadows and gradient accents throughout
Smooth gradient transitions between the hero, about and following sections

Interactions and animation

Hero with an animated orbit illustration, floating skill badges and a typewriter role headline
Scroll progress bar, back-to-top button and scroll-spy navigation highlighting
Curtain/mask text reveals and staggered card entrance animations (IntersectionObserver)
Mouse spotlight, 3D tilt on cards and magnetic buttons (desktop only)
Animated stat counters (CGPA, projects, certifications)

Functionality

Project filter chips; clicking a skill chip filters the matching projects
Bootstrap modals for each project and for the internship (with certificate image)
Zig-zag certification roadmap with animated cards
Contact form that opens the visitor's email client with a prefilled message, plus copy-to-clipboard buttons
FAQ accordion
Downloadable PDF resume and print-friendly stylesheet
AI Assistant chatbot: a rule-based, client-side chatbot that answers questions about projects, skills, internship, education, certifications and contact details, and links to the relevant section or modal
Page Sections
Section	Description
Navigation	Sticky, blurred glass navbar with an "Available" status pill and a Chat with AI button
Hero	Left: animated tech illustration with skill badges. Right: highlighted name, typewriter roles, skill tags and CTA buttons
Stats Bar	CGPA, featured projects, certifications and Neo Codeathon finalist
About Me	Portrait, introduction, quick-fact boxes and interest tags
Education and Languages	B.E. in Computer Science and Design (VTU) and spoken languages
Experience	Cybersecurity Internship at Happieloop, with certificate modal
Technical Skills	Programming, Web and Database, and Technologies and Tools
Projects	Safe-Net IDS, Hotel Management System and Word2Vision, each with a detailed modal
Learning Roadmap	Certification timeline (NPTEL, Cisco, Infosys Springboard)
Achievements	Neo Codeathon Top 25, Des|X|ing Club, fest coordination, debate and fine arts
Contact	Left: contact info card. Right: message form
FAQ	Common questions about skills, interests and repositories
Resume Download	PDF download and print buttons, followed by the footer
Tech Stack
Markup and styling: HTML5, CSS3 (custom properties, Grid, Flexbox, clamp() fluid typography)
Framework: Bootstrap 5.0.2 (CDN)
Scripting: Vanilla JavaScript (ES5-compatible, no build step)
Fonts: Google Fonts (Space Grotesk, Plus Jakarta Sans)

No Node.js, bundler or package installation is required.

Project Structure
Resume my html/
├── BootStrap2.html                       # Main portfolio page (HTML, CSS and JS in one file)
├── images/
│   ├── hero-creative-tech.png            # Hero illustration
│   ├── profesional_photo.jpg             # About section portrait
│   ├── internship certficate.png         # Internship certificate shown in modal
│   └── job-ANKITHA_S_N_Resume_ATS.pdf    # Downloadable resume
├── README.md
└── LICENSE                               # MIT License

Tip: For GitHub Pages, rename BootStrap2.html to index.html so it loads at the root URL.

Getting Started
Run locally
bash
# 1. Clone the repository
git clone https://github.com/<your-username>/<repo-name>.git

# 2. Open the project folder
cd "<repo-name>/Resume my html"

# 3. Open the page in your browser
#    Double-click BootStrap2.html, or serve it locally:
python -m http.server 8000
# then visit http://localhost:8000/BootStrap2.html

An internet connection is needed to load Bootstrap and Google Fonts from their CDNs.

Deploying with GitHub Pages
Push the project to your GitHub repository.
Rename BootStrap2.html to index.html (or keep the name and open /BootStrap2.html in the URL).
Go to Settings → Pages.
Under Source, choose the main branch and the folder containing the page, then click Save.
Your site will be live at https://<your-username>.github.io/<repo-name>/ within a minute or two.
Customization

Want to reuse this template for your own portfolio? Edit these parts:

Colours: change the variables at the top of the <style> block (--hero-ink, --hero-blue, --hero-mint, and so on).
Fonts: swap the Google Fonts link and update --font-main and --font-display.
Content: edit the text in each <section> (hero, about, education, projects, certificates, achievements, FAQ).
Typewriter roles: update the roles array in the script.
Projects: duplicate a project-item-col block and its matching modal, then change the data-bs-target and modal id.
Chatbot answers: modify the generateBotReply() function.
Images and resume: replace the files in images/ and keep the filenames, or update the src and href paths.
Contact email: update CONTACT_EMAIL in the script and the mailto: links.
Browser Support and Accessibility
Works in current versions of Chrome, Edge, Firefox and Safari, on desktop and mobile
Fully responsive with overflow protection for small screens
Respects prefers-reduced-motion (animations are disabled)
Semantic HTML, ARIA labels and keyboard-accessible controls
Print stylesheet hides interactive elements and shows content cleanly
Contact

Ankitha S N

Email: ankithasn22@gmail.com
GitHub: github.com/ankithasn22
LinkedIn: linkedin.com/in/ankithasn
License

This project is licensed under the MIT License. See the LICENSE file for details.

MIT License

Copyright (c) 2026 Ankitha S N

Personal content (photos, resume, certificates and project descriptions) belongs to the author. If you reuse the template, please replace it with your own.
