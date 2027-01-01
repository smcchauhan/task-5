# task-5
# Python and Jupyter for analysts

This is my practice notebook for learning Python. I used a sales file and stuck to plain Python, no Pandas, so I could see how things work underneath.

## What's in it

Everything is in `Task-5.ipynb`. I start with the basics (variables, lists, dictionaries, loops and functions), then read `sales.csv` and write a few small functions to count rows, list the columns and get totals. At the end there's a bonus part that adds up sales by region.

## How to run it

You'll need `sales.csv` in the same folder as the notebook.

If you use **Anaconda**, open Jupyter Notebook from Anaconda Navigator and then open `Task-5.ipynb`.

If you use **VS Code**, install Python and the Python and Jupyter extensions, open the notebook and pick a Python kernel.

Then run the cells from top to bottom. The only imports are `csv` and `math`, which come with Python.

## What I found

The file has 9,799 rows, and total sales come to 2,261,255.41. The average is 230.76 per row, ranging from 0.444 to 22,638.48.

By region:

- West: 710,219.68
- East: 669,237.35
- Central: 492,646.91
- South: 389,151.46

## Things I learned

- Numbers in a CSV are read as text, so you have to convert them before doing any maths.
- Don't split lines on commas. Some product names have commas in them, so use the `csv` module.
- Not every number column makes sense to add up. `order_total` repeats on each line of an order, so summing it gives a number that's too big.
