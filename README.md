# Technical documentation page — CSS Grid

A documentation page for CSS Grid: a fixed contents list and one long, sectioned guide with code samples.

Live: https://menna-allah-dev.github.io/technical-documentation-page/

## Where it comes from

The page started as the freeCodeCamp Responsive Web Design "Technical Documentation Page" project, completed on 12 December 2023. The structure is the original work: a contents sidebar, sections with headings, lists and code blocks.

The content was rewritten. The original was freeCodeCamp's JavaScript documentation, reproduced from MDN; this version is an original guide to CSS Grid written for the page, with its own examples.

## What was fixed from the original

- The sidebar used `position: fixed` with a 300px width and the content was pushed with `margin-left`. On a narrow screen the text was clipped. It is now a CSS Grid layout with a sticky sidebar, and a single column below 820px.
- Section links now land below the top edge instead of under it.
- A skip link, visible focus styles, and an `h1` were added.
- Code blocks scroll horizontally instead of stretching the page.

## Stack

Plain HTML and CSS. No dependencies. Open `index.html` in a browser, or serve the folder with `python3 -m http.server`.
