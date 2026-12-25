# image-src-intercept

A Next.js experiment that rewrites image URLs in the browser by patching the `src` setter on `HTMLImageElement`. Components keep using plain `<img src="...">`, and every URL passes through one function first. That is useful when, for example, media URLs need to be swapped for secure ones across an existing app.

https://github.com/mayank992/image-src-intercept/assets/53047918/f3e3fed9-8713-4b91-a5bd-96ecd8c1061f

## How it works

In the demo, every image starts with `src="/invalid-image.png"`, which returns a 404. [`setupSecureMedia`](scripts/setupSecureMedia.ts) then does two things:

1. **Images added later:** it replaces the native `src` setter with one that rewrites the URL before calling the original.
2. **Server-rendered images:** these are already in the HTML, so their `src` was never set from JavaScript. The script finds each one and runs `img.src = img.src`, which sends it through the patched setter.

## Limitations

- The browser may request a server-rendered image's original URL before the script runs. The image ends up correct, but the wasted request can't be avoided this way.
- Only the `src` property is patched. `srcset`, `setAttribute("src", ...)` and CSS background images are not intercepted.

## Getting started

```bash
yarn
yarn dev
```

Or run a production build:

```bash
yarn build
yarn start
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

In development the setup effect runs twice, because of React Strict Mode.
