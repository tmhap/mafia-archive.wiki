# Editing

### Background
* Text files are in [markdown](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) (.md) format.

* Links to other pages are formatted as `[link description](page to go to)`

* The status pages (which are similar to the Mafia Masterthreads) are formatted using a table. Each table column is distinguished by a pipe (|) on the left and the right. Each line is a row. The top row is the header with the 2nd row being a separator between the table header and table body.

Here is a very basic example of a table:
```
| Header 1 | Header 2 |
|----------|----------|
| Row 1    | Col 2    |
| Row 2    |          |
```

It looks like this:
| Header 1 | Header 2 |
|----------|----------|
| Row 1    | Col 2    |
| Row 2    |          |

_(the column widths don't have to be made equal, it just presented here like that for ease of visualization)_

### Status Pages

* The status table contains 6 columns: 
1. Game Number
2. Thread ID (The number after "&threadid=" in the url)
3. Game Name
4. Host(s)
5. Winning Team/Player
6. Archive Status

### Archive Status Column
1. The "Archive Status" column defaults to an unchecked box which is made using the `:white_large_square:` emoji
2. If a spreadsheet can not be found, add a note about it missing so others know it has been reviewed (eg. "google drive gone" or "image gone")
2. If a spreadsheet has been found and added to the site, change `:white_large_square:` to `:white_check_mark:` and add the links to the spreadsheets
3. Links to the spreadsheet should be formatted as `[<file type>](../../../raw/main/<site>/<game number>/spreadsheet.<file type>)` (eg `[png](../../../raw/main/btn/3/spreadsheet.png)` so that they will download when a user clicks on them.
4. If there are multiple spreadsheet files, separate them using ` \| ` which will show a pipe between the file types.
