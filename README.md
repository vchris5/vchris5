<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/vchris5/vchris5/main/assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/vchris5/vchris5/main/assets/banner-light.svg">
    <img src="https://raw.githubusercontent.com/vchris5/vchris5/main/assets/banner-light.svg" width="100%" alt="Christian Sabia, front-end developer for design systems and accessible interfaces. A diagram traces one color through three design token tiers, from a violet primitive to the semantic token color.action.primary to the component token button.background, ending in a Save changes button.">
  </picture>
</p>

I'm a front-end developer in the New York City area. I build React component libraries, design token systems and accessible interfaces.

## Current work

I'm a Front-End Developer at KwikKart, where I build the front end of two products: a retail web app in Next.js 16, and the shopper interface of a smart shopping cart, a React 19 app that runs in a Wails desktop shell. The code is private, so here is a summary.

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/vchris5/vchris5/main/assets/numbers-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/vchris5/vchris5/main/assets/numbers-light.svg">
    <img src="https://raw.githubusercontent.com/vchris5/vchris5/main/assets/numbers-light.svg" width="100%" alt="Current work in numbers: 50 React components, 300 Storybook stories, 565 design tokens, 42 Figma Code Connect templates, more than 400 end-to-end tests, and WCAG 2.2 AA checked in CI.">
  </picture>
</p>

- **Component libraries.** 20 components for the web app on Base UI and 30 for the cart on React Aria, in React 19 and Tailwind CSS 4. Together they are documented in 300 Storybook stories.

- **Design tokens.** 148 color primitives feed 429 theme tokens in the web app and 136 in the cart, each in light and dark. The CSS is generated from Figma variable exports, and in the web app CI fails when the committed CSS drifts from them.

- **Accessibility.** Component behavior follows the W3C ARIA patterns and IBM's Carbon guidance. In the web library every story runs as an axe-core test in Chromium, and a WCAG 2.2 AA violation fails CI.

- **Testing and CI.** I built the pipelines for both apps. The web app runs nine checks on each push to main, including more than 400 Playwright end-to-end tests, Chromatic visual regression, secret scanning and a dependency audit. Line coverage cannot drop below 95% for the library or 91% for the app. Both apps also run their Storybook stories as browser tests.

- **Design to code.** 42 Figma Code Connect templates tie components to their Figma source.

## Tools

React, TypeScript, Next.js, Tailwind CSS, Base UI, React Aria, TanStack Router and Query, Storybook, Chromatic, Style Dictionary, Figma variables and Code Connect, Playwright, Vitest and GitHub Actions.

## Contact

The code and Storybook are private, and I'm glad to talk through how they are built. Reach me on [LinkedIn](https://www.linkedin.com/in/christian-sabia-2206a8239/).

---

The graphics follow your GitHub theme. In the banner, switching between light and dark changes the primitive, while the semantic and component tokens stay the same.
