## Tune Up Your Results!
If you're looking at job listings across many sites, Job Scooper has some built-in features to make that work much easier:

### Filter to title-only matches for the keywords
The majority of sites do not support filtering your search to match only the job title.  One of the best features of Job Scooper is that it let's you filter to title-only matches for any site, regardless of whether the site supports it or not!

Just add the keyword_match_type parameter to your keyword set as shown here:
```INI
[search_keyword_set]
[search_keyword_set.analytics]
keywords[]="analytics manager"   ;# will pick up analytics manager and senior/sr analytics manager
keywords[]="Digital market"
keywords[]="director"
keyword_match_type="in-title"
settings_scope="all-sites"
excluded_jobsites[]="AcandiaAdvocate"
```

### Exclude Sites Globally Per User
You can now set excluded sites that apply to all keyword settings & user-specified searches instead of having to repeat them for each keyword or location. To globally exclude a site for a particular user, add the following section to thier INI file:
```INI
[global_search_options]
excluded_jobsites[]="AcandiaAdvocate"
excluded_jobsites[]="AdWeek"
```

You can also still specify excluded_sites for any location set as well:
```INI
 [search_location_setting_set.bellevue]
 name="Bellevue"
 location-city="Bellevue"
 excluded_jobsites[]="Craigslist"
```
If you have both global and keyword-level or location-set-level excluded sites, the two lists are merged into one unified one when processing the keyword set or location set.


### Exclude Jobs from Specific Companies
Already worked somewhere and not looking to go back?  Or just tired of seeing the same dozen jobs posted from a company you're not interested in?  Job Scooper can mark job listings as 'not interested' from any companies you specify.   Just add an ``[inputfiles.exclude_companies_regex]`` section to your INI file and point it at the list of companies to exclude.  You can even specify the companies as regualar expressions to catch companies whose names vary (e.g. "Amazon.*" filters both "Amazon Inc" and "Amazon") [[How To Add an Input File|Configuration:--Specifying-Input-Files]]

### Further Filter Your Final Results Using Exclude Keywords
Job Scooper can automatically mark any job listings that match a list of title strings (or regular expressions) you specify.   Just add an ``[inputfiles.exclude_titles_regex]`` section to your INI file and point it at the list of titles to exclude.  You can also specify the companies as regualar expressions to catch a set of similar roles with varying titles.  For example, "human\sresources|\shr|employee.*" would filter out any HR roles that were returned. [[How To Add an Input File|Configuration:--Specifying-Input-Files]]
