Import the module in the site's configuration, and have the pages render `head/css` of module-css-bundler and `footer/js` of module-js-bundler:

```yaml
module:
  imports:
    - path: github.com/faetools/module-auto-complete
```

Then give an input its suggestions, in a script of the site such as `assets/js/search.js`:

```js
document.addEventListener("DOMContentLoaded", function () {
	const fruits = ["Apple", "Apricot", "Banana"];

	new autoComplete({
		selector: "#search",
		minChars: 1,
		source: function (term, suggest) {
			term = term.toLowerCase();
			suggest(fruits.filter(function (f) { return f.toLowerCase().includes(term); }));
		},
		onSelect: function (event, term, item) { console.log("picked", term); },
	});
});
```

`source` may call `suggest` later, once a server has answered. The other options, such as `delay` and `renderItem`, are at the top of [the script](assets/js/auto-complete.js).

- One `autoComplete` serves one input. Where its selector matches several, only the last gets suggestions, so make one for each.
- A suggestion is put into the page as HTML. Escape what a visitor or another site wrote.
