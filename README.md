# N7Day2026

N7 Day 2026 is a personal fan project — a small [Blazor WebAssembly](https://dotnet.microsoft.com/apps/aspnet/web-apps/blazor) (.NET 11) site built around the PLAYERINSIDETV YouTube broadcast.

**Live site:** https://nightotter00.github.io/N7Day2026/

## Tech stack

- **.NET 11 / Blazor WebAssembly** — the app runs entirely in the browser, so the site is fully static and needs no server
- **Bootstrap 5** — bundled in `wwwroot/lib`
- **GitHub Pages** — free static hosting, deployed automatically by GitHub Actions

## Run locally

```bash
dotnet run --project N7Day2026.csproj
```

Open the URL printed in the console (see `Properties/launchSettings.json`).

To produce a static site on disk:

```bash
dotnet publish N7Day2026.csproj -c Release -o _out
```

The static output lands in `_out/wwwroot`.

## Deployment

Every push to `main` runs `.github/workflows/gh-pages.yml`:

1. **`na1307/blazor-github-pages@v4`** restores, builds and publishes the project, then rewrites
   `<base href="/">` to `<base href="/N7Day2026/">` in `index.html` — GitHub Pages serves project sites
   from a subfolder, so every asset and route must resolve under `/N7Day2026/`.
2. **`actions/upload-pages-artifact`** + **`actions/deploy-pages`** publish the result to GitHub Pages.

The repository must use **Settings → Pages → Source = GitHub Actions** for the deploy step to succeed.

`Bluehill.Blazor.GHPages` supplies `gh-pages.js` and `404.html`, which keep deep links working:
refreshing on e.g. `/not-found` makes GitHub Pages serve `404.html`, and that page hands the original
path back to the Blazor router instead of showing an error.

## Project structure

| Path | Contents |
| --- | --- |
| `Components/Pages` | Routed pages: `/` (broadcast), `/not-found` |
| `Components/Layout` | `MainLayout` and the header/navigation shell |
| `wwwroot` | Static assets and the `index.html` entry point |
| `.github/workflows` | CI/CD: build + deploy to GitHub Pages |

## Documentation

- [`DESIGN.md`](DESIGN.md) — design system notes
- [`PRODUCT.md`](PRODUCT.md) — product notes
