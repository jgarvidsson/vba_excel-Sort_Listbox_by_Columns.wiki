Welcome to the Sort Listbox by Columns wiki!

**Brief history:**
Sorting ListBox in vba is easy, but the problem appears when the list contains multiple columns. Every time I have tried to put a Listbox in order it has been necessary to verify the number of Columns because if not the whole list turned into a data cricket house per column ... The Terror!!!

There are a lot of examples with a lot of nested For-Next (my project have too), it was OK, but my big problem was when I used 3, 4, 5 or more columns... -_-

As in my projects I am used to using arrays to handle pairs of data it occurred to me to use this arrangement to rearrange lists of information within the matrix.

**Function SortListBox**
It is a simple Function and if you have interest I explain the process step by step:
  1. Count the lines of the ListBox
  2. Count the columns in the ListBox
  3. Prepare the Arrays (with previous values)
  4. Built the First Array converting the information of the each lines converting each line of the ListBox into a single string with the information of all the columns.
  5. Use two functions (not mine) to order the array from A to Z or Z to A ... the user chooses.
  6. Use the Second Array to convert the lines in strings separed and return the information to the ListBox again (but sorted).
  7. Clean the arrays (I think in my memory).

Parameters
- ListBoxName: String value. Name of the ListBox that contain the information to order.
- Ascendent: Boolean value. True to sort from A to Z / False to sort from Z to A
- SortByColumn: Double value. Number of the column that will be used to sort the ListBox