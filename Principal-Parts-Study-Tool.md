# TODO
Make a damn HTML form.

# Data
Since the data for this project is effectively static (the only time that data would change would be with a new textbook), a database, while elegant, is perhaps overkill. Thus the current plan is to fill an Array with custom Verb objects (see `Verb.js`).

# Features
* toggle strict macrons
  * Unfortunately, JavaScript lacks any built-in comparison / transformation of plain and accented characters, so it will be necessary to write a custom function for this end.
* choose a single chapter or a range of chapters
* choose one or more conjugations
* choose which PP's are tested OR randomly provide N (1-4) PP's.