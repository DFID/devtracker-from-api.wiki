_Note: this install works if you are on the physical network, not on the VPN._

##Installing on Windows

Step 1: Install Ruby

Use [Ruby Installer](http://rubyinstaller.org/downloads/) to install Ruby 2.2.2 on your machine.

Add Ruby to your PATH variable manually:

    echo %PATH%
    set PATH = C:\Ruby22\bin;%PATH%

Step 2: Download the code for DevTracker-API

If git is setup, do a clone, otherwise download and unzip from https://github.com/DFID/devtracker-from-api

Step 3: Install the Ruby gems needed

(I couldn't get bundler to work properly - see below)

    gem install sinatra #takes a few minutes, be patient
    gem install bundler
    gem install rest-open-uri
    gem install rest-client
    gem install json_pure
    gem install activesupport

    gem install rerun #for rerun support (see below)

Step 4: Run the application

    cd [your path to]\devtracker-from-api\site
    ruby devtracker.rb


   
## Note: Bundler/Gemfile issue

If you try

    gem install json
    # or
    bundle install

You get an error message:

    ERROR:  Error installing json:
            ERROR: Failed to build gem native extension

I tried installing the [Ruby DevKit](https://github.com/oneclick/rubyinstaller/wiki/development-kit)
 

    



    



 