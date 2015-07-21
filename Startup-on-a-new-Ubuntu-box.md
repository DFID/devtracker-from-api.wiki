On a fresh Ubuntu box (either locally on on AWS)....

Step 1: Update the box and install essentials (git, dev tools, bundler)

     sudo apt-get update 

     sudo apt-get install build-essential

     sudo apt-get install git

     sudo apt-get install -y libssl-dev libreadline-dev zlib1g-dev 

     sudo apt-get install ruby-dev     

     gem install bundler


Step 2: Install rbenv and ruby-build (allows `rbenv install...`)

    git clone https://github.com/sstephenson/rbenv.git ~/.rbenv

    git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build`

Step 2a: If you already have rbenv and ruby-build, run these commands to update ruby-build to the latest version (so that it can access ruby 2.2.2)

    cd ~/.rbenv/plugins/ruby-build
    git pull
    cd

Step 3: Install Ruby 2.2.2

    rbenv install 2.2.2

Step 4: Install Devtracker-API from GitHub

    git clone https://github.com/DFID/devtracker-from-api.git

    cd devtracker-from-api/site

    #set the site to use ruby 2.2.2
    rbenv local 2.2.2

    #install the gems from the Gemfile
    bundle install

Step 5: Start DevTracker-API
    
    ruby devtracker.rb

Alternative ways of starting DevTracker-API 

    #on port 80 and as a background process 
    ruby devtracker.rb -o 0.0.0.0 -p 80 &

    #using rerun to have automatic restart when you are developing
    gem install rerun
    rerun 'ruby devtracker.rb'


## History from John's machine !

ls
    2  pwd
    3  git status
    4  sudo apt-get install git
    5  git clone https://github.com/sstephenson/rbenv.git ~/.rbenv
    6  rbenv install 2.2.2
    7  sudo apt-get install rbenv
    8  rbenv install 2.2.2
    9  rbenv
   10  rbenv commands
   11  git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
   12  rbenv install 2.2.2
   13  history
   14  ls
   15  gem install bundler
   16  sudo gem install bundler
   17  git clone https://github.com/DFID/devtracker-from-api.git
   18  ls
   19  cd dev*
   20  ls
   21  cd site
   22  bundle install
   23  cd ..
   24  ls
   25  rbenv local 2.2.2
   26  rbenv install 2.2.2
   27  sudo rbenv install 2.2.2
   28  rbenv version
   29  rbenv versions
   30  ls
   31  cd site
   32  ls
   33  ruby devtracker.rb
   34  bundle install
   35  rbenv install
   36  rbenv commands
   37  rbenv versions
   38  rbenv local
   39  rbenv global
   40  rbenv install 2.2.2
   41  cat /tmp/ruby-build.20150720200419.4899.log
   42  sudo apt-get install build-essential
   43  rbenv install 2.2.2
   44  sudo apt-get install build-essential
   45  apt-get update
   46  sudo apt-get update
   47  sudo apt-get install build-essential
   48  rbenv install 2.2.2
   49  apt-get install -y libssl-dev libreadline-dev zlib1g-dev
   50  sudo apt-get install -y libssl-dev libreadline-dev zlib1g-dev
   51  rbenv install 2.2.2
   52  rbenv local 2.2.2
   53  rbenv local
   54  history
   55  bundle install
   56  gem install json -v '1.8.3'
   57  sudo bundle install
   58  sudo gem install json -v '1.8.3'
   59  sudo bundle install
   60  ls
   61  ruby devtracker.rb
   62  gem install sinatra
   63  rbenv local
   64  rbenv global 2.2.2
   65  rbenv global
   66  gem install json -v '1.8.3'
   67  sudo gem install json -v '1.8.3'
   68  rbenv rehash
   69  gem install bundler
   70  sudo gem install bundler
   71  bundle install
   72  sudo apt-get install ruby-dev
   73  bundle install
   74  ruby devtracker.rb
   75  ruby devtracker.rb -p 80
   76  sudo ruby devtracker.rb -p 80
   77  sudo ruby devtracker.rb -o 0.0.0.0
   78  sudo ruby devtracker.rb -o 0.0.0.0 -p 80
   79  sudo ruby devtracker.rb -o 0.0.0.0 -p 80 &
   80  history
