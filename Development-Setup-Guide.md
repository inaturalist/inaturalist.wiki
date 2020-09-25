# Summary

This guide should get iNaturalist running in your local dev environment. It assumes you know how to use git and are at least somewhat familiar with Rails. It also might be pretty rough and out of date, so if you hit problems, contact [kueda](http://github.com/kueda). Ubuntu users might also want to check out https://github.com/inaturalist/inaturalist/blob/master/.travis.yml, which we use for continuous integration and thus *should* be up-to-date at all times.

# Dependencies

You need to install [Ruby](http://www.ruby-lang.org/) (check the [current version](https://github.com/inaturalist/inaturalist/blob/main/.ruby-version)), [Rails](http://rubyonrails.org/), [Node.js](https://nodejs.org/), [PostgreSQL](http://www.postgresql.org/), [PostGIS](http://postgis.refractions.net/), and [Elasticsearch](https://www.elastic.co/products/elasticsearch/) to get a minimally operational setup. Most modern *nix package managers will make this pretty simple, thouh we use [RVM](https://rvm.io) and [NVM](https://github.com/nvm-sh/nvm) to manage Ruby and Node versions, respectively, so we recommend installing them to make that part of setup easier.

## Mac OS X
* get xcode: http://developer.apple.com/technology/xcode.html
* get homebrew: https://github.com/mxcl/homebrew/wiki/installation

Ruby and rubygems should already be installed in OS X, unless you manually removed them, though we highly recommend using [RVM](https://rvm.io).

```bash
brew install imagemagick
brew install redis-server 
brew install memcached
brew install postgis # Don't forget to follow the homebrew instructions to actually start postgres
```

It may be necessary to install the pg gem manually with `env ARCHFLAGS="-arch x86_64" gem install pg` if you run into problems compiling against different architectures later on.  If you hit problems, you can view the arch a particular file was compiled against with `which ruby`.

One way to manage Node.js is with [NVM](https://github.com/creationix/nvm). The recommended version of Node.js can be found in the [.nvmrc](https://github.com/inaturalist/inaturalist/blob/master/.nvmrc) file. If you use nvm, getting the right node set up should be as simple as `nvm use`.

## Ubuntu

Should be pretty similar except with apt. For troubleshooting, see https://github.com/inaturalist/inaturalist/issues/187

If you're running into errors with RGeo, e.g. `RGeo::Error::UnsupportedOperation: Method Geometry#contains? not defined`, make sure you've installed the geos dev libraries, e.g.

```bash
sudo aptitude install libgeos-dev
sudo aptitude install libgeos++-dev
sudo aptitude install libproj-dev
bundle exec gem uninstall rgeo
bundle update rgeo
```

## Windows

While a lot of the application will run in Windows, there are some underlying libraries that might be hard or impossible to install (imagemagick, wkhtmltopdf, etc), so we don't really recommend developing with Windows.

# Installing iNat

```bash
# Get the code
git clone git@github.com:inaturalist/inaturalist.git
cd inaturalist/

# If you're using RVM, make sure you're using the right Ruby version
rvm use

# Set up your gems, config files, and database
ruby bin/setup

# Watch the output for errors! In particular, make sure the database gets
# created correctly. If it doesn't check the settings in config/database.yml
# Note that you will need to fill out some of the config YML files in config/ to
# get absolutely everything working, especially third party services.
```

## Elasticsearch
Elasticsearch can be installed using package managers, but for development environments we recommend downloading the latest version (we're using 5.6.x at the time of writing but check the one we're using [here](https://github.com/inaturalist/inaturalist/blob/master/.travis.yml#L26)) directly from the Elasticsearch website and extracting it into the same folder as the checked-out code. There are rake tasks for elasticsearch that assume inaturalist/elasticsearch exists (so if you really want to install elasticsearch somewhere, minimally symlink the directory to inaturalist/elasticsearch). The downloaded version doesn't need to be 'installed' per se, just downloaded and uncompressed. The following commands assume you're installing it on OS X, but visit https://www.elastic.co/downloads/elasticsearch to see the latest version for your OS:

```bash
cd inaturalist
curl -O https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.3.1-darwin-x86_64.tar.gz
tar -zxf elasticsearch-7.3.1.tar.gz
mv elasticsearch-7.3.1 elasticsearch
rm elasticsearch-7.3.1.tar.gz

# Install the kuromoji analyzer for Chinese / Kanji character support. 
# Version may need to be changed
cd elasticsearch
bin/elasticsearch-plugin install analysis-kuromoji
cd ..

# Start the es server
rake es:start

# Build the indexes. Note that the Postgres database must exist with its schema
# loaded, which should have happened when you ran `ruby bin/setup` above
rake es:rebuild
```

Or if you want to use homebrew:

```bash
brew install elasticsearch
/usr/local/bin/plugin install analysis-kuromoji
rake es:rebuild
```

You might need to update es if you already have it installed with homebrew:

```bash
brew upgrade elasticsearch
/usr/local/bin/plugin uninstall analysis-kuromoji
/usr/local/bin/plugin install analysis-kuromoji
```

## React / Node Modules
To compile the JavaScript needed for [React](https://facebook.github.io/react/)-based pages, first make sure Node.js and npm are installed. If you're using nvm, run `nvm use`. Then, install node packages with:

```bash
npm install
```

With packages installed, the React JS can be built by running:

```bash
./node_modules/.bin/gulp webpack
```
This will create or update several `*-webpack.js` in `app/assets/javascripts/`. These JS assets are referenced in some views, so the application will not work properly without them. If you're working on the code and want to build new JS continuously as new React code is saved, just use `./node_modules/.bin/gulp` to keep it running.

We usually add the `node_modules/.bin` dir to our path to make this easier, e.g. `PATH=$PATH:./node_modules/.bin`

# Load some seed data
```bash
rails r "Site.create( name: 'iNaturalist', url: 'http://localhost:3000' )"
```
The following are optional but they'll probably help.
```bash
# Load source records for citation
rails r tools/load_sources.rb
# Load the basic iconic taxa to get the taxonomy started
rails r tools/load_iconic_taxa.rb
```

# Start the application
```bash
# Optional: start up redis 
redis-server

# Optional: start up memcache (this is only really required for running in prod mode and some background processing)
memcached -d

# Try it out, home page should load at http://localhost:3000
rails s

# Optional: start a delayed job worker (not required to just get the server running)
./script/delayed_job start
```

# Install Node API
This is a separate application written in node that serves our API. An increasing amount of iNat is based around this API so you'll need to get it working for a lot of the site to work. Our development team uses [NVM](https://github.com/creationix/nvm) to manage different node versions. You can find the current version of node we recommend in `.nvmrc`.
```bash
cd some/other/path/
git clone git@github.com:inaturalist/iNaturalistAPI.git
cd iNaturalistAPI/
nvm use
npm install

# Fill in vals to connect to Rails, Postgres, and elasticsearch
cp config_example.js config.js

node app.js # should run on port 4000 by default
```

You can verify this worked by making sure http://localhost:4000/v1/observations returns a response, or checking http://localhost:3000/observations.

# Done!
Hopefully the Rails and Node apps are working now. The rest of this guide just concerns some optional data loading tools and errata.

## Create Test Users, Places, and Observations

```bash
rails r "User.create( login: 'testerson', password: 'tester', password_confirmation: 'tester', email: 'test@test.com' )"
rails r tools/import_natural_earth_countries.rb
rails r tools/import_us_states.rb
rails r tools/import_us_counties.rb
rails r tools/load_dummy_observations.rb
```

## Some tools for making more test data

```bash
# import all California plant taxa from Calflora and make county checklists
rails r tools/sync_calflora_lists.rb

# import taxa from CSV, e.g. a lifelist you exported from iNat
rails r tools/taxa_from_csv.rb PATH_TO_CSV

# import taxa, conservation statuses, and listed taxa from NatureServe (need an API key from http://services.natureserve.org/idd/developer/index.jsp)
rails r tools/natureserve_statuses.rb -ct TAXON_NAME -k NATURESERVE_API_KEY

# Add taxon photos for some observed taxa
rails r "Taxon.where('observations_count > 0').limit(100).each(&:set_photo_from_external)"

```

## About the template database
Note that our approach depends on leaving the `template` option in the `database.yml` file.  In theory Rails will use `template_postgis` as a template when creating the databases for each environment, and copy all the PostGIS functions over accordingly.  This is particularly important for testing, where the database is constantly getting dropped and re-created.  

If you want to use a separate postgres user to connect you will need to futz with permissions.  If you're going to take a more manual approach to postgis installation, the paths to the postgis files vary based on how you set it up.  If you installed it with homebrew, they should be be somewhere like `/usr/local/Cellar/postgis/1.5.2/share/postgis/postgis.sql`. If you installed `postgresql-9.3-postgis-2.1` on Ubuntu, it should be at `/usr/share/postgresql/9.3/contrib/postgis-2.1/postgis.sql`.

## Running in production

While this guide won't go into detail on serving the app in production, we will note that there are a few additional dependencies, mostly related to minifying JS and CSS for the asset pipeline:

* Java
* some JS runtime (e.g. nodejs, see https://github.com/sstephenson/execjs)
