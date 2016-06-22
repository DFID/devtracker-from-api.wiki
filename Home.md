This repo contains the code to build the Development Tracker using an open public API.

## Getting Started ##
[Setting up with Sinatra and DevTracker-API on Ubuntu](Startup-on-a-new-Ubuntu-or-OS-X-box)

[Setting up on a Windows machine](Installing-on-a-Windows-machine)

[How it works](How-it-works)

[High Level Architecture](High-level-architecture)

## Do this first (on a Dev machine) ##
You will need to redirect the API variable on your dev machine when you first download the code.

In `devtracker.rb`, comment out the Server machine line and uncomment the Developer machine line as below:

    # Developer Machine: set global settings
    set :oipa_api_url, 'http://dfid-oipa.zz-clients.net/api/'

    # Server Machine: set global settings
    #set :oipa_api_url, 'http://127.0.0.1:6081/api/'

Update `baseurl` in the following files.

1.
Open up file 'views/layouts/layout.erb' and comment out the following line as below:
    
    //window.baseUrl = tempGetUrl.protocol + "//" + tempGetUrl.host + "/" + "api/";
    

at the same time, uncomment the following line as below:

    window.baseUrl = 'http://staging-dfid.oipa.nl/api/';

2.
Open up file 'views/layouts/layout_forms.erb' and comment out the following line as below:
    
    //window.baseUrl = tempGetUrl.protocol + "//" + tempGetUrl.host + "/" + "api/";
    

at the same time, uncomment the following line as below:

    window.baseUrl = 'http://staging-dfid.oipa.nl/api/';

3.
Open up file 'views/partials/_project_list.html.erb' and comment out the following line as below:

    //window.oipaApiUrl = window.baseUrl;

at the same time, uncomment the following line as below:

    window.oipaApiUrl = "<%= oipa_api_url %>";

4.
Open up file 'views/search/search.html.erb' and comment out the following line as below:

    //window.oipaApiUrl = window.baseUrl;

at the same time, uncomment the following line as below:

    window.oipaApiUrl = "<%= oipa_api_url %>";



## Working practices ##
Remember to follow the usual [git workflow](https://github.com/DFID/aid-platform-beta/wiki/Git-workflow)

## API Call List ##

The API calls that need to be made from each page of the application are contained within a [google doc] (https://drive.google.com/open?id=198rRAZXctXO6NuzLrgvE_6tXUQ1jCneGT-yJZyA2vF8).