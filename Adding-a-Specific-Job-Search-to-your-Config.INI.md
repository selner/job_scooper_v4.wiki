The majority of plugins support letting you just set a keyword and location to use for a search.  You can also specify a specific search URL for any search.  Jobs Scooper does the rest.  

Here's an example for a ZipRecruiter search: 
```INI
[search.Zip-SEA]    
jobsite="ZipRecruiter"        
name="all SEA jobs"        
keywords="vice president"        
location="Seattle, WA"        
```
If the job site supports advanced keyword queries, such as "this or that", set the keywords value to be the url encoded value from the search page's address:
```INI
[search.Indeed-all-SEA-jobs]        
jobsite="Indeed"        
name="all SEA jobs"        
location="Seattle, WA"
keywords="%22vice+president%22+or+VP+or+director+or+CTO+or+CPO+or+director%22"        
```
You can always override the URL used for a search by including a single url_format value and omitting the keywords and location values.  This is supported by every plugin.
Here's an example:
```INI
[search.Amazon-PM-jobs]        
jobsite="Amazon"        
name="all PM jobs"        
url_format="http://www.amazon.jobs/results?sjid=68,83&checklid=@%27US,%20WA,%20Seattle%27&cname=%27US,%20WA,%20Seattle%27"
```