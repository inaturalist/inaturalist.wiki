# Summary

This guide should get iNaturalist running in your local dev environment. It assumes you know how to use git and are at least somewhat familiar with Rails. It also might be pretty rough and out of date, so if you hit problems, contact [kueda](http://github.com/kueda). Ubuntu users might also want to check out https://github.com/inaturalist/inaturalist/blob/master/.travis.yml, which we use for continuous integration and thus *should* be up-to-date at all times.

# Dependencies

You need to install [Ruby](http://www.ruby-lang.org/) (currently on ruby-2.6.0), [Rails](http://rubyonrails.org/), [Node.js](https://nodejs.org/), [PostgreSQL](http://www.postgresql.org/), [PostGIS](http://postgis.refractions.net/), and [Elasticsearch](https://www.elastic.co/products/elasticsearch/) to get a minimally operational setup. Most modern *nix package managers will make this pretty simple.

## Mac OS X
* get xcode: http://developer.apple.com/technology/xcode.html
* get homebrew: https://github.com/mxcl/homebrew/wiki/installation

Ruby and rubygems should already be installed in OS X, unless you manually removed them.

```bash
gem install rails
brew install postgis
brew install imagemagick
```

It may be necessary to install the pg gem manually with `env ARCHFLAGS="-arch x86_64" gem install pg` if you run into problems compiling against different architectures later on.  If you hit problems, you can view the arch a particular file was compiled against with `which ruby`.

One way to manage Node.js is with [NVM](https://github.com/creationix/nvm). The recommended version of Node.js can be found in the [.nvmrc](https://github.com/inaturalist/inaturalist/blob/master/.nvmrc) file.

Guides PDF exports also requires https://github.com/wkhtmltopdf/wkhtmltopdf, which used to be available in homebrew but not anymore. If you really want it you'll have to build from source, but it's not something you need for day-to-day development.

## Ubuntu

Should be pretty similar except with apt. For troubleshooting, see

* https://github.com/inaturalist/inaturalist/issues/187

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

# Set Up the Template Database

```bash
createdb template_postgis
psql -d template_postgis -c "create extension postgis"
psql -d template_postgis -c 'create extension "uuid-ossp"'
psql template_postgis -c "UPDATE pg_database SET datistemplate = TRUE WHERE datname = 'template_postgis'"
```

Note that this approach depends on leaving the `template` option in the `database.yml` file.  In theory Rails will use `template_postgis` as a template when creating the databases for each environment, and copy all the PostGIS functions over accordingly.  This is particularly important for testing, where the database is constantly getting dropped and re-created.  

If you want to use a separate postgres user to connect you will need to futz with permissions.  If you're going to take a more manual approach to postgis installation, the paths to the postgis files vary based on how you set it up.  If you installed it with homebrew, they should be be somewhere like `/usr/local/Cellar/postgis/1.5.2/share/postgis/postgis.sql`. If you installed `postgresql-9.3-postgis-2.1` on Ubuntu, it should be at `/usr/share/postgresql/9.3/contrib/postgis-2.1/postgis.sql`.

# Installing iNat

```bash
# Get the code
git clone git@github.com:inaturalist/inaturalist.git
cd inaturalist/

# Default config should work at first, but you will want to fill out some config files to get everything working
cp config/config.yml.example config/config.yml
cp config/database.yml.example config/database.yml
cp config/secrets.yml.example config/secrets.yml
cp config/smtp.yml.example config/smtp.yml

# Set up your gems
bundle

# Load the schema
rake db:setup
```

### Elasticsearch
Elasticsearch can be installed using package managers, but for development environments we recommend downloading the latest version (we're using 5.6.x at the time of writing but check the one we're using [here](https://github.com/inaturalist/inaturalist/blob/master/.travis.yml#L25)) directly from the Elasticsearch website and extracting it into the same folder as the checked-out code. There are rake tasks for elasticsearch that assume there exists a folder inaturalist/elasticsearch (so if you really want to install elasticsearch somewhere, minimally symlink the directory to inaturalist/elasticsearch). The downloaded version doesn't need to be 'installed' per se, just downloaded and uncompressed. Visit https://www.elastic.co/downloads/elasticsearch to see the latest version:

```
cd inaturalist
curl -O https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-x.x.x.tar.gz
tar -zxf elasticsearch-x.x.x.tar.gz
mv elasticsearch-x.x.x elasticsearch
rm elasticsearch-x.x.x.tar.gz

# Install the kuromoji analyzer for Chinese / Kanji character support. 
# Version may need to be changed
cd elasticsearch
bin/elasticsearch-plugin install analysis-kuromoji
cd ..

rake es:start
rake es:rebuild
```

With homebrew:

```
brew install elasticsearch
/usr/local/bin/plugin install analysis-kuromoji
```

Upgrading homebrew:

```
brew upgrade elasticsearch
/usr/local/bin/plugin uninstall analysis-kuromoji
/usr/local/bin/plugin install analysis-kuromoji
```

### React / Node Modules
To compile the JavaScript needed for [React](https://facebook.github.io/react/)-based pages, first make sure Node.js is installed. If you're using nvm, run `nvm use`. Then, install node packages with:

```
npm install
```

With packages installed, the React JS can be built by running:

```
gulp webpack
```
This will create or update several `*-webpack.js` in `app/assets/javascripts/`. These JS assets are referenced in some views, so the application will not work properly without them. If you're working on the code and want to build new JS continuously as new React code is saved, just use `gulp` to keep it running.

### Load some seed data
These are all optional but they'll probably help.
```
rails r tools/load_sources.rb 
rails r tools/load_iconic_taxa.rb
rails r "Site.create( name: 'iNaturalist', url: 'http://localhost:3000' )"
rails r tools/import_natural_earth_countries.rb
rails r tools/import_us_states.rb # The US Census may block access to data from outside the US
```

### Install Redis & Memcache

```
brew install redis-server 
brew install memcached
```

### Start the application
```
# start up redis 
redis-server

# start up memcache (this is only really required for running in prod mode and some background processing)
memcached -d

# Try it out, home page should load at http://localhost:3000
rails s

# Don't forget to start Delayed Job
./script/delayed_job start
```

### Install Node API
This is a separate application written in node that serves our API. An increasing amount of iNat is based around this API so you'll need to get it working for a lot of the site to work. Our development team uses [NVM](https://github.com/creationix/nvm) to manage different node versions. You can find the current version of node we recommend in `.nvmrc`.
```
cd some/other/path/
git clone git@github.com:inaturalist/iNaturalistAPI.git
cd iNaturalistAPI/
npm install

# Fill in vals to connect to Rails, Postgres, and elasticsearch
cp config_example.js config.js

node app.js # should run on port 4000 by default
```

# Optional

## Create Test Users, Places, and Observations

```
rails r "User.create( login: 'testerson', password: 'tester', password_confirmation: 'tester', email: 'test@test.com' )"
rails r tools/import_natural_earth_countries.rb
rails r tools/import_us_states.rb
rails r tools/import_us_counties.rb
rails r tools/load_dummy_observations.rb
```

## Some tools for making more test data

```
# import all California plant taxa from Calflora and make county checklists
rails r tools/sync_calflora_lists.rb

# import taxa from CSV, e.g. a lifelist you exported from iNat
rails r tools/taxa_from_csv.rb PATH_TO_CSV

# import taxa, conservation statuses, and listed taxa from NatureServe (need an API key from http://services.natureserve.org/idd/developer/index.jsp)
rails r tools/natureserve_statuses.rb -ct TAXON_NAME -k NATURESERVE_API_KEY

# Add taxon photos for some observed taxa
rails r "Taxon.where('observations_count > 0').limit(100).each(&:set_photo_from_external)"

```

# Production

While this guide won't go into detail on serving the app in production, we will note that there are a few additional dependencies, mostly related to minifying JS and CSS for the asset pipeline:

* Java
* some JS runtime (e.g. nodejs, see https://github.com/sstephenson/execjs)