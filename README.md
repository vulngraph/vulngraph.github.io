# Vulngraph website

The public website for [Vulngraph](https://github.com/vulngraph/vulngraph), an open-source
self-hosted security graph for your cloud, for product security, cloud security, and detection and response.

The product documentation lives at [docs.vulngraph.ai](https://docs.vulngraph.ai/).
Product bugs and feature requests belong in the
[application repository](https://github.com/vulngraph/vulngraph/issues).

## Development

The website is static HTML and CSS. It has no package manager, application server,
analytics, third-party fonts or client-side JavaScript. A cached star-count image from
Shields.io displays the application repository's GitHub stars. That is the only external
image request; the logo and product screenshots are served locally.

```sh
python3 scripts/check-site.py
python3 -m http.server 8000 --directory site
```

Open `http://localhost:8000`. Edit files under `site/`. Product screenshots use the
application's bundled synthetic demo; they are not customer screenshots. The homepage's
relationship illustration is an explanatory diagram, not live telemetry. Its mobile layout
uses readable HTML labels. The product image links to the complete, uncropped screenshot.

## Publishing

GitHub Pages deploys the `site/` directory after the checks pass on `main`.
Pull requests run the same link, asset and metadata checks without deployment credentials.
Manual publication is restricted to `main`. Custom domains are configured in Pages settings;
DNS validation and an issued certificate are required before enforcing HTTPS.

Keep product claims tied to shipped functionality and link measured performance to its
workload, resources and limits. See the application [capabilities](https://docs.vulngraph.ai/capabilities/),
[sizing evidence](https://docs.vulngraph.ai/performance/sizing/) and
[roadmap](https://github.com/vulngraph/vulngraph/blob/main/ROADMAP.md).

Apache-2.0. This site uses the Vulngraph project's original branding and demo screenshots.
