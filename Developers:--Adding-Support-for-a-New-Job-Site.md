If your site isn't supported, it's super easy to add a new site plugin for almost any site that lists jobs.  Basic instructions on how to create your own are in examples/PluginTemplate.php.  There are currently three kinds of plugins that can be written:
* server-side HTML download
* XML download and parse (e.g. for an RSS feed of jobs), and
* client-side HTML download for dynamic/AJAX-powered sites

On average, it has been taking me less than 2 hours to add a new site plugin. (It's bascailly just setting some parameters and writng two straightofrward methods.)  If there's a site missing you want, just go ahead and add it! [Let me know if you need help](mailto:dev@recoilvelocity.com) doing it.

## Try Using the BaseSimple Plugin Class First
There is a new "BaseSimplePlugin" common class that can be used to crank out a super-simple jobs site plugin.  This class is meant for sites that have easy-to-use identifiers for each of the job facts and do not need any other code to parse a listing.  To create a plugin, you just need to specify the data for this array in a new class:

    protected $arrListingTagSetup = array(
        'tag_listings_section' => array(array('tag' => 'table',
'attribute' => 'class', 'attribute_value' =>'resumator-job-listings'),
array('tag' => 'tr', 'attribute' => '', 'attribute_value' =>'')),
        'tag_title' => array('tag' => 'a', 'attribute' => 'class',
'attribute_value' =>'resumator-job-title-link'),
        'tag_link' => array('tag' => 'a', 'attribute' => 'class',
'attribute_value' =>'resumator-job-title-link'),
        'tag_department' => array('tag' => 'td', 'attribute' =>
'class', 'attribute_value'=>'resumator-department-column'),
        'tag_location' => array('tag' => 'td', 'attribute' => 'class',
'attribute_value' =>'resumator-job-location-column'),
        'regex_link_job_id' => '/.com\/apply\/(\S*)\//i',
    );

Several new Resumator.com powered sites were added in under an hour using this model (e.g. PluginPayscale and PluginMoz.)  
  
### Other Recent Plugin Development Improvements
* Plugins no longer need to be separately added to SitePlugins.php.  They are now automatically instantiated as long as they start with a class name of "Plugin".  (Note:  Classes named "Plugin*" can now only be plugins that extend ClassJobsSitePlugin.)

* V2.0 introduced a new base plugin model with CareerCast that is re-used for affiliate sites powered by CareerCast.  This makes adding a CareerCast-powered site only a few minutes of dev work.  
