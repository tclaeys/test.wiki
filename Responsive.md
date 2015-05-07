#Responsive

##Introduction


##HTML5
- Use HTML5 doctype.

		<!DOCTYPE html>

- Use proper semantic HTML5 markup. It's recommended to use a strict heading hierarchy structure (Single H1), using the legacy (X)HTML document outline approach.

        <!-- Not recommended: HTML5 heading hierarchy --->
		<section>
			<h1>First header</h1>
		</section>
		<section>
			<h1>Second header</h1>
		</section>

       	<!-- Recommended: strict heading hierarchy --->
		<section>
			<h1>First header</h1>
		</section>
		<section>
			<h2>Second header</h2>
		</section>

- Use only those parts of HTML5 that are unobtrusive and have fall backs.

##Mobile first
- Make sure your pages are mobile-friendly and touch zooming is enabled, by using the following tag in the head:

		<meta name="viewport" content="width=device-width, initial-scale=1">

- Design for mobile first, and organize your UI code accordingly.
- Only load the relevant resources that are required for the rendering the page within the (visible) view port.  Use lazy-load techniques sparingly.

##Responsive images

Images needs to be fluid and adaptive. For each break point an optimized resolution of the image needs to be delivered. This will increase performance, as lower resolution images can be delivered to for example mobile devices.

Until all mayor browsers are supporting the HTML5 native`<picture>` and `srcset` elements, it's recommended to use Picturefill (v1) as solution to implement responsive images. Picturefill is a clientside solution, meaning that the correct image will be loaded via JavaScript based on media queries. No server side Device Capability detection is required for this approach. 

	<span data-picture data-alt="A giant stone face at The Bayon temple in Angkor Thom, Cambodia">
	    <span data-src="small.jpg"></span>
	    <span data-src="medium.jpg"     data-media="(min-width: 400px)"></span>
	    <span data-src="large.jpg"      data-media="(min-width: 800px)"></span>
	    <span data-src="extralarge.jpg" data-media="(min-width: 1000px)"></span>
	
	    <!-- Fallback content for non-JS browsers. Same img src as the initial, unqualified source element. -->
	    <noscript>
	        <img src="small.jpg" alt="A giant stone face at The Bayon temple in Angkor Thom, Cambodia">
	    </noscript>
	</span>


##Feature detection
- Use feature detection over using browser sniffing techniques.
- Use CSS conditional classes technique in order to support old IE versions. 



