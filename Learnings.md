# Learnings when building auto-task
## CSS
1. Overflow only works when the element knows it's declared height. If the element has no declared height, then it will take up as much space as it wants and it will never overflow. To declare height of element, do height:100vh (to set it to the height of the viewport)
2. Make sure overflow-visible when trying out absolutely position child element outside
3. Fix overflows in table cell: https://stackoverflow.com/questions/9789723/css-text-overflow-in-a-table-cell

## React
1. Do not use a async callback function in map to display components. It will result in the app crashing when you try to update state with useState hook.