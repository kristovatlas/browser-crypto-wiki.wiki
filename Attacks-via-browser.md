# Cross-site scripting (XSS)

TODO

# window.document

A user clicks a link on your webpage to open a new tab/window with a location that matches the Same Origin. That new tab/window can access (TODO: read/write?) the `document` of the original tab/window, referencing it via `window.opener.document`.

# window.location

## Same-origin modification

A user clicks a link on your webpage to open a new tab/window on the same domain. That new tab/window can access the `location` of the original tab/window, referencing it via `window.opener.location`. It can also access (TODO: read/write?) the `document` of the original tab/window, referencing it via `window.opener.document`.

## Cross-domain modification

Click a link on any page to open a new tab/window. That new tab/window can modify the `location` of the original tab/window, even cross-domain, referencing it via `window.opener.location`.

## Replacement with data: URI

Example: `w.location.replace('data:text/html;.beaver-peak.us/banking_interface/' + spaces + ',' + escape(bank_html));`

See: http://lcamtuf.coredump.cx/switch/

## Mitigation

Always set `rel=noopener` on anchors that could contain external links.

References:
* https://mathiasbynens.github.io/rel-noopener/
* https://news.ycombinator.com/item?id=11553740

# Tabnabbing

A webpage not associated with your website can, after some time has passed after initial load, change its appearance to mimic your login page.

References: 
* http://www.azarask.in/blog/post/a-new-type-of-phishing-attack/
* https://en.wikipedia.org/wiki/Tabnabbing
* http://www.101hacker.com/2011/08/tabnabbing-new-type-of-phishing-attack.html