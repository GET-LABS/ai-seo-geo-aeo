# SEO GEO AEO Auditor

A Cursor skill from GET AI Labs for auditing public pages for search discoverability, AI retrieval and citation readiness, and direct answer quality. It produces an evidence-linked Markdown report with prioritized fixes and a repeatable check for each fix.

## Use in Cursor

For local testing, extract the package into `~/.cursor/plugins/local/seo-geo-aeo-auditor` so that `plugin.json` is at the root of that folder. Reload Cursor and find the skill under **Customize**. The [Cursor local plugin guide](https://cursor.com/docs/plugins#test-plugins-locally) covers workspace settings that affect discovery.

Ask the Cursor Agent to use the `seo-geo-aeo-audit` skill. Choose a request that matches your scope.

| Scope | Example request |
| --- | --- |
| Focused | Audit `https://example.com/returns` for the question “How do I return an item?” |
| Site sample | Sample the public pages on `https://example.com` for SEO, GEO, and AEO. Focus on product and support pages. |
| Comparison | Compare the public support pages on `https://example.com` and `https://example.org` for the same returns questions. |

Include your audience, target questions, and relevant pages when you know them. The skill uses the native web capabilities available to Cursor and can work from supplied text, HTML, screenshots, or response headers. The package contains no runtime scripts, API keys, or service integrations.

## Local smoke case

In a Cursor Agent chat with the skill available, paste this prompt and fixture together. The expected findings come from the supplied HTML, so the test does not depend on the live site.

````markdown
Use the seo-geo-aeo-audit skill. Run a focused audit for
https://example.com/returns. Use only the HTML below and skip live reads.
Question: How long do customers have to return an order?

```html
<!doctype html>
<html lang="en">
<head>
  <title>Returns policy | Example Store</title>
</head>
<body>
  <main>
    <h1>Returns policy</h1>
    <h2>How long do I have to return an order?</h2>
    <p>You can return an order within 30 days of delivery.</p>
  </main>
</body>
</html>
```
````

Expected report findings:

- **Pass** for the descriptive title and primary heading, citing the supplied elements.
- **Issue** for the missing meta description in the supplied head, with a fix and a way to verify it.
- **Pass** for the direct answer, citing the one-sentence, 30-day answer and its delivery condition.
- **Unverified** for HTTP status, live robots directives, sitemap inclusion, and search index status. The scope should identify the supplied HTML as the only evidence.

## License

[MIT](LICENSE).
