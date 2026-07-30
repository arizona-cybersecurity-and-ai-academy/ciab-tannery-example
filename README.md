# Clinic-in-a-Box: Tannery Group

Instructor walkthrough of a Clinic-in-a-Box client engagement, built for the CyberAI
Educator Workshop at the CORE Center, UA Little Rock, 29–30 July 2026.

**Published site:** https://arizona-cybersecurity-and-ai-academy.github.io/ciab-tannery-example/

## What this is

Workshop attendees could not access the CiaB instructor system, so this site walks the same
ground by hand. It takes the Tannery Group client packet and works through what an
instructor sees and what they can build from it.

The site is organized around one question: *what can I do with a client profile to teach
students how to deal with clients from our cyber positioning?* The technical assessment is
the evidence base. The teaching notes are the answer.

Most pages are instructor-facing. The client pages are written so they can be shown to
students; the teaching notes are not, since they give away where the exercises are meant to
hurt.

## Tannery Group is not real

Every person, address, IP, incident, and dollar figure is simulated. The client packet is
generated training material. Public IPs use the `203.0.113.0/24` documentation block
reserved by RFC 5737.

## Source material

The three source PDFs live in `assets/` and come from the Academy's
[supplemental client examples](https://github.com/arizona-cybersecurity-and-ai-academy/ciab-supplemental-client-examples)
repository: the client profile packet, the scan reports, and the security policy set. They
are reproduced unmodified so any summary here can be checked against the original.

## Building

Requires [Quarto](https://quarto.org). PDF output additionally requires a LaTeX toolchain
(`quarto install tinytex`).

```
quarto render          # HTML and PDF
quarto render --to html
quarto preview
```

Output goes to `docs/`, which is gitignored. The site is built in CI and published to the
`gh-pages` branch on every push to `main`, so editing a `.qmd` through the GitHub web
interface is enough to update the published site.

Every page renders to PDF alongside HTML. The link is injected by
`_includes/pdf-link.html`, which derives the PDF path from the current URL rather than
hardcoding it per page.

## AI disclosure

This site was drafted with AI assistance (Claude). Ryan Straight directed the work,
supplied the source material, and reviewed and edited the result. He is responsible for its
accuracy. Commits carry a `Co-Authored-By` trailer where AI drafted substantially.

AI was not used to make any decision about a workshop participant or a student.
