# Lab 9 notes

## Task 1: arrays

1. What does unset() leave behind in the keys of an indexed array?
It leaves a gap. The other keys are not renumbered.

2. Why did array_filter print keys 2, 3, 4? How do I get a fresh list?
It keeps the original keys of the matching records. array_values() gives a list starting at 0.

3. What is the PHP equivalent of JavaScript's map, filter and reduce?
array_map, array_filter and array_reduce.

4. What does usort need as its second argument, and what does <=> return?
A comparison function. <=> returns -1, 0 or 1 for less, equal or greater.

5. Why is an array of records the same shape as JSON?
A list of associative arrays matches a JSON array of objects.


## Task 2: storage

1. What does LOCK_EX do and why does a web application need it?
It locks the file while writing, so two requests cannot write at the same time and mix the data.

2. What does loadEvents return when the file is damaged? Why not let the error show?
An empty array. The page does not crash or show internal details to visitors.

3. Why is the data folder blocked with .htaccess?
So nobody can download events.json, including email addresses, through the browser.

4. What did the test page print for each row?
6, 7, yes, 7, yes, yes, 6. With a damaged or missing file: 0, 1, yes, 1, yes, yes, 0.

5. What would happen if two visitors saved at the same instant without a lock?
One write could overwrite or damage the other, and data would be lost.