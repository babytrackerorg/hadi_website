# Hadi website

Static public pages for Hadi: privacy policy, terms of use, and account and data deletion, in English, Arabic, and Italian.

## Publishing

1. In this repository's GitHub settings, open **Pages** and select **GitHub Actions** as the source.
2. Push these files to the default branch. The **Publish Hadi website** workflow deploys the site automatically; it can also be started manually from the Actions tab.
3. Open the published site in a private browser window and verify `privacy.html`, `terms.html`, and `account-deletion.html`. Enter the real published privacy and deletion URLs in Google Play, and configure the corresponding URLs in the Hadi app.

The workflow publishes only the five HTML and CSS files named in `.github/workflows/pages.yml`. Add new public assets to that list if needed. Do not put credentials, app source, or private data in this public repository.

Review the policy, developer identity, service providers, retention practices, and translations with a qualified privacy professional before publishing. Account deletion requests are handled manually; publishing the page does not delete accounts.
