<h1 align="center">Mirsub Khan</h1>

<p align="center">
  <strong>Full-stack Web Developer</strong> · Karachi, Pakistan
</p>

<p align="center">
  I build web apps and browser tools with clear interfaces and practical workflows.
</p>

<p align="center">
  <code>TypeScript</code> · <code>React</code> · <code>Next.js</code> · <code>Tailwind CSS</code>
</p>

<p align="center">
  <strong><a href="https://mkportfolio-dun.vercel.app/portfolio">Portfolio</a></strong>
  &nbsp;·&nbsp;
  <a href="https://github.com/Terminator-stack?tab=repositories">Repositories</a>
  &nbsp;·&nbsp;
  <a href="https://mkportfolio-dun.vercel.app/contact">Contact</a>
</p>

## Featured repository

### [Developer Portfolio](https://github.com/Terminator-stack/mkportfolio)

A Next.js portfolio with a typed project catalog and a static route for each case study. Adding a project to the catalog adds its route at build time.

```ts
export function generateStaticParams() {
  return PROJECTS.map((p) => ({ slug: p.slug }));
}
```

[Live site](https://mkportfolio-dun.vercel.app/) · [View the route code](https://github.com/Terminator-stack/mkportfolio/blob/main/src/app/portfolio/%5Bslug%5D/page.tsx#L13-L15) · [Run it locally](https://github.com/Terminator-stack/mkportfolio#run-locally)

## Browser projects

| Project | What you can do |
| --- | --- |
| **[CV Craft](https://cv-craft-rho.vercel.app/)** | Build a résumé and preview it as you edit. [Case study](https://mkportfolio-dun.vercel.app/portfolio/cv-craft) |
| **[FileX](https://fiile-x.vercel.app/)** | Convert files, rotate PDF pages, and export them as images. [Case study](https://mkportfolio-dun.vercel.app/portfolio/fiile-x) |
