Note: **Image Link Blocks have been replaced** with the [luggage_bean_card module](https://github.com/isubit/luggage_bean_card). This method is still supported, but we recommend switching to the module so you can take advantage of new features, bug fixes, and other updates.


***


[Suitcase Interim 1.0.6](https://github.com/isubit/suitcase_interim/releases) added CSS support for image link block HTML mini-templates, which are just right for Mega Panels. 

Codepen Demo: http://codepen.io/biology-it/pen/XMwVzB/

## Options

`class="image-link link-red"`
![Option for an image with a colored button and icon below.](http://www.biology-it.iastate.edu/luggage_doc/files/page/images/image-link-1.png)

`class="image-overlay"`
![Option for an image with dark overlay caption](http://www.biology-it.iastate.edu/luggage_doc/files/page/images/image-link-2.png)

`class="image-overlay overlay-full"`
![Option for an image with full with caption overlay](http://www.biology-it.iastate.edu/luggage_doc/files/page/images/image-link-3.png)

## Set Up
1. Ensure you are using a content authoring text format that allows HTML input, and does not filter out `<div>`, `<span>`, or the class attribute.
2. Create a block. Structure > Blocks > Add Block
3. Insert the snippet in the Block body

### Snippet
    <div class="image-link link-red"><!-- Use desired classes -->
        <a href="YOUR LINK URL">
            <img src="YOUR IMAGE URL" alt="YOUR ALT TEXT">
            <h2><span class="fa fa-YOUR-ICON" aria-hidden="true"></span>YOUR LINK TEXT</h2>
        </a>
    </div>

4. Replace link url, image url, link text, and Font Awesome icon class

## Customization
5. Use the appropriate class to customize the design.
6. There are three designs available. Use the classes provided. (See above.)
7. There are six link colors available. These are Iowa State University brand colors, and have sufficient contrast with white text to satisfy WCAG AA standard.
   * `link-red` for #cc0000
   * `link-green` for #76881d
   * `link-blue` for #006ba6
   * `link-dark-red` for #7c2529
   * `link-dark-green` for #3E4827
   * `link-dark-blue` for #003D4C
8. Icons are Font Awesome. See a list of all Font Awesome icons: http://fontawesome.io/icons/

## Add Block to Mega Panels
9. Open the Panel where the new Block will go
10. Click the gear icon in the desired panel and select "Add content"
![Screenshot of panels editing screen with the gear icon outlined](http://www.biology-it.iastate.edu/luggage_doc/files/page/images/image-links-1.png)
11. Find your new Block under Custom blocks
![Screenshot of the where to find the new block under custom blocks](http://www.biology-it.iastate.edu/luggage_doc/files/page/images/image-links-2.png)
12. Select "Override title" and leave field blank
13. Finish
14. Update and Save your Panel changes

## Notes
* Choose an image size that will have the desired width and behavior on tablet and mobile screens. Recommended width is 750px. 
* Icons are not required, and can be moved around in the `<h2`.

