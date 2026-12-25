# Schykle's Stuff

A minimalist Linktree-style homepage hosted on GitHub Pages at **https://schykle.com**, set in [Inter](https://rsms.me/inter/) with automatic light/dark mode and matching ambient gradient styling from [Schykle's Blog](https://blog.schykle.com).

## Adding or Editing Links

Open `index.html` and add, edit, or reorder `<li>` entries inside `<ul class="link-list">`:

```html
<!-- Example Link -->
<li>
  <a class="link-card" href="https://example.com" rel="me">
    <span class="link-icon" aria-hidden="true">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
        <path d="M10 13a5 5 0 0 0 7.54.54l3-3a5 5 0 0 0-7.07-7.07l-1.72 1.71"/>
        <path d="M14 11a5 5 0 0 0-7.54-.54l-3 3a5 5 0 0 0 7.07 7.07l1.71-1.71"/>
      </svg>
    </span>
    <span class="link-body">
      <span class="link-label">Example</span>
      <span class="link-url">example.com</span>
    </span>
    <svg class="link-arrow" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
      <path d="M5 12h14"/>
      <path d="m12 5 7 7-7 7"/>
    </svg>
  </a>
</li>
```

Push to `main` and GitHub Actions deploys the updated site automatically.

## Local Preview

```bash
python3 -m http.server 8000
```

Open `http://127.0.0.1:8000/`.

## GitHub Pages Setup

1. Create a repository on GitHub (for example, `Schykle/Schykle.github.io` or `Schykle/homepage`) and push the `main` branch.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **GitHub Actions**.
4. Under **Custom domain**, enter `schykle.com` and save (the `CNAME` file in this repository already declares it).
5. Once DNS propagates and GitHub issues the certificate, enable **Enforce HTTPS**.

## Cloudflare DNS Setup for `schykle.com`

At Cloudflare DNS for `schykle.com`, add the GitHub Pages apex records (keep proxy status set to **DNS only / gray cloud** while GitHub provisions HTTPS):

| Type | Name | Content / Value | Proxy status |
| --- | --- | --- | --- |
| `A` | `@` | `185.199.108.153` | DNS only |
| `A` | `@` | `185.199.109.153` | DNS only |
| `A` | `@` | `185.199.110.153` | DNS only |
| `A` | `@` | `185.199.111.153` | DNS only |
| `AAAA` | `@` | `2606:50c0:8000::153` | DNS only |
| `AAAA` | `@` | `2606:50c0:8001::153` | DNS only |
| `AAAA` | `@` | `2606:50c0:8002::153` | DNS only |
| `AAAA` | `@` | `2606:50c0:8003::153` | DNS only |

Optional redirect for `www.schykle.com`:

| Type | Name | Target | Proxy status |
| --- | --- | --- | --- |
| `CNAME` | `www` | `schykle.github.io` | DNS only |

## Customization

- **Links & title:** edit `index.html`.
- **Colors, spacing, typography, and animations:** edit `assets/style.css`.
- **Social preview image:** replace `assets/og-default.png` (recommended `1200×630`).
