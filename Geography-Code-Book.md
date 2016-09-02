# Geography Code Book

## Obtain all Catalan tweets from the UK box:

```
db.uk_twitterStatus.aggregate( [ { $match: { "language_detections.language": "ca" } }, { $out: "geo_uk_twitterStatus_ca" } ] )
```

## Obtain all Catalan tweets from the EU box:

```
db.eu_twitterStatus.aggregate( [ { $match: { "language_detections.language": "ca" } }, { $out: "geo_eu_twitterStatus_ca" } ] )
```

## Export the data (TSV) using [MongoChef](http://3t.io/mongochef/)

1. Select the ```geo_uk_twitterStatus_ca``` collection.
2. Select 'Entire collection'.
3. Select 'CSV'.
4. Select 'TAB (\t)'.
5. Select fields: 'lang', 'text', 'created_at', 'coordinates.type', 'coordinates.coordinates.0', 'coordinates.coordinates.1', 'timestamp_ms', 'language_detections.0.confidence', 'source', 'place.country_code', 'place.url', 'place.country', 'place.place_type', 'place.bounding_box.type', 'place.bounding_box.coordinates.0.0.0', 'place.bounding_box.coordinates.0.0.1', 'place.bounding_box.coordinates.0.1.0', 'place.bounding_box.coordinates.0.1.1', 'place.bounding_box.coordinates.0.2.0', 'place.bounding_box.coordinates.0.2.1', 'place.bounding_box.coordinates.0.3.0', 'place.bounding_box.coordinates.0.3.1', 'place.full_name', 'place.name', 'id', 'user.lang', 'user.statuses_count', 'user.description', 'user.friends_count', 'user.url', 'user.time_zone', 'user.name', 'user.followers_count', 'user.screen_name', 'user.location', 'user.location_geocoding.type', user.location_geocoding.coordinates.0', 'user.location_geocoding.coordinates.1' 'user.favourites_count', 'user.geo_enabled', 'user.id', 'user.listed_count'
6. Select 'File' and save as 'geo_uk_twitterStatus_ca.tsv'.


Data: https://data.world/jvilaplana/catalan-tweets

## Export the data (CSV)

```
mongoexport --type=csv --host emovixdb.storm -d emovix -c geo_uk_twitterStatus_ca -q '{"language_detections.isReliable": true}' -f "id","text",coordinates,"created_at","timestamp_ms","entities.hashtags","place","source","user.id","user.location","user.screen_name","user.name" -o geo_uk_twitterStatus_ca.csv
```

```
mongoexport --type=csv --host emovixdb.storm -d emovix -c geo_eu_twitterStatus_ca -q '{"language_detections.isReliable": true}' -f "id","text",coordinates,"created_at","timestamp_ms","entities.hashtags","place","source","user.id","user.location","user.screen_name","user.name" -o geo_eu_twitterStatus_ca.csv
```