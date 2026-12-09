# Bluenib

**A CV that reads well to people and to parsers.**

**Live:** [bluenib.app.bluenetwork.dev](https://bluenib.app.bluenetwork.dev/)

Bluenib is a CV and portfolio builder for graduates, job seekers, developers and designers. You
write your CV once, switch between templates without losing a word, export a PDF that applicant
tracking systems can read, and share a web version with a portfolio page of its own.

> This repository is a showcase: screenshots and an overview of the product. The source code is
> kept in a private repository.

![The editor: a form on the left and the live A4 preview on the right](screenshots/editor.png)

## Why it exists

A CV has two readers. The first is software: an applicant tracking system that extracts the text
from the PDF and decides whether a person ever sees it. The second is that person, who gives it a
few seconds. Most CV tools serve one reader at the expense of the other. Word templates look right
on one machine and fall apart on the next; designed templates put text inside images and columns
that parsers cannot follow; plain text survives the parser and loses the human.

Bluenib keeps content and presentation apart. A CV is stored as a validated document, and every
template is a view of that document. The editor preview and the exported PDF are rendered by the
same component, so what you see is what gets printed, and the text in the PDF is real text that a
parser can select and read in order.

## Features

- **One CV, fifteen templates.** Every template is a view of the same document, so switching never
  loses a word. Each template is checked to produce a PDF whose text a parser reads in order.
- **Turkish and international formats.** The Turkish format adds a photo and the personal details
  Turkish employers expect; the international one leaves them out. Headings and dates follow the
  CV's language.
- **Advice while you write.** Plain-language rules point out a missing date, a profile that is too
  long, or a role with no measurable result.
- **Fixes and translation.** Capitalization, spacing and the spelling of technology names are fixed
  for free. The Pro plan adds AI-assisted spelling and grammar checks and full Turkish ↔ English
  translation, each change reviewed line by line before it is applied.
- **ATS check.** Upload any PDF or Word CV and get a percentage score with the reason behind every
  lost point, plus the keywords a job post asks for that the CV is missing.
- **Sharing and portfolio.** Publish a CV at its own link, with an optional password and view
  counts, and a portfolio page with your projects. Visitors can report a page; admins review it.
- **Bilingual interface.** The site, the panel, server messages and account emails all switch
  between English and Turkish. Light and dark themes.
- **Admin panel.** Customers, plans, templates, PDF exports, reports, audit log, mail settings, and
  AI usage tracked against a hard monthly budget that can never be exceeded.

## Screenshots

|                                                         |                                                                     |
| ------------------------------------------------------- | ------------------------------------------------------------------- |
| ![The landing page](screenshots/landing.png)            | ![Dashboard with three CVs](screenshots/dashboard.png)              |
| The landing page                                        | Your CVs                                                            |
| ![Template gallery](screenshots/templates.png)          | ![ATS check report](screenshots/ats-check.png)                      |
| Fifteen templates, each with its own structure          | ATS check with a job post match                                     |
| ![A public portfolio page](screenshots/portfolio-public.png) | ![AI usage and budget in the admin panel](screenshots/admin-ai-usage.png) |
| A public portfolio, linked to the shared CV             | AI usage against the monthly budget                                 |
| ![The editor in Turkish](screenshots/editor-tr.png)     |                                                                     |
| The panel in Turkish                                    |                                                                     |

## Security

- Two-factor authentication required for admins; admin accounts can only be created from the
  server command line, never through the website.
- Admin sessions end after 30 idle minutes.
- Rotating sessions with refresh token reuse detection.
- Password hashing with argon2 and strength checks on sign-up.
- Rate limiting, CSRF protection and strict security headers.
- Uploaded files and exports are served only through short-lived signed links.
- Every admin action is written to an audit log.

## Tech stack

| Layer          | Technology                                                        |
| -------------- | ----------------------------------------------------------------- |
| Frontend       | React, TypeScript, TanStack Query, React Router, dnd-kit, Motion  |
| API            | Node.js, Express, zod, Prisma                                     |
| Background     | BullMQ workers, Playwright for PDF rendering                      |
| Data           | PostgreSQL 16, Redis 7, S3-compatible object storage              |
| Documents      | pdf.js and mammoth for reading uploaded CVs, sharp for images     |
| Infrastructure | Docker Compose behind a Cloudflare tunnel, nightly backups        |

## Source code

The source code is not public. If you would like to know more about the project or see a walkthrough,
feel free to reach out through my [GitHub profile](https://github.com/betulaydurmuss).

## Author

Designed and built by [Betülay Durmuş](https://github.com/betulaydurmuss).

© 2026 Betülay Durmuş. All rights reserved.
