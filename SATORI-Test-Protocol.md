This protocol might not be 100% complete but it covers all of the important features and is based on the [video introduction](https://www.youtube.com/watch?v=WpbBoW2f4iM), which covers three usage scenarios.

# Prerequisites

1. Demo instance with the Stem Cell Commons data sets and related ontologies

   Exp.: http://satori.cloud.refinery-platform.org

# Steps

## Search & Preview

1. **Go to the landing page.**

   Should load

2. **Search for "neural stem cell".**

   Should find "PLAGL2 regulates Wnt signaling to impede differentiation in neural stem cells and glioma"

3. **Click on the title.**

   Preview should open and contain the _summary_, 1 _reference_, and the _protocol_ with 13 steps (although step 13 is empty)

## Data Cart

1. **Hover over _shopping cart_ icon.**

   Button should be gray and disabled.

2. **Click on the _star_ icon of the first data set listed.**

   _Star_ icon should turn yellow. _Shopping cart_ icon should turn blue and `1` should be written to the left of it. _Star icon_ right below the search input should turn half-ways yellow.

3. **Click on the _shopping cart_ icon.**

   The data cart should open with a list of data sets looking exactly like the list below and it should contain the previously added data set.

4. **Click twice on a data set from the data set list below that is not yet in the data cart.**

   The new data set should pop (first click) and disappear (second click) in the data cart.

5. **Click on _clear_ in the data cart.**

   Data cart should be emptied and closed. Everything should look like in step 1.

6. **Click on the _star_ icon right below the search input.**

   Add data set's _star_ icons should turn yellow. The clicked _star_ icon should also turn yellow. The data cart icon should now indicate the same number of data sets as currently being listed.

_Note: All interaction with the two visualizations should work for the data cart items too. For brevity they are not described for data cart items again._

## Coordination between Node-Link Diagram, Treemap, and Data Sets

> Always start a fresh exploration as your previous actions might result in a different starting view.

1. **Open exploration view by clicking on _Explore_.**

   Should load exploration page with a non-empty node-link diagram on the top and a treemap on the bottom

2. **Hover over the first node on the top left of the node-link diagram.**

   Many data sets on the left should show a black border at the left. The node itself should feature a black border and child nodes to the right should also be highlighted. Finally, the treemap on the bottom should contain a rectangle with a black border.

3. **Hover over the highlighted rectangle in the treemap from the previous step.**

   Many data sets on the left should show a black left edge. The rectangle itself should feature a black border. Finally, the node in the node-link diagram (which we visited in the last step) should have a black outline, and child nodes to the right should also be outlined.

4. **Click on the rectangle once.**

   In addition to the description above everything should be highlighted in orange. Also, the clicked rectangle should display a subtle _lock_ icon.

5. **Move mouse cursor elsewhere.**

   Data sets, nodes, and rectangles should still be highlighted in orange but the black outlines / highlights should be gone.

6. **Click again on the previously clicked rectangle.**

   Orange highlighting should be deactivated.

7. **Hover over a data set on the left.**

   Data set should be highlighted. Some nodes and some rectangles should be highlighted in orange.

## Node-Link Diagram

> Always start fresh a exploration as your previous actions might result in a different starting view.

1. **Mouse over "Precision".**

   Nodes' inner bar should turn bright blue. Nodes should be sorted in descending order by default.

2. **Click on "Precision".**

   **All** nodes should be sorted in ascending order. Icon should change.

3. **Click again on "Precision". Mouse over Recall.**

   A vertical bar within the nodes at the very right should turn bright blue.

4. **Mouse over _name_. The click on it twice with some delay in between.**

   Labels should turn blue. After clicking nodes should be sorted alphabetically in descending and then in ascending order.

5. **Click on _Two Bars_.**

   The bar insight a node should convert into two horizontal bars.

6. **Click on _Zoom Out_.**

   Should scale down the graph such that all nodes are visible.

7. **Click on _Zoom Out_ again. Click on the little arrow on the right.**

   Graph should be scaled back to what it was before step 6. The topbar of the node-link diagram should flip and column-specific buttons should appear.

8. **Click on a PRC or RCL button.** (First click the down arrow menu in the top right of Node-Link diagram)

   The button should expand to _Precision_ and _Recall_ respectively on mouse over. The click should only sort the nodes of that column.

9. **Mouse over a column with many nodes. Mousewheel over that column.**

   A scrollbar should appear within columns that have occluded nodes. Mousewheeling should result in scrolling of the column of nodes.

10. **Find a node with a small vertical bar to the right or left of it. Click and hold the scrollbar of the column to the right or left of the node and move the mouse.**

    The column to the right or left should scroll and the tiny vertical bar should update over time of scrolling, i.e. the color and height should change.

11. **Click on a node.**

    The node context menu should pop up.

12. **Scroll the column with the node with the mousewheel.**

    The node context menu should stick to the node.

13. **Click on _Lick_ in the node context menu.**

    The node and its ascendents and descendants should turn orange.

14. **Click on the arrow on the _ID_ field.**

    Field should show URI.

15. **Click on _Root_ in the node context menu.**

    Only ascendents, descendants, and siblings of ascendant nodes should remain visible. The field above the node-link diagram should now feature the node as a badge with the query mode _OR_. The node itself should show 2 orange icons next to it: a lock icon to the left and a mathematical _Or_ icon to the right. The treemap should zoom into the node's term. The data set potentially should become less as we queried for the node's term.

16. **Click on the _lock_ icon of the rooted node.**

    Everything should revert to how it was before step 15.

17. **Click on the node from step 15 again. Click on the _Query_ button in the node context menu 4 times but delay each click by 3 seconds.**

    After 1. click term should be queried with OR query mode. Data sets might get less. After 2. click query mode should be _AND_. Number of data sets remains the same. After 3. click query mode === _NOT_. Number of data sets should change. After 4. click, node should not be queried anymore.

18. **Same as step 17 but without any delay. CLICK THAT BUTTON FAST!**

    Nothing should happen as one toggles through 2 query modes ending in _No query_. The blue transitioning background of the clicked button is a timer; when the button becomes fully filled the query is executed.

19. **Query for something as before. Now click on the _OR_ button next to the query term in the field above the node-link diagram.**

    Query mode should change to AND. Clicking multiple times should toggle through all modes like in step 17.

20. **Click on the _X_ button of the query term.**

    Query should be reverted.

## Treemap

> Always start fresh a exploration as your previous actions might result in a different starting view.

1. **Click on _Depth_. Then click on arrow keys _up_ on your keyboard.**

   Treemap should show nodes at level 2. Node-link diagram should now show a light dray background behind the second column of nodes.

2. **Click on arrow key _down_. Double click on a node with an outline.**

   Treemap should show nodes at level 1. After double clicking the treemap should zoom into this node. The node-link diagram should show this node as being rooted.

3. **Click on _Root_ in the _breadcrumb_ path at the top of the treemap visualization.**

   Treemap should zoom out again and everything should look like before step 2.

4. **Click on _Max_ button next to the _Info_ button.**

   Treemap should be maximized.

4. **Click on _Min_ button at the very right.**

   Node-link diagram should be maximized.

4. **Click on _Equal_ button next to the _Max_ button.**

   Treemap and node-link diagram should be shown with equal height.

## Data Set List

> Always start fresh a exploration as your previous actions might result in a different starting view.

1. **Mouse over data sets and find one which highlights nodes other than "No annotation".**

   Two icons left of the _table_ icon should appear: A _loupe_ and a _Minimize_ icon.

2. **Click on the _loupe_ icon.**

   The node-link diagram should be zoomed out to such an extent that all orange nodes are visible.

3. **Click on the _Minimize_ icon below the _loupe_ icon.**

   All non-highlighted nodes should disappear and the graph should collapse to only orange nodes.

## Tutorials

1. **Click on _Intro Tour_ at the very top of the data sets panel. And go through all tutorials.**

   Tutorials should work.