# Geography Code Book

## Obtain all Catalan tweets from the UK box:

```
db.uk_twitterStatus.aggregate( [ { $match: { "language_detections.language": "ca" } }, { $out: "geo_uk_twitterStatus_ca" } ] )
```

## Obtain all Catalan tweets from the EU box:

```
db.eu_twitterStatus.aggregate( [ { $match: { "language_detections.language": "ca" } }, { $out: "geo_eu_twitterStatus_ca" } ] )
```
