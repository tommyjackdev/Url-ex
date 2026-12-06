# Linkscope

Linkscope is a private, browser-based link extraction tool. It finds web links in plain text, HTML, and Markdown, then provides filtering, deduplicating, sorting, copying, and export tools.

## Features

- Extract URLs and bare domains from text
- Recognize Markdown links and HTML `href` attributes
- Detect HTTP, HTTPS, FTP, and email links
- Remove duplicates while preserving source order
- Search and filter extracted links by protocol or text
- Sort results by source order, domain, or URL
- Copy individual links or every extracted link
- Export results as TXT, CSV, or JSON
- Import `.txt`, `.html`, `.md`, `.markdown`, and `.csv` files
- Show link, domain, protocol, and HTTPS statistics
- Run entirely in the browser with no backend or data uploads

## Usage

1. Open `index.html` in a browser or through GitHub Pages.
2. Paste text into the input area, or import a supported text file.
3. Choose extraction options:
   - **Detect bare domains** — find domains such as `example.com` without a scheme
   - **Remove duplicates** — keep only the first occurrence of each URL
   - **Include email addresses** — extract emails as `mailto:` links
4. Select **Extract links**, or press <kbd>Ctrl</kbd>+<kbd>Enter</kbd> (`<kbd>Cmd</kbd>+<kbd>Enter</kbd>` on macOS).
5. Search, filter, sort, copy, or export the results.

## Privacy

Linkscope processes content locally in the browser. It does not upload input text or extracted links to a server.

## Supported formats

- Plain text containing URLs
- HTML containing `href` attributes
- Markdown links such as `[Example](https://example.com)`
- Websites written with `http://`, `https://`, or `ftp://`
- Bare domains and `www` domains when enabled
- Email addresses when enabled

## Export formats

- **TXT** — one extracted URL per line
- **CSV** — URL, domain, protocol, and source type columns
- **JSON** — structured array of extracted link objects

## Browser support

Linkscope works in modern browsers that support JavaScript modules and browser APIs such as `navigator.clipboard`, `URL`, and `Blob`.
