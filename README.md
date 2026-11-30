<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/vchris5/vchris5/main/assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/vchris5/vchris5/main/assets/banner-light.svg">
  <img src="https://raw.githubusercontent.com/vchris5/vchris5/main/assets/banner-light.svg" width="100%" alt="Christian Sabia, front-end developer for design systems and accessible interfaces. A diagram traces one color through three design token tiers, from a violet primitive to the semantic token color.action.primary to the component token button.background, ending in a Save changes button.">
</picture>

I build React component libraries, design token systems and accessible interfaces. I'm based in the New York City area.

The banner follows your GitHub theme. Switch between light and dark and the primitive changes, while the semantic and component tokens stay the same.

## Current work

I'm a Front-End Developer at KwikKart, where I build the front end of two products: a retail web app and the shopper interface of a smart shopping cart. The code is private, so here is its shape:

| Area | What I build |
| --- | --- |
| Retail web app | A Next.js 16 and React 19 app with a library of 20 components on Base UI and Tailwind CSS 4, documented in 152 Storybook stories |
| Smart cart interface | A React 19 app with 30 Storybook-documented components on React Aria and Tailwind CSS 4, routed with TanStack Router and running in a Wails desktop shell |
| Design tokens | 148 color primitives feeding 429 theme tokens in the web app and 136 in the cart, each in light and dark. The CSS is generated from Figma variable exports, and in the web app CI fails when the committed CSS drifts from them |
| Accessibility | Component behavior follows the W3C ARIA patterns and IBM's Carbon guidance. In the web library every story runs as an axe-core test in Chromium, and a WCAG 2.2 AA violation fails CI |
| Testing | More than 400 Playwright end-to-end tests on the web app, story tests in a real browser on both products, visual regression checks in Chromatic, and line-coverage floors of 95% for the library and 91% for the app |
| CI | Pipelines I built for both apps. The web app runs nine checks on each push to main, including a dependency audit and secret scanning |
| Design to code | 42 Figma Code Connect templates that tie components to their Figma source |

## Tools I use

React, TypeScript, Next.js, Tailwind CSS, Base UI, React Aria, TanStack Router and Query, Storybook, Chromatic, Style Dictionary, Figma variables and Code Connect, Playwright, Vitest and GitHub Actions.

## Contact

Reach me on [LinkedIn](https://www.linkedin.com/in/christian-sabia-2206a8239/).
