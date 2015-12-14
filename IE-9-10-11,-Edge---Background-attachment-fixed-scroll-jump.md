```js
if(navigator.userAgent.match(/Trident\/7\./)) {
	$('body').on("mousewheel", function () {

		event.preventDefault();
		var wd = event.wheelDelta;
		var csp = window.pageYOffset;
		window.scrollTo(0, csp - wd);
	});

}

if(navigator.userAgent.match(/Edge\/12\./)) {
	$('body').on("mousewheel", function () {

		event.preventDefault();
		var wd = event.wheelDelta;
		var csp = window.pageYOffset;
		window.scrollTo(0, csp - wd);
	});
}
```