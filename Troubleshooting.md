Murphy's Law holds.  ALWAYS.

# Invalid Geometries

PostGIS can be pretty permissive about invalid geometries, even though they tend to cause pg_dump and other functions to choke. Hunting down the problematic rows can be a serious pain since they usually cause ST_IsValid() to choke as well, so it's hard to find them programmatically. My (kueda) approach usually starts with running

`ruby tools/psql_batch.rb -d inaturalist_production -m 60000 "UPDATE place_geometries SET geom = cleangeometry(geom) WHERE not st_isvalid(geom)"`

That will run through place_geometries in batches of 1000 and run [cleanGeometry](http://trac.osgeo.org/postgis/wiki/UsersWikiCleanPolygons) on all geometries that are not valid, so it will fix things that are broken and can be fixed. It will spit out a lot of the geometry errors it's fixing and show you the batch where they occur, but some of the errors won't be fixed, like

    ERROR:  POSTGIS2GEOS conversion failed
    CONTEXT:  PL/pgSQL function "cleangeometry" line 19 at assignment

At that point I try to narrow things down with psql using a query like

`select id, place_id, st_isvalidreason(geom) from place_geometries where not st_isvalid(geom) and id BETWEEN 5000 AND 5999;`

until I find the offending rows. Usually I have to delete them.  You might try the [zero buffer trick](http://www.weogeo.com/blog/Finding-Invalid-Geometry-Part-3_-_PostGIS.html), but I doubt it will work for everything.

If anyone can think of a good way to automate this, chime in!