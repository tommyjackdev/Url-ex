# Linkscope Help

## Quick start

Paste or type content into the **Input text** box, then select **Extract links**. You can also press <kbd>Ctrl</kbd>+<kbd>Enter</kbd>. On macOS, use <kbd>Cmd</kbd>+<kbd>Enter</kbd>.

## What Linkscope recognizes

### Web URLs

The extractor recognizes links beginning with:

- `http://`
- `https://`
- `ftp://`
- `www.`

### Bare domains

With **Detect bare domains** enabled, text such as `example.com/docs` is normalized to `https://example.com/docs`.

### HTML

HTML links are detected through `href` attributes:

```html
<a href="https://example.com">Example</a>
```

### Markdown

Markdown links are recognized:

```markdown
[Example](https://example.com)
```

### Email addresses

Enable **Include email addresses** to recognize addresses such as `person@example.com`. Emails are exported as `mailto:person@example.com`.

## Extraction options

### Detect bare domains

Controls whether domains without a protocol are included. Disable it to keep only explicit protocols and `www` links.

### Remove duplicates

Removes repeated URLs, preserving the first match. A duplicate in the statistics section means that the app found repeated occurrences in the source text.

### Include email addresses

Adds detected email addresses to the result list.

## Importing files

Select **Import file** and choose a `.txt`, `.html`, `.htm`, `.md`, `.markdown`, or `.csv` file. The file contents are loaded locally into the input box and extracted automatically.

## Searching and filtering

Use the result search field to match URLs or domain names.

Use **All types**, **HTTPS**, **HTTP**, or **Email** to limit results by protocol.

Use the sorting menu to display results:

- in source order
- alphabetically by domain
- alphabetically by complete URL

## Copying

Select **Copy** beside an individual result to copy that URL.

Select **Copy all** to copy every currently extracted URL, regardless of the active search or filter.

## Exporting

Select **Export**, then enter `txt`, `csv`, or `json` at the format prompt.

- TXT creates one URL per line.
- CSV creates a spreadsheet-compatible table.
- JSON creates an array containing URL, domain, protocol, and source type fields.

## Keyboard shortcut

- <kbd>Ctrl</kbd>+<kbd>Enter</kbd> — extract links
- <kbd>Cmd</kbd>+<kbd>Enter</kbd> — extract links on macOS

## Troubleshooting

### A link was not found

Check that the link contains a recognized protocol or a complete domain name. For example, use `example.com` instead of only `example`.

### A bare domain was not found

Enable **Detect bare domains** before extraction.

### A link is missing punctuation

Trailing punctuation is cleaned from common URL matches, but unusual URLs containing parentheses or punctuation may require manual verification.

### Copying is blocked

If automatic clipboard access is unavailable, some browsers block it for local or restricted pages. Serve the page over HTTPS or open it through a local web server.

## Security

Linkscope does not fetch or validate the destination of links. Extracted URLs should be reviewed before opening, especially shortened links or URLs from untrusted sources. The app deliberately uses the browser's safe link attributes when opening results.
