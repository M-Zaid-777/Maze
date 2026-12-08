# Maze Logistics Website

A small static website for Maze Logistics, with Dutch-language company and service content. The pages use HTML, CSS, Bootstrap, and local images.

**Live site:** [Open Maze Logistics](https://m-zaid-777.github.io/Maze/)

## Pages and features

- A homepage, company information page, and service overview.
- A quote request page at `raq.html`, currently marked as under development. It has no request form yet.
- Shared navigation, branding, and visual assets.

## Project files

- `index.html` is the homepage.
- `about.html` contains company information.
- `services.html` describes the services.
- `raq.html` is the supplied request page.
- `assets/` contains shared site resources.

## Run it locally

From the repository folder, start a static web server with `python -m http.server 8000`, then open `http://localhost:8000`. Keep the `assets/` folder beside the HTML pages.

## Hosting

The site is deployed with GitHub Pages from the `main` branch and repository root. It has no backend runtime.

## Known limitations

- The quote request page is a placeholder. To accept quote requests, it still needs a form and a submission service. The footer already offers email, phone, and WhatsApp contact links.
- Bootstrap, Bootstrap Icons, and jQuery load from third-party CDNs. The embedded map also requires an internet connection.

## License

No license file was included with the project. Confirm ownership and asset permissions before redistributing it.
