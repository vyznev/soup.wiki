The `window.SOUP` global object created by SOUP has a number of useful properties and methods for writing fixes, which are listed below.

Note that this "API" is not set in stone, and may be changed in future SOUP versions.  Thus, while these properties and methods can technically be accessed from outside SOUP, some caution should be exercised if doing so.  (Of course, the SE JavaScript API that SOUP heavily leans on is also subject to change without warning, so...)

BTW, checking for the existence of `window.SOUP` is the recommended way of detecting whether SOUP is enabled on a page, should you wish to do so for some reason.

> **FIXME:** This page is incomplete.  There are still plenty of utility methods left to document.

## Informational properties

These properties should generally be considered read-only, although there's nothing actually stopping you from changing them.  Most of these properties are available to all fix JS code, but a few are only defined during the late setup stage, and so are not available to code running in the `early` or `mathjax` phases.

A lot of useful information can also be found in the non-SOUP `window.StackExchange` global object, especially under `StackExchange.options`.  Note that, in some cases (like on chat), this object may not be available, or may lack some of its usual features.  If your fix code requires it, make sure to check for its existence first.

### `SOUP.isChat`

True if this page is on Stack Exchange chat (i.e. on chat.stackexchange.com, chat.meta.stackexchange.com or chat.stackoverflow.com), false otherwise.  Useful for enabling features that only apply to chat, or that should not be applied to chat.

For fixes that *only* need to run on chat (or that should never run on chat), you should use the `sites` and `exclude` [[Adding a new fix#Metadata fields|fix metadata fields]] instead.  When writing fixes that should run on both chat and the Q&A sites, keep in mind that the JavaScript environment differs in many ways.

### `SOUP.isMeta`

True if this page is on a meta site (either meta.stackexchange.com or one of the per-site metas).  As with `SOUP.isChat`, restricting fixed to or excluding them from meta sites is better done with [[Adding a new fix#Metadata fields|fix metadata]], but this property can still be useful for toggling meta-specific features inside a fix.

### `SOUP.isMobile` (set in late setup)

True if this page is using the mobile web view.  Note that mobile mode may be toggled on a per-site basis.

### `SOUP.isBeta` (set in late setup)

True if this SE site is in (public or private) beta.  Useful for fixes that are specific to the meta design, or which only apply to users with specific privileges (together with `SOUP.userRep`), since the rep thresholds are lower on beta sites.  However, note that rep thresholds are actually customizable on a per-site basis, and some graduated sites may also have lowered thresholds for some privileges.

### `SOUP.userRep` (set in late setup)

The current user reputation, as indicated in the top bar, or zero if the user is not logged in.  Not (currently) updated on live rep changes, although in principle that might be possible.

## General utility methods

### `SOUP.log( ... )`

A simple wrapper around `console.log()`, originally introduced for compatibility with old Opera versions, where `window.console` might not always be available.  May be deprecated in the future, but for now, might as well use it.  Like `console.log()`, this method can accept multiple arguments; if you wish to log some data that's not a string, don't concatenate it to a string, but pass it as a separate argument.

### `SOUP.try( key, code, args )`

Runs the function `code` with the arguments given in the array `args` inside a `try` block.  If an exception occurs, it is caught and logged (using `SOUP.log()`).  The `key` string is included in the logged error message to identify the piece of code where the error occurred (since line numbers are often unreliable with dynamically injected scripts like SOUP fixes).

This method is used internally by SOUP to execute all script JS code, with the fix ID as the key.  Thus, a single crashed fix will not break the rest of SOUP (or the whole page).  Most SOUP utility methods that accept callback functions also invoke them using this method.  If your script includes some asynchronous callback code that runs in a context that doesn't already catch and log exceptions, it's highly recommended that you either use `SOUP.try()` or implement your own error handling with a `try` / `catch` block.

## Internal methods

These methods are mostly intended for internal use by the SOUP framework.  You could call them yourself, but there's generally little point in doing so.

### `SOUP.ready( key, code )`

Adds the function `code` to an internal queue (`SOUP.readyQueue`), to be executed (via `SOUP.try()`) when the DOM and jQuery (and the Stack Exchange framework, if available on the page) have loaded.  Used internally by SOUP to run fix JS code; you probably don't need to call this yourself (except maybe from an `early` fix).  Note that the keys should be unique.

### `SOUP.runReadyQueue()`

Actually runs the functions queued using `SOUP.ready()`.  Invoked via `StackExchange.ready()`, or, if not available, `jQuery.ready()`.  Don't call this yourself.