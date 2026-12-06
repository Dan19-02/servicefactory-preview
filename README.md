# ServiceFactory preview

ServiceFactory's public pages as one HTML file with no server behind it: the landing page, onboarding and the sign-in page. There is no sample data, and nothing you type leaves your browser.

- Open it: https://dan19-02.github.io/servicefactory-preview/
- Start a project: https://dan19-02.github.io/servicefactory-preview/#/start

In the real app, the last step of onboarding and the sign-in page email you a link. The preview has no server to send one, so they say so instead. The client workspace and the owner console need the server, so they are not in the preview, and the older link to `#workspace` opens the landing page.

This repository holds only the built page (`index.html`), generated with `npm run build:preview -w @sf/web` from a private repository.
