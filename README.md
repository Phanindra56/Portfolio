# Phanindra Dokku — Portfolio

Personal portfolio website for **Phanindra Dokku**, Full Stack Software Engineer (Java · Spring Boot · React · Next.js · TypeScript) with 5+ years building Java / Spring Boot microservices, REST APIs and React / Next.js front ends for financial services, retail and B2B e-commerce.

## Sections

- **Home** – intro with rotating skill highlights
- **About** – summary, core skills and contact details
- **Skills** – key technologies
- **Resume** – experience at HD Supply, Walmart and DXC Technology (client: Prudential Financial), plus education
- **Projects** – personal projects with links to their GitHub repositories
- **Certifications** – AWS Cloud Practitioner, Spring Boot (Udemy), NPTEL R Programming
- **Contact** – email, phone and downloadable resume

## Built with

- HTML5, CSS3 and SCSS (compiled with Prepros, see `prepros-6.config`)
- Bootstrap
- jQuery with Owl Carousel, Magnific Popup, AOS, Waypoints and animateNumber
- Icon fonts: Font Awesome, Ionicons, Icomoon, Flaticon, Open Iconic
- Google Fonts (Poppins)

## Project structure

```
index.html        # The whole site (single page)
css/              # Compiled styles and vendor CSS
scss/             # SCSS sources (style.scss + Bootstrap partials)
js/               # Site script (main.js) and vendor libraries
lib/              # Additional vendor libraries
fonts/            # Icon fonts
images/           # Photos, project thumbnails, backgrounds
resume/           # Downloadable resume (Phanindra_Dokku.pdf)
```

## Run locally

It's a static site, so no build step is needed to view it:

```bash
git clone https://github.com/Phanindra56/portfolio.git
cd portfolio
python3 -m http.server 8000
# open http://localhost:8000
```

Opening `index.html` directly in a browser also works.

## Updating content

- Text for every section lives in `index.html`.
- To update the resume, replace `resume/Phanindra_Dokku.pdf` with a file of the same name.
- If you edit `scss/style.scss`, recompile it to `css/style.css` (Prepros or any Sass compiler).

## Contact

- LinkedIn: [linkedin.com/in/phanindra-dokku](https://www.linkedin.com/in/phanindra-dokku/)
- GitHub: [github.com/Phanindra56](https://github.com/Phanindra56)
- Email: phanindradokku@gmail.com
