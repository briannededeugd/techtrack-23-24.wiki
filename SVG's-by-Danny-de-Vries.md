## What I learned

The most important things I learned during the SVG lecture were as follows:
1. SVG's aren't made up of pixels, that's why they're resizable and stay sharp.
2. An SVG consists of elements that can be transformed into text, so that it's transferable.
3. An SVG is build-able using HTML-tags.

I decided to try to recreate the 🙁 emoji.

## In practice

```html
<svg>
  <defs>
    <linearGradient id="yellowgradient" x1="0" x2="0" y1="0" y2="1">
      <stop offset="0%" stop-color="#ffffff" />
      <stop offset="50%" stop-color="#fee83a" />
      <stop offset="100%" stop-color="#ef9f13" />
    </linearGradient>
		<linearGradient id="strokegradient" x1="0" x2="0" y1="0" y2="1">
			<stop offset="0%" stop-color="#fede4e" stop-opacity="0.5"/>
      <stop offset="50%" stop-color="#fdb80c" />
      <stop offset="100%" stop-color="#f28303"/>
		</linearGradient>
		<radialGradient id="eyegradient">
			<stop offset="0%" stop-color="#a66706"/>
      <stop offset="100%" stop-color="#7f4304"/>
		</radialGradient>
		<lineargradient id="mouthgradient">
			<stop offset="0%" stop-color="#a66706"/>
      <stop offset="100%" stop-color="#7f4304"/>
		</lineargradient>
  </defs>
	
  <circle class="outercircle" cx="80px" cy="80px" r="60px" fill="#ABABAB" stroke-width="5px";/>
	<ellipse class="eye" cx="57px" cy="70px" rx="7px" ry="12px"/>
	<ellipse class="eye" cx="100px" cy="70px" rx="7px" ry="12px"/>
	<path d="M50 115 C 55 100, 95 100, 105 115" fill="none" stroke="black" stroke-width="3" />
</svg>

<style>
  circle.outercircle {
    fill: url(#yellowgradient);
		stroke: url(#strokegradient);
  }
	
	ellipse.eye {
		fill: url(#eyegradient);
	}
	
	path {
		stroke: url(#mouthgradient);
	}
</style>
```

## The result
<img width="174" alt="Screenshot 2023-11-06 at 15 32 17" src="https://github.com/briannededeugd/techtrack-23-24/assets/92082302/b71e946a-6894-420e-be8a-3f0d9c6d9943">

