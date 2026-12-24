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


## Task 3: list

| Address | Events shown |
|---|---|
| category=Workshop | 2 |
| when=upcoming | 4 |
| when=past | 2 |
| q=lab | 3 |
| category=Talk&when=past | 0 |

1. What does `use ($category, $when, $q, $today)` do in the filter function?
It passes these outside variables into the function so it can use them.

2. Why is the date compared as a string and why does this work?
YYYY-MM-DD has the year first and fixed widths, so text order is the same as date order.

3. Why are the flash messages looked up in an array instead of printed?
Only known messages can be shown. Printing $_GET["msg"] directly would allow XSS.

4. Which array functions calculate the statistics?
count, array_filter, array_sum, array_column and array_count_values.


## Task 4: add

1. What is Post-Redirect-Get and which problem does it solve?
After a successful POST the server redirects to a GET page, so refreshing does not save the event twice.

2. Which function validated the seats? What does it return for "ten"?
filter_var with FILTER_VALIDATE_INT. It returns false.

3. How is the date validated (two checks)?
It must be a real date in Y-m-d form, and it must not be in the past.

4. What was the message when I changed the category value in DevTools?
Choose a category from the list.

5. Where should text be escaped: when it is saved or when it is printed? Why?
When it is printed. The data is stored as typed and escaped for the place where it is shown.

## Task 5: delete and export

| Address | Status | What the page shows |
|---|---|---|
| events.php | 200 | Events list |
| delete.php | 405 | Method Not Allowed message |
| nonexistent.php | 404 | Not Found page |
| data/events.json | 403 | Forbidden |
| export.php | 200 | CSV file downloads |

1. Delete uses POST because links can be prefetched or crawled, which could delete data by accident.
2. The first header says the content is CSV. The second makes the browser download it with a filename.
3. basename() removes folder paths, so only a file inside uploads can be deleted.
4. fputcsv puts a value containing a comma inside quotes, so it stays in one cell.


## Task 6: upload

| Test | Result |
|---|---|
| Normal PNG | Thumbnail appeared, file saved with a random name |
| File over 1 MB | Size error message, event not saved |
| fake.jpg (really text) | "Real JPG, PNG or WEBP image" error |
| shell.png (really PHP) | Refused with the same image error |

1. finfo reads the real content of the file. The file name and browser type can be faked.
2. A random name stops overwriting and blocks harmful names or paths.
3. It stops PHP scripts in uploads from being accessed and stops folder listing.
4. upload_max_filesize and post_max_size in php.ini. On my computer they are 40M and 40M.

## Task 7: attack table

| # | What I did | What happened | Code that stopped it |
|---|---|---|---|
| 1 | Added title `<img src=x onerror=alert(1)>` | Shown as text, no alert | e() |
| 2 | Opened `events.php?q=<script>alert(1)</script>` | Text in search box, no alert | e($q) |
| 3 | Typed delete.php in address bar | 405, no data changed | REQUEST_METHOD check |
| 4 | Changed hidden id to abc and clicked Delete | "That event does not exist." | filter_var |
| 5 | Uploaded a 2 MB image | Size message, nothing saved | size check |
| 6 | Uploaded a text file renamed to .png | Image message, nothing saved | finfo and getimagesize |
| 7 | Opened data/events.json and uploads/ | 403 for both | .htaccess files |
| 8 | Opened `api/events.php?id=1%20OR%201=1` | 404 JSON error | FILTER_VALIDATE_INT |

Something I would still improve: CSRF tokens for forms, an admin login and a real database.