Sometimes we want to move Tags (or other fields) below all items in the Content theme region. However, Tags are a field and are displayed within the "Main page content" block, so can not be moved below, say, a Mini-panel block. Display Suite Extras allows fields to be displayed in Blocks in theme regions.

## Enable Display Suite Extras "Region to block"
* Structure > Display Suite
* Extras tab
* Check "Region to Block" under the Other tab

## Create a Display Suite Block Region
* Manage Display of your Content Type
* A Display Suite layout must be selected to activate this functionality
* Create a new Block region

This creates a Display Suite region that will no longer show up on the actual node. Instead, the region and its fields are exposed as a Block in Structure > Block Layout.

## Configure new Block
* Structure > Block Layout
* The new block should be in the Disabled Section
* You may wish to hide the title with <none>

## Take note
The above instructions apply this change on *every* node of that Content Type. To change it on a node-per-node basis, may require the creation of a separate View Mode and apply it to individual node with the "View mode per node" option.