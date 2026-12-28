<a href="https://kiem.build/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Kiemlabs/kiem/main/brand/kiem-dark.svg">
    <img alt="Kiem" src="https://raw.githubusercontent.com/Kiemlabs/kiem/main/brand/kiem.svg" width="216">
  </picture>
</a>

# Start with HTML. Grow from there.

[Kiem](https://github.com/Kiemlabs/kiem) builds static HTML by default. Write a page in `.kiem` or Markdown, add state to one component, or render a single route on Node or Cloudflare.

[Try it in your browser](https://play.kiem.build/) · [Read the docs](https://kiem.build/docs/) · [See the releases](https://github.com/Kiemlabs/kiem/releases)

## Your first page

Use Node.js 22.18 or newer. Choose **minimal** and let the installer install dependencies.

```sh
npm create kiem my-site
cd my-site
npm run dev
```

Open `src/pages/index.kiem`. Add this inside `<main>` and click the button in your browser.

```html
<div data-state='{"count":0}'>
  <output data-value="count" aria-label="Count">0</output>
  <button type="button" data-on-click="count++">Add one</button>
</div>
```

Run `npm run kiem -- why / --js` to see which code now ships to the browser. Remove the counter and run it again to compare.

## Explore Kiem

| I want to… | Start here |
| --- | --- |
| Build my first site | [Getting started](https://kiem.build/docs/getting-started/) · [Meetup tutorial](https://kiem.build/guide/) |
| Work in my editor | [VS Code extension](https://marketplace.visualstudio.com/items?itemName=kiem-build.kiem) · [CLI reference](https://kiem.build/docs/cli/) |
| Handle a form or deploy a site | [Working examples](https://github.com/Kiemlabs/kiem/tree/main/examples) · [Deployment guide](https://kiem.build/docs/deployment/) |
| Contribute | [Framework](https://github.com/Kiemlabs/kiem) · [Website and docs](https://github.com/Kiemlabs/kiem/tree/main/site) · [Playground](https://github.com/Kiemlabs/kiem/tree/main/apps/playground) |

Found a bug? [Open an issue](https://github.com/Kiemlabs/kiem/issues/new) with a small example, your Kiem version and what you expected to happen.

[![Sponsor ElianCodes on GitHub](https://img.shields.io/badge/Sponsor-ElianCodes-143d30?logo=githubsponsors&logoColor=ea6d9e&labelColor=253e35)](https://github.com/sponsors/ElianCodes)
