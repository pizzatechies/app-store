# Hosting an app inside the store

Most listings link to an app that lives somewhere else (its own repo, GitHub Pages site or domain).
If an app is a **static web build** (plain HTML/CSS/JS, or the output of `npm run build` for
React, Vue, Svelte, Flutter web and so on), you can also host it right here, and it will be served at:

```
https://apps.pizzatechnologies.dpdns.org/apps/<app-id>/
```

## Steps

1. Build the app so it uses **relative paths**. For example, with Vite set `base: './'`;
   with Flutter run `flutter build web --base-href /apps/<app-id>/`.
2. Copy the build output into a folder here named after the app's `id`, for example `apps/pizza-stack/`.
   It must contain an `index.html`.
3. In `data/apps.json`, point the app's first link at the folder:

   ```json
   "links": [
     { "label": "Play now", "url": "apps/pizza-stack/" }
   ]
   ```

4. Run `node scripts/validate.mjs`. It checks that `apps/pizza-stack/index.html` exists.
5. Commit and push. GitHub Pages publishes it with the rest of the store.

Hosted apps open in the same tab, at the store's address. Apps that need a server or database
(APIs, logins, payments) should be deployed on their own host and listed with an external link instead.
