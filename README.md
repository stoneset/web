# valentinderouet.fr

Personal website — [valentinderouet.fr](https://valentinderouet.fr), updates come archaically.

## Stack

- [Hugo](https://gohugo.io/) — static site generator
- [hugo-researcher](https://github.com/ojroques/hugo-researcher) — theme by Olivier Roques

## Local development

```bash
# clone with submodules (theme)
git clone --recurse-submodules https://github.com/StoneSet/web

# start dev server
hugo server
```

Site available at `http://localhost:1313`.

## Build

```bash
hugo build
```

Output in `public/`, serve with Nginx.
