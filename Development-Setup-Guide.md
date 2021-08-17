# Summary

This guide should get iNaturalist running in your local dev environment. It assumes you know how to use git and are at least somewhat familiar with Rails. It also might be pretty rough and out of date, so if you hit problems, contact [kueda](http://github.com/kueda). Ubuntu users might also want to check out our [Github Actions CI config](https://github.com/inaturalist/inaturalist/blob/main/.github/workflows/CI.yml), which demonstrates how we assemble a build environment for automated testing.

# Dependencies

iNat has a lot of dependencies ([Ruby](http://www.ruby-lang.org/), [Rails](http://rubyonrails.org/), [Node.js](https://nodejs.org/), [PostgreSQL](http://www.postgresql.org/), [PostGIS](http://postgis.refractions.net/), and [Elasticsearch](https://www.elastic.co/products/elasticsearch/) at minimum). We'll try and walk you through installing them in as few steps as possible. We're going to assume you're using OS X and using homebrew to manage most installation, but most modern *nix package managers will make this pretty simple (we've added a few notes for Ubuntu since we use it in production).

## Mac OS X
* get xcode: https://developer.apple.com/xcode
* get homebrew: https://brew.sh

Ruby and rubygems should already be installed in OS X, unless you manually removed them, though we highly recommend using [RVM](https://rvm.io):

```bash
curl -sSL https://get.rvm.io | bash -s stable
```
Ok, let's get the other basics covered:

```bash
brew install imagemagick
brew install exiftool
brew install redis
brew install memcached
brew install postgis # Don't forget to follow the homebrew instructions to actually start postgres
```

It may be necessary to install the pg gem manually with `env ARCHFLAGS="-arch x86_64" gem install pg` if you run into problems compiling against different architectures later on.  If you hit problems, you can view the arch a particular file was compiled against with `which ruby`.

### Pinning PostGIS and PostgreSQL

Updating PostGIS for new versions of PostgreSQL isn't always trivial, and homebrew will [somtimes](https://github.com/Homebrew/homebrew-core/issues/47077) choose to upgrade these dependencies for you while performing totally unrelated commands, which might leave you with an inoperable database. You might want to avoid this by ["pinning"](https://docs.brew.sh/Manpage#pin-formula) these formulas:

```bash
brew pin postgis postgresql
```

## Ubuntu

Should be pretty similar except with apt. We use Ubuntu in production and for continuous integration, so you could use [Github Actions CI config](https://github.com/inaturalist/inaturalist/blob/main/.github/workflows/CI.yml) as a guide. For troubleshooting, see https://github.com/inaturalist/inaturalist/issues/187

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

Now that you have the basic dependencies, let's get the iNat Rails repo installed and running:

```bash
# Get the code
git clone https://github.com/inaturalist/inaturalist.git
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
If you want to set up the database manually, see [this note about the template database](#about-the-template-database).

## Elasticsearch

Elasticsearch can be installed using package managers, but for development environments we recommend downloading the latest version (we're using 5.6.x at the time of writing but check the one we're using [here](https://github.com/inaturalist/inaturalist/blob/master/.travis.yml#L26)) directly from the Elasticsearch website and extracting it into the same folder as the checked-out code. There are rake tasks for elasticsearch that assume inaturalist/elasticsearch exists (so if you really want to install elasticsearch somewhere else, minimally symlink the directory to inaturalist/elasticsearch). Visit https://www.elastic.co/downloads/elasticsearch to see the latest version for your OS.

```bash
cd inaturalist
curl -O https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.3.1-darwin-x86_64.tar.gz
tar -zxf elasticsearch-7.3.1-darwin-x86_64.tar.gz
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

If at any point you see errors like `FORBIDDEN/12/index read-only`, see [this note about disk space issues](#elasticsearch-disk-space-issues).

## React / Node Modules
To compile the JavaScript needed for [React](https://facebook.github.io/react/)-based pages, first make sure Node.js and npm are installed. We recommend using [NVM](https://github.com/creationix/nvm) to get the right node version:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.35.3/install.sh | bash
nvm use

```

Then, install node packages:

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
# Generate translation files
rake inaturalist:generate_translations_js
```

# Start the application
```bash
# Optional: start up redis 
redis-server

# Optional: start up memcache (this is only really required for running in prod mode and some background processing)
memcached -d

# Try it out, home page should load at http://localhost:3000
rails s -b 127.0.0.1

# Optional: start a delayed job worker (not required to just get the server running)
./script/delayed_job start
```

# Install Node API
This is a separate application written in node that serves our API. An increasing amount of iNat is based around this API so you'll need to get it working for a lot of the site to work.
```bash
cd some/other/path/
git clone https://github.com/inaturalist/iNaturalistAPI.git
cd iNaturalistAPI/
nvm use # if using nvm, if not check `.nvmrc` for the current version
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

## Elasticsearch disk space issues

Elasticsearch likes to have a many gigs of disk overhead, even if it's not going to use them, so if you're running low on disk you might see errors like `[{"type":"cluster_block_exception","reason":"index [development_users] blocked by: [FORBIDDEN/12/index read-only / allow delete (api)];"}]`. That means elasticsearch has detected that the disk it's writing to has less free space than it wants, so it's made itself read-only to prevent the disk from filling up. For development purposes, that threshold is probably too high. To get around it, reconfigure the thresholds:

```bash
curl -XPUT 'localhost:9200/_cluster/settings' -H "Content-Type: application/json" -d '
{
  "transient": {
    "cluster.routing.allocation.disk.watermark.low": "100gb",
    "cluster.routing.allocation.disk.watermark.high": "50gb",
    "cluster.routing.allocation.disk.watermark.flood_stage": "10gb",
    "cluster.info.update.interval": "1m"
  }
}'

```
Play with the values, but the `flood_stage` is probably what you want to lower. Then you need to tell ES to get out of read-only mode:

```bash
curl -XPUT 'localhost:9200/_all/_settings' -H "Content-Type: application/json" -d '
{
    "index" : {
        "blocks" : {
          "read_only_allow_delete": false
        }
    }
}'

```
You can read more about these issues on [Stack Overflow](https://stackoverflow.com/questions/50609417/elasticsearch-error-cluster-block-exception-forbidden-12-index-read-only-all) and the [Elasticsearch docs](https://www.elastic.co/guide/en/elasticsearch/reference/current/disk-allocator.html).

## Running in production

While this guide won't go into detail on serving the app in production, we will note that there are a few additional dependencies, mostly related to minifying JS and CSS for the asset pipeline:

* Java
* some JS runtime (e.g. nodejs, see https://github.com/sstephenson/execjs)
