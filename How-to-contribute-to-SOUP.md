So you've found an issue that you think could be fixed in SOUP?  Here's what you should do:

1. **Report it.**  There's no point in fixing something in SOUP that hasn't already been reported to the Stack Exchange devs.  The ultimate goal of SOUP is to make itself unnecessary, by getting SE to fix all the issues it currently works around.  That might never happen, because there will always be new bugs, but it's what we aim for.

   Also, the standard SOUP [[fix ID scheme|Adding a new fix]] pretty much requires every fix to have a report on meta.SE (or one of the per-site metas) describing the issue it fixes.  I consider this a feature.

2. **Make sure it's fixable.**  SOUP can only fix issues on the client side, in browsers that support user scripts.  Issues specific to the server-side behavior of the Stack Exchange sites, the iOS / Android apps, or browsers that don't support user scripts (IE and most mobile browsers), are probably not fixable in SOUP.

3. Do you think you can [[write the fix yourself|Adding a new fix]]?  If so, great!  Keep reading...  Otherwise, **add the issue to the [wish list](http://stackapps.com/a/4489).**

4. **[[Write the fix.|Adding a new fix]]**  Most user script managers will let you edit an installed user script locally, so that's one easy way to do it.  Or you can clone the [SOUP repo](https://github.com/vyznev/soup) from GitHub and work from there.

   (Tip: you can install user scripts from `file://` URLs, although for Chrome / Tampermonkey you first need to grant Tampermonkey access to `file://` URLs in Chrome extension preferences.)

5. **Test it.** Once you get your fix working, try it out on different sites, on different parts of the site, in different browsers, in normal and mobile view mode, logged in and out, over HTTP and HTTPS, with or without MathJax, in SE chat, on Area 51, on the stackexchange.com portal, etc.  Just try to think of any oddball circumstances where your fix might break, and test them.

6. **Submit it.** If your code is on GitHub, you can file a [pull request](https://github.com/vyznev/soup/pulls).  If not, just find some place to post the code and let me know about it.

## Tips for writing fixes

**Code defensively.**  The SOUP code runs in a diverse and changing environment.  Try to make as few assumptions about it as you can, and try to make sure that, if your assumptions fail, the code will fail gracefully.  For example:

* Try to make your CSS / jQuery selectors as specific as possible, so they won't accidentally match something unintended.
* Don't apply your fix to pages that don't need it. If your fix only needs to run on specific sites, specify it in the metadata.  If it only applies to certain pages on the site, check `location.pathname` in your code.
* Normal fix JS code *can* assume that jQuery is available.  However, the `StackExchange` object may not be, or it may be a stripped-down version.  Check for it.
* Use `try` liberally, and log exceptions instead of letting them propagate out of your code.  Note that SOUP fix code is automatically wrapped in a `try` block, but you still need to do this yourself for things like event handlers and callbacks.

**Use the [[SOUP helper methods|SOUP utility functions]].**

**Become familiar with the Stack Exchange JS code** and the features it provides, especially those exposed via the `window.StackExchange` object.  Note that the un-minified source code can be accessed by replacing the host name `cdn.sstatic.net` in the script URL with `cdn-dev.sstatic.net`, [like this](http://cdn-dev.sstatic.net/Js/full.en.js).