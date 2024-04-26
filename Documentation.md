## Contents
1. [Basic Usage](#basic-usage)
1. [How It Works](#how-it-works)
1. [Configuration](#configuration)

## Basic Usage
The entire implementation can be found in the `index.html` of the root repository, found between lines `11` to `61`.
## How It Works
We first create a base `form-container` to hold our entire widget, which is then populated with a `rating-container` which holds all the "rating arch". 

Each slice of this "rating arch" is a `div` containing a `radio`, `label` and `image`. Each `div` has it's own specific underlying rating css element that rotates it to the exact position, allowing the arch to be cohesive and for the "pop-out" animation to extend in the correct orientation.  Each slice also contains javascript to update the middle text on both a hover or a click of the `div`.

The aforementioned middle text is updated with javascript functions:

```javascript
function hoverRatingDiv(targetDiv, labelText){ }
function clickRatingDiv(targetDiv, labelText){ }
```
These two have similar functionality, and at a most general level take in a `targetDiv` and a `labelText` given by said `div`. We then find the `js-text-rating` element containing the middle text, and update it with the incoming `labelText`.

`clickRatingDiv` goes a step further, and adds the functionality of "graying out" the other slices that are unselected by updating their brightness values. 

Finally we have some
```javascript
function _putBackClickedText(targetDiv, prevClickedText, pTag){ }
```
Which makes sure that the middle text will always return to that of the selected slice after un-hovering another slice.


We also make use of `media` queries to scale the 
`--rating-img-width` to better fit on different screen sizes. 
## Configuration

No explicit configuration exists, given that we have hardcoded in 6 wonderful artistic renditions for the sentiment widget. That being said, it would be possible to:
### Implement your own Sentiment Images
The images found in the `./images_arcs` folder can be redrawn, assuming the new images have the same exact layout. Currently with 6 sentiments, each image must have an arc of 30˚ (or $\frac{\pi}{6} \;\textrm{rad}$ if you prefer).

### Change Number of Slices
This is slightly more complicated, but we define the global variable of
```css
--piece-arc-degrees: calc(180deg / 6);
```
wherein we could exchange 6 for any postive integer in theory.
However going beyond 6 would require adding more `rating-x` elements in the .css file, and in the .html file as well. For some $n$ number of slices, we can make a general template:


.css:
```css
--piece-arc-degrees: calc(180deg / n);
```

```css
#rating-n {
    transform: rotate(calc((n-1) * var(--piece-arc-degrees)));
    -ms-transform: rotate(calc((n-1) * var(--piece-arc-degrees)));
    -moz-transform: rotate(calc((n-1) * var(--piece-arc-degrees)));
    -webkit-transform: rotate(calc((n-1) * var(--piece-arc-degrees)));
    -o-transform: rotate(calc((n-1) * var(--piece-arc-degrees)));
}
```

.html:

```html
<div id="rating-n" class="rating-div js-rating-div" onmouseover="hoverRatingDiv(this, '$YOUR_SENTIMENT_HERE$')" onclick="clickRatingDiv(this, '$YOUR_SENTIMENT_HERE$')">
    <input type="radio" name="rating" class="rating-option" id="radio-n">
    <label for="radio-n">
        <img class="rating-img" src="images_arcs/$YOUR_IMAGE_HERE" alt="$YOUR_SENTIMENT_HERE$">
    </label>
</div>
```

Noting that one would need to create $n-6$ additional of the above elements. As given above, while implementing your additional sentiment images, be sure to calculate the proper arc of your image to fit the number of slices, given $\frac{\pi}{n} \mathrm{rad}$ each.