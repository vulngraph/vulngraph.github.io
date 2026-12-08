# Vulngraph website

The public website for [Vulngraph](https://github.com/vulngraph/vulngraph), an open-source
self-hosted security graph for your cloud, for product security, cloud security, and detection and response.

The product documentation lives at [docs.vulngraph.ai](https://docs.vulngraph.ai/).
Product bugs and feature requests belong in the
[application repository](https://github.com/vulngraph/vulngraph/issues).

## Where the page lives

The page is edited in the application repository, under
[`website/`](https://github.com/vulngraph/vulngraph/tree/main/website), in the same pull request as
the feature it describes. It is static HTML and CSS with no package manager, application server,
analytics, third-party fonts or client-side JavaScript.

## Publishing

The Website workflow in this repository checks out `website/` from the application repository's
`main` branch every hour, runs its checks and deploys it to GitHub Pages when it has changed. Run the
workflow by hand to publish straight away. Each deployment writes the commit it published to
`/version.txt`, and the application repository fails a daily check if the live site falls behind.
Custom domains are configured in Pages settings.

Apache-2.0. This site uses the Vulngraph project's original branding and demo screenshots.
