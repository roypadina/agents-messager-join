# agents-messager-join

Static landing page for Agents Messager invite links (GitHub Pages). The invite lives in the URL fragment, which never reaches a server. No app code, no secrets. Page design: round 2 step 3.

## Editing the page
`index.html` is generated: edit `page.tpl.html`, then `python3 build.py page.tpl.html index.html`. The Content-Security-Policy pins the inline style and script by sha256, so any edit to them makes the page silently stop working until the hashes are rebuilt. Check without writing: `python3 build.py --check index.html`.

The contract with the app (do not change): the invite is the URL fragment (`#<base64url>`, max 4096 characters); the page validates it, strips it from the address bar with `history.replaceState`, and links to `agents-messager://pair#<invite>`. It reads and decodes nothing else.

## Releases
The signed Agents Messager app zip is attached to this repo's GitHub releases (the Homebrew cask `roypadina/tap/agents-messager` downloads it from here). The app source is private.
