Make sure you are using either jQuery or Zepto.  Swiper.js expects your slider container to have certain CSS properties.  You can also check out this [example](http://dh-javascript.github.io/swiper.js/).


**HTML**

	<div id="Pages">
		<ul class="container">
			<li class="page">1</li>
			<li class="page">2</li>
			<li class="page">3</li>
		</ul>
	</div>

**CSS**

	<style>
		html, body { width: 100%; height: 100%; }
		#Pages { width: 100%; height: 100%; overflow: hidden; }
			#Pages .container,
			#Pages .page { float: left; width: 100%; height: 100%; background: #f3f3f3; }
			#Pages .page { list-style: none; }
	</style>

**Javascript**

	<script>
		var s = new Swiper('#Pages', options);
	</script>

## Settings

Below are the default values used in the settings of the framework which can be altered if desired.

	<script>
		var s = new Swiper('#Pages', {
			ease : 0.3,
			swipeMin : 40,
			preventAdvance : false,
			container : '.container',
			frame : '.page',
			frameWidth : false,
			controls : '.control',
			clickEvent : 'click',
			controlsOnly : false,
		});
	</script>

* ease - This is the webkit transition property, and the time it takes for the slide to ease-out when you let go.  Default is 0.3s.
* swipeMin - How many pixel differences between touchMove events for a gesture to be considered a "swipe".  A swipe will trigger the next slide.  Default is 40 (pixels).
* preventAdvance - A function to disable and hide the prev/next controls. 
* container - The element that contains all the slides.  Default markup expects '.container'.
* frame - The selector used for jQuery/Zepto to grab and identify individual pages.  Default is '.page'.
* frameWidth - Lets you set custom frame widths in case your frames are less than the viewport width.
* controls - The selector used for jQuery/Zepto to grab and identify controls.  Default is '.control'.
* clickEvent - The event used to trigger button presses on the controls.  Swiper.js will use 'touchstart' if it is available.  Otherwise default is 'click'.
* controlsOnly (bool) - Only allow progression of the slider to be activated through control clicks/taps.  Turns off swiping when true.
