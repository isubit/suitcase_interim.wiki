Sometimes we want to move Tags (or other fields) below all items in the Content theme region. However, Tags are a field and are displayed within the "Main page content" block, so can not be moved below, say, a Mini-panel block. Display Suite Extras allows fields to be displayed in Blocks in theme regions.

(Display Suite is a Drupal 7 contributed module that is bundled with Luggage, and enabled by default.)

## Enable Display Suite Extras "Region to block"
* Structure > Display Suite
* Extras tab
* Check "Region to Block" under the Other tab

## Create a Display Suite Block Region
* Manage Display of your Content Type
* Select something other than "default" display, such as "Full content"
* A Display Suite layout must be selected to activate this functionality, such as "one column"
![Layout selection is at the bottom of the Manage Display.](http://i68.tinypic.com/2dqlzdy.png)
* Create a new Block region
![Once you save, create a new block region in the last tab.](http://i63.tinypic.com/nef5ow.png)
* Block regions must have unique names. This is the name that will appear in the Manage Display, and will be the title of the Block in Block Layout.
* Move fields into the new Block region, right here in Manage Display.

Note: This creates a Display Suite region that will **no longer show up on the actual node**. The block must be placed in Structure > Block Layout to be visible.

Note: This change applies to **every node of that Content Type using that View Mode**

## Configure new Block
* Structure > Block Layout
* The new block should be in the Disabled Section
* You may wish to hide the title with <none>

## Customization Per Node
The above instructions apply this change on *every* node of that Content Type. To change it on a node-per-node basis may require the creation of a separate View Mode and apply it to individual node with the "View mode per node" option in Display Suite.

It's easy to *hide* the Categories and Tabs per-node because it now behaves like any other block and where you can restrict where that block is shown.