An "annotation" (to an image) has a self-evident meaning, but in the context of this application it is more subtle than that. Technically it is just a marker on the image (see "annotation boundary" in the screenshot below) that connects the manuscript image with the [[song instance record|Admin Guide: Admin Home Page]].

<p><kbd>
<img width="600" src="https://user-images.githubusercontent.com/86015/37306167-343e0b42-260d-11e8-8cb9-ce2365072c37.png"></img>
</kbd></p>

Only admin users (when logged in) can see the "annotation menu", and by selecting a shape (rectangle, oval, free-form, polygon, or point) from the menu and dragging on a region on the image, they can create a boundary for the annotation. 

When the mouse button is released after the dragging is done, a popup window ("annotation editor") appears, and you can select a song instance to associate with this annotation. Naturally you need to create a song instance first before creating the corresponding annotation.

The "sequence number" is optional (you can just put in 1 if unsure) and it is needed only to determine the order when there are multiple "annotations" associated to a song instance, e.g., when a song spans multiple pages of the manuscript and you create more than one annotations for it. In that case, when a song instance link is clicked from elsewhere in the application, the Mirador viewer will know enough to load the page with the corresponding annotation with the least sequence number. 