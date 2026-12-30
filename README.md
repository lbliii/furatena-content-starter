# Furatena Railway content starter

This repository contains adopter-owned public content and presentation
configuration for the Furatena Railway template (0.10.1). It does not
contain the Furatena application or require a Python package.

1. Create a public repository from this directory.
2. Edit Markdown below `app/content/` and commit it.
3. Set the Railway template's `FURA_CONTENT_REPOSITORY` to the HTTPS clone URL.
4. Pushes can call the authenticated refresh endpoint by configuring the
   `FURATENA_REFRESH_URL` and `FURATENA_REFRESH_TOKEN` repository secrets.
   Pull requests validate the complete site without credentials. Pushes to
   main validate only when neither secret is configured. A partial setup or a
   manual refresh without both secrets fails.

The `main` ref is the normal content channel. Maintainers of the conformance
fixture also keep a `conformance-v2` tag so the template harness can prove
update and rollback behavior.

## Check your theme locally

With Furatena 0.10.1 installed, run `fura --app-root app build --full` and
`fura --app-root app check --content-only --warnings-as-errors` from the
repository root. The site uses the packaged Docs layout and Vanilla skin.
Edit the homepage links and content mounts in `app/docs.yaml`.
