# ZenRoom Landing

Marketing and information site for **ZenRoom**, the IoT comfort-monitoring service for coworking spaces by **SenseWork**. It explains what the product measures (noise and temperature), who it is for, and how to get the apps.

**Live site:** https://grupo03-iot.github.io/zenroom-landing/

## Page sections

| Section | Anchor | Content |
| --- | --- | --- |
| Hero | `#home` | Value proposition, Android app download, demo request by email, link to the web app |
| Solution | `#solution` | What ZenRoom measures and how it works |
| Spaces | `#spaces` | Member and manager perspectives, plus an interactive sample room finder |
| Mobile app | `#mobile-app` | Android download (latest release of `zenroom-mobile-app`) and app screenshots |
| Product video | `#about-product` | Link to the product video on YouTube |
| Privacy | `#privacy` | Sound is processed on the device; no audio is recorded or transmitted |
| Contracting | `#plans` | One commercial agreement with SenseWork per coworking site |
| FAQ | `#faq` | Searchable questions filtered by topic |
| Contact | `#contact` | Demo requests arranged by email |
| Footer | | Prototype terms and links to the project's social profiles |

The room finder uses sample data. The page does not show live readings, take reservations or store visitor data.

## Tech

- HTML5 and CSS3, no build step.
- Vanilla JavaScript in `app.js`: room filters, FAQ search, tabs, mobile menu and the terms dialog.
- English and Spanish (`en` / `es`) through an in-page dictionary in `app.js`, switched with the language button in the header.

## Run locally

No dependencies are needed. Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Deployment

GitHub Pages publishes the `main` branch from the repository root. Merging a pull request into `main` updates the live site.

## Project structure

```
index.html            Page markup and metadata
styles.css            Styles
app.js                Interactivity and EN/ES translations
favicon.png / .svg    Site icons
sensework-logo.png    SenseWork logo
img/screens/          Mobile and web app screenshots
```

## Related repositories

Part of the [Grupo03-IOT](https://github.com/Grupo03-IOT) organization: `zenroom-web-app`, `zenroom-mobile-app`, `zenroom-embedded-app`, `edge-api` and `cloud-api`.

## Conventions

- Feature branches with pull requests into `main`.
- [Conventional Commits](https://www.conventionalcommits.org/) for commit messages.
- [Semantic Versioning](https://semver.org/) for releases.
