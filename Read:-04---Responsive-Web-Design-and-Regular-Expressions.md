Like Flexbox Froggy, Grid Garden is another useful gamified learning tool. 

First you need to define your grids. This can be done by %, pixels or em. Setup both columns and rows. Done using grid-template: 

Using grid-column-start and grid-column-end you can specify where to start and end your columns. Or you can use span to specify the width of columns. 

Same applies for rows. 

You can combine your column info into one liners like this grid-column 3 (start) / 3; (end). 

Same for rows. 

Or combine all four into grid-area: 1 (row start) / 2 (column start) / 4 (row end) / 5; (column end)