Jobs_Scooper lets you specify CSV data files of the following types:
* ***jobs***: previously reviewed job listings
* ***regex_filter_titles***: list of terms to exclude job titles in the final results
* ***regex_filter_companies***: list of companies whose roles should be excluded from the final results

There are two ways you can specify input files: 
* set an input folder and then use just the filename for each input file, or 
* set the full path and filename for each input file 

***Examples:***

```INI
[input]
folder="/Users/bryan/Dropbox/JobPosts-Tracking/BryanSelner/list_source_to_use/"

[inputfiles]
[inputfiles.exclude_title_regex]
filename="my_list_exclude_titles_regex.csv"
type =regex_filter_titles

[inputfiles.exclude_title_common]
path="/Users/bryan/Desktop//list_exclude_titles_regex_common.csv"
type=regex_filter_titles
```