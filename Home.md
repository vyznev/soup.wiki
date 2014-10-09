Welcome to the SOUP wiki!  Here's some documentation about the SOUP source code, and tips for contributing:

Reading the SOUP source code
============================

Being a user script, the [SOUP source code](https://github.com/vyznev/soup/blob/master/SOUP.user.js) is contained in a single JavaScript file.  (In the future, I might move to a system where the final script file is automatically built out of separate parts, but for now, that's all there is.)

The file is structured roughly as follows:

1. **The metadata block:** This set of comment lines tells userscript managers like GreaseMonkey various things about the script, like what it's called, how and when to run it, and where to find updates for it.

   The SOUP repo also contains a copy of the metadata block in the [SOUP.meta.js](https://github.com/vyznev/soup/blob/master/SOUP.meta.js) file.  This file is used by userscript managers to check for new updates.  To keep it up to date, run the command:

        perl extract-metadata.pl > SOUP.meta.js

   before each commit.  (Someday, I may get around to making this a pre-commit hook.)

2. The license text: SOUP is licensed under the [ISC license](http://opensource.org/licenses/ISC), a simple liberal BSD-style open source license.  The full text of the license is included below the metadata block.

3. Function wrapper and hostname test: Some user script managers automatically run user scripts in a separate local scope.  Some don't, so, just to be sure, the whole SOUP source code is wrapped in an anonymous function.  That way, we can define local variables without having to worry about possibly polluting the window object.

   At the top of the function, we also re-check that the page we're running on is really on a Stack Exchange site.  There are ways to install SOUP on some browsers (notably Opera) that cause the `@match` lines in the metadata block to be ignored, so this double check is necessary to keep it from running on other sites and potentially messing things up.

4. **The fixes:** This is the core of SOUP &mdash; a collection of CSS and JavaScript snippets that each make up a (more or less) self-contained fix for a particular Stack Exchange bug or shortcoming.  See **Adding a new fix** below for a description of the fix entry format.

   The fixes are divided into the following sections by type:

   1. General CSS-only fixes.
   2. Site-specific CSS fixes.
   3. Chat CSS fixes.
   4. General JS fixes (may also contain CSS).
   5. HTTPS-only fixes.
   6. MathJax-related fixes.

5. **Initialization code and utility functions:** Below the fixes themselves, there are a couple of functions named `soupInit` and `soupLateSetup` that take care of setting up the `SOUP` global JS object and the various infrastructure and utility methods in it.  These are documented in more detail below.

6. **Injection code:** The last part of the SOUP source takes care of injecting the CSS and JS code defined above into the page at appropriate points.  This is the only (non-trivial) part of the SOUP code that actually runs inside the user script manager; everything else is injected into the page DOM and runs there, just as if it were a normal part of the page.

Adding a new fix
================

To add a new fix to SOUP, you need to add an entry into the `fixes` list.  A simple fix could look like this:

	fixes.hello_world = {
		title:	"Hello, World!",
		url:	"http://www.example.com/hello_world",
		credit:	"Ilmari Karonen",
		script:	function () {
			$('#content').prepend('<div id="soup-hello">Hello, World!</div>');
		},
		css:	".soup-hello { text-align: center; color: green; border: 1px solid red; margin: 5px 0 }"
	};

Each fix needs a unique identifier (like `hello_world` above).  By convention, the identifiers are based on the URL of the fix, which normally points to a bug report or a feature request describing the issue on [Meta Stack Exchange](http://meta.stackexchange.com) or on one of the per-site metas.

Specifically, the identifier usually is:

* for issues reported on Meta Stack Exchange, `mse` followed by the question ID number of the report (e.g. `mse123456`), or
* for issues reported on one of the per-site metas, the site host name followed by the question ID there (e.g. `math12345` for a report on [Meta Mathematics Stack Exchange](http://meta.math.stackexchange.com)).

The JS object literal encoding the fix may contain the following properties:

* Metadata fields:
  * **`title`**: A descriptive title of the fix; often the title of the bug report or feature request describing the issue being fixed.
  * **`url`**: A URL to a page describing the issue in more detail. Typically a shortcut ("share") URL to the relevant bug report or feature request on Meta Stack Exchange or one of the per-site metas.  The fix ID is typically based on its URL, although this is just a convention.
  * **`credit`**: If the fix is fully or partially based on code written by someone other than the main SOUP devs (currently just me, Ilmari Karonen), this free-form string can be used to give credit where credit is due.

  These metadata fields are not currently used for anything, except to keep the code self-documenting.  (In the future, they might be used e.g. for a control panel allowing users to toggle individual fixes on and off.)  Nonetheless, you should provide at least a title and a descriptive URL for your fix.

* CSS / JS code:
  * **`css`**: A snippet of CSS code in a string, to be injected into the page as soon as it begins to load.  Note that, due to the early injection, CSS rules specified here will normally be overridden by conflicting SE CSS rules of equal precedence; thus, specificity hacks like prepending `body` to selectors may sometimes be necessary.
  * **`script`**: A JavaScript function to be injected to the page and executed using the `StackExchange.ready()` mechanism, after the DOM, jQuery and the Stack Exchange JS framework have finished loading.  (On SE chat, which doesn't have the standard SE JS framework, these scripts are executed using `jQuery.ready()` instead.)  This is where most non-CSS fixes do their work. 
  * **`early`**: Same as `script`, except that any JS code given here will be injected and executed immediately after the `soupInit` function.  Note that this happens *before* the DOM is fully built up and before any page JS is executed.  Thus, pretty much the only useful thing you can do here is attach early event handlers to `window` or `document` to catch events generated while the page is loading.
  * **`mathjax`**: JS code to be injected as a MathJax config script, allowing you to patch MathJax or tweak its settings before the initial math typeset pass.  Note that, at this early stage, jQuery and the SE framework may not be ready yet, so you should use native JavaScript for any DOM manipulation you may need to do here.

* Other supported attributes:
  * **`sites`**: A regular expression which needs to match against `location.hostname` for the fix to be applied.  Useful for site-specific fixes.
  * **`exclude`**: Same as `sites`, except that the fix will *not* be applied if this regexp matches the hostname.  If both `sites` and `exclude` are given and match, `exclude` wins.

At a minimum, a valid fix should contain a title, a URL and at least one of the CSS / JS fields.

SOUP utility functions
======================

The first thing SOUP does, before running any fixes (even early ones), is to define a global `window.SOUP` JS object.  This object contains a number of utility methods that make writing fixes much less tedious.

*TODO: Add documentation here!**