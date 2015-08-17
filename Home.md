Welcome to the CharismaticLupine wiki!

**We Are:** a group of charismatics lupins.


## Database Setup
To build the database:

* install and run [PostgreSQL](http://postgresapp.com/).  *we recommend the postgres App over the homebrew instillation*
  * to initialize the database, navigate to the repo and run `./init.sh`.
  * to drop and rebuild the database, run `./reInit.sh`.
* run `node app/server` to start the server.

## Populate the Database with Sample Data
* run server with `nodemon server/server.js
* in a new tab, run `./loadSampleData.sh`

## API Endpoints
POST `/physical`
  * create new physical
  * request body should be JSON: `{ "geo": [x,y] }`, where x=longitude and y=latitude using the CRS WGS-84 (EPSG:4326).

GET `/physical`
  * return GeoJSON representation of all physicals, where `geojson.features` is an array of JSON objects representing all physicals.  (*see notes on GeoJSON spec below*)

GET `/physical/id/:id`
  * return GeoJSON representation of one physical with the specified id.  If no id exists, `geoJSON.features` will be an empty array.

GET `/physical/:location`
  * return GeoJSON representation of all physicals within some distance of :location.
  * :location should be of the form x,y or longitude,latitude.  E.g. GET `/physical/-122.3955,37.7610`.  
  * proximity distance is specified within `physicalController.js` in the `getNearbyPhysicals()` controller.
  * *note*: for consistency and to avoid conflicts with other routes, should this route be changed to `/physical/location/:location`?


## GeoJSON spec
All `/physical` route responses are formatted as [GeoJSON](http://geojson.org/) Feature Collections containing only point features.

```JSON
{
  "type": "FeatureCollection",
  "features" : [
    {
      "type": "Feature",
      "properties": { "prop": "val", ... }, 
      "geometry": { "type": "Point", "coordinates":[x,y] }
    },
    ...
  ]
}
```
* individual data points are stored as an array in `geojson.features`
* a data point's properties are stored in `feature.properties`
* a data point's point geometry is stored as an [x,y] array in `feature.geometry.coordinates`
