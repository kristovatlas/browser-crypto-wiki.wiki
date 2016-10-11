# Cross-site scripting (XSS)

TODO

# Same-origin modification of other tabs

Suppose the following:
* You have one two pages on the Same Origin, //example.com/A.html and example.com/B.html
* An attacker controls content in //example.com/A.html, e.g. by stored or reflected XSS

Then:

* The attacker controlled page (A.html) can open the page not vulnerable (B.html) and modify its DOM.
* If the attacker controlled page (A.html) is opened by the page not vulnerable (B.html), the controlled page can modify the original page's DOM.

As an example, see: https://github.com/kristovatlas/browser-crypto-wiki/tree/master/example-001

References:
* http://security.stackexchange.com/questions/80306/how-does-the-same-origin-policy-apply-between-browser-tabs

# window.document

A user clicks a link on your webpage to open a new tab/window with a location that matches the Same Origin. That new tab/window can access (TODO: read/write?) the `document` of the original tab/window, referencing it via `window.opener.document`.

# window.location

## Same-origin modification

A user clicks a link on your webpage to open a new tab/window on the same domain. That new tab/window can access the `location` of the original tab/window, referencing it via `window.opener.location`.

References: 
* https://mathiasbynens.github.io/rel-noopener/

## Cross-domain modification

Click a link on any page to open a new tab/window. That new tab/window can modify the `location` of the original tab/window, even cross-domain, referencing it via `window.opener.location`.

References:
* https://mathiasbynens.github.io/rel-noopener/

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