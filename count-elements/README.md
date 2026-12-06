# count-elements

Counts how many paragraphs (or any tag you choose) are on the active page and shows the total as a notification.

Edit the selector in `querySelectorAll("p")` to count something else.

Open a page in a browser tab beside `count-elements.ts` (split the pane, so both show), focus
`count-elements.ts`, and press `Cmd-Shift-R`.

Declares `// @permissions page-js sites=*`, because counting runs in any page, so the first run asks for
approval once.
See [this example in the docs](https://www.tranquillabs.dev/docs/example-count-elements/).
