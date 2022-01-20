# Sort, Search-Linear/Binary
## Linear Search
* searches through data by checking each and every data point until the desired data point is found
* Usually done in for/until loops by moving an index marker up a list +1 each time
* can take much longer and is usually more inefficient than using a binary search if possible

***

Example of a linear search:

![](https://github.com/AkhilNandhakumar/CSP-Midterm-Week-6/blob/main/static/Screen%20Shot%202022-01-19%20at%209.30.08%20PM.png?raw=true)

## Binary Search:
* search done by checking the middle value of a sorted data set
* if the desired data point is greater than the current, check in the middle of the top half
* if the desired data point is lower than the current, check in the middle of the bottom half
* repeat until the desired is found
* this is usually much faster and more efficient than a linear sort because it removed half of the data set ever time it needs to check a data point, rather than only eliminating one data point.

***

Example of a binary search:

![](https://github.com/AkhilNandhakumar/CSP-Midterm-Week-6/blob/main/static/Screen%20Shot%202022-01-19%20at%209.38.09%20PM.png?raw=true)