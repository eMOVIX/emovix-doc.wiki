# Geography Code Book

## Obtain all Catalan tweets from the UK box:

```
db.uk_twitterStatus.aggregate( [ { $match: { "language_detections.language": "ca" } }, { $out: "geo_uk_twitterStatus_ca" } ] )
```

## Obtain all Catalan tweets from the EU box:

```
db.eu_twitterStatus.aggregate( [ { $match: { "language_detections.language": "ca" } }, { $out: "geo_eu_twitterStatus_ca" } ] )
```


## Export the data (CSV) --- Exported with MongoChef.

```
mongoexport --type=csv --host emovixdb.storm -d emovix -c geo_uk_twitterStatus_ca -q '{"language_detections.isReliable": true}' -f "id","text",coordinates,"created_at","timestamp_ms","entities.hashtags","place","source","user.id","user.location","user.screen_name","user.name" -o geo_uk_twitterStatus_ca.csv
```

```
mongoexport --type=csv --host emovixdb.storm -d emovix -c geo_eu_twitterStatus_ca -q '{"language_detections.isReliable": true}' -f "id","text",coordinates,"created_at","timestamp_ms","entities.hashtags","place","source","user.id","user.location","user.screen_name","user.name" -o geo_eu_twitterStatus_ca.csv
```