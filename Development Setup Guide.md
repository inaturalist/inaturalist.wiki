# Summary

This guide should get iNaturalist running in your local dev environment. It assumes you know how to use git and are at least somewhat familiar with Rails. It also might be pretty rough and out of date, so if you hit problems, contact [kueda](http://github.com/kueda).

# Dependencies

You basically need to install [Ruby](http://www.ruby-lang.org/) (currently on ruby-1.9.3-p484), [Rails](http://rubyonrails.org/), [PostgreSQL](http://www.postgresql.org/), [PostGIS](http://postgis.refractions.net/), and [Sphinx](http://sphinxsearch.com/) to get a minimally operational setup. Most modern *nix package managers will make this pretty simple.

## Mac OS X
* get xcode: http://developer.apple.com/technology/xcode.html
* get homebrew: https://github.com/mxcl/homebrew/wiki/installation

Ruby and rubygems should already be installed in OS X, unless you manually removed them.

```bash
gem install rails
brew install postgis
brew install sphinx --pgsql
brew install imagemagick wkhtmltopdf
```

It may be necessary to install the pg gem manually with `env ARCHFLAGS="-arch x86_64" gem install pg` if you run into problems compiling against different architectures later on.  If you hit problems, you can view the arch a particular file was compiled against with `which ruby`.

## Ubuntu

Should be pretty similar except with apt.  Recent versions of the sphinxsearch package should work fine. For troubleshooting, see

* https://github.com/inaturalist/inaturalist/issues/187

If you're running into errors with RGeo, e.g. `RGeo::Error::UnsupportedOperation: Method Geometry#contains? not defined`, make sure you've installed the geos dev libraries, e.g.

```bash
sudo aptitude install libgeos-dev
sudo aptitude install libgeos++-dev
bundle exec gem uninstall rgeo
bundle update rgeo
```

## Windows

While a lot of the application will run in Windows, there are some underlying libraries that might be hard or impossible to install (imagemagick, wkhtmltopdf, etc), so we don't really recommend developing with Windows.

# Set Up the Database

```bash
createdb template_postgis
psql template_postgis -c "UPDATE pg_database SET datistemplate = TRUE WHERE datname = 'template_postgis'"
psql template_postgis < /path/to/postgis.sql
psql template_postgis < /path/to/spatial_ref_sys.sql
```

Note that this approach depends on leaving the `template` option in the `database.yml` file.  In theory Rails will use `template_postgis` as a template when creating the databases for each environment, and copy all the PostGIS functions over accordingly.  This is particularly important for testing, where the database is constantly getting dropped and re-created.  

If you want to use a separate postgres user to connect you will need to futz with permissions.  Paths to the postgis files vary based on how you set it up.  If you installed it with homebrew, they should be be somewhere like `/usr/local/Cellar/postgis/1.5.2/share/postgis/postgis.sql`. If you installed `postgresql-9.3-postgis-2.1` on Ubuntu, it should be at `/usr/share/postgresql/9.3/contrib/postgis-2.1/postgis.sql`.

# Installing iNat

```bash
# Get the code
git clone git@github.com:inaturalist/inaturalist.git
cd inaturalist/

# Default config should work at first, but you will need to add API keys for things like 3rd party sign in
cp config/config.yml.example config/config.yml
cp config/database.yml.example config/database.yml
cp config/gmaps_api_key.yml.example config/gmaps_api_key.yml
cp config/smtp.yml.example config/smtp.yml
cp config/sphinx.yml.example config/sphinx.yml

# Set up your gems
bundle

# Load the schema
rake db:setup

# If you start running into rake version problems, try bundle exec rake instead
rake thinking_sphinx:index
rake thinking_sphinx:start

# Load seed data
rails r tools/load_sources.rb 
rails r tools/load_iconic_taxa.rb

# Try it out
rails s

# Don't forget to start Delayed Job
./script/delayed_job
```

# Optional

## Create Test Users, Observations, and Posts

```
rails r tools/load_dummy_users.rb   
rails r tools/load_dummy_observations.rb   
rails r tools/load_dummy_posts.rb   
```

# Production

While this guide won't go into detail on serving the app in production, we will note that there are a few additional dependencies, mostly related to minifying JS and CSS for the asset pipeline:

* Java
* some JS runtime (e.g. nodejs, see https://github.com/sstephenson/execjs)