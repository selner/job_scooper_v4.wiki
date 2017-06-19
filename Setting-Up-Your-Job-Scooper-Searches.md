## Key Search Features
* Rather than constantly having to repeat the location values on every search you want to run, you can now just add a new search_location_setting_set section in your INI file that defines all the possible location values for each of the different possible types. That set of values in search_location_setting_set will then be automatically applied to each job site you have listed to search.  

* You can now automatically search nearly all available job sites by just adding' settings_scope="all-sites"' for those keywords in your INI.  No need to specify searches for each one separately anymore.

## Setting Up Your Search in config.ini
To setup Jobs Scooper for your search, there are only a few steps you need to do:

* Make a copy of the [example_config.ini](https://github.com/selner/jobs_scooper/blob/master/examples/example_config.ini) and edit it's settings to match the search keywords and locations that you want:
```INI
[search_keyword_set]
[search_keyword_set.analytics]
keywords[]="analytics manager"   ;# will pick up analytics manager and senior/sr analytics manager
keywords[]="Digital market"
keywords[]="director"
settings_scope="all-sites"
excluded_jobsites[]="AcandiaAdvocate"

[search_location_setting_set]

[search_location_setting_set.Seattle]
name="Seattle"
location-city="Seattle"
location-city-comma-statecode="seattle, wa"
location-city-comma-statecode-underscores-and-dashes="seattle__2c-wa"
location-city-comma-state="seattle, washington"
location-city-comma-state-country="seattle, washington, united states"
location-city-comma-state-country-no-commas="seattle washington united states"
```

* Set the notification email address and output folder path in your config.ini file.  

* [[Run Job Scooper|Running-Jobs-Scooper]].   