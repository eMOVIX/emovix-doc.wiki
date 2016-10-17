# MongoDB Useful Queries

## Log Rotation

MongoDB creates a log file under `/var/log/mongod/` that can get quite large. Log rotation allows to archive the current log file and start a new one. This way, the large file can be deleted or moved somewhere else.

The following command can be executed from the mongo shell:

```
use admin
db.runCommand( { logRotate : 1 } )
```

## Other queries

Count all Tweets with language detections:

    db.twitterStatus.count( { "language_detections.language": { $exists: true } } )

Get all Tweets detected as Catalan:

    db.twitterStatus.find ( { "language_detections.language": "ca" } )

Get all Tweets with a specific substring in their text:

    db.twitterStatus20D.find( { "text" : { $regex: ".*#SomRepública.*", $options: "i" } } )

Get a list of all the tweet languages and the number of tweets for each one:

    db.twitterStatus.aggregate( { "$group": { "_id": "$lang", "count": { "$sum": 1 } } } )


Remove all tweets with a specific language:

    db.twitterStatus.remove ( { "lang": "ja" } )

Add a new Twitter user monitor:

    db.twitterUserMonitor.insert( { "screen_name": "user", "enabled": true } )

Remove specific fields from all the tweet documents:

    db.twitterStatus.update ( {}, {$unset: { contributors: "", truncated: "", is_quote_status: "", in_reply_to_status_id: "", in_reply_to_screen_name: "", in_reply_to_user_id: "", favorited: "", in_reply_to_user_id_str: "", filter_level: "", in_reply_to_status_id_str: "" } }, {multi: true} )

    db.twitterStatus.update ( {}, {$unset: { "user.profile_use_background_image": "", "user.default_profile_image": "", "user.verified": "", "user.profile_image_url_https": "", "user.profile_sidebar_fill_color": "", "user.profile_text_color": "", "user.profile_sidebar_border_color": "", "user.id_str": "", "user.profile_background_color": "", "user.profile_background_image_url_https": "", "user.utc_offset": "", "user.profile_link_color": "", "user.profile_image_url": "", "user.following": "", "user.profile_background_image_url": "", "user.profile_background_tile": "", "user.notifications": "", "user.created_at": "", "user.contributors_enabled": "", "user.protected": "", "user.default_profile": "", "user.is_translator": ""} }, {multi: true} )

Update a specific field from a document:

    db.twitterUserMonitor.update( { screen_name: "dipta_cat" }, { $set: { screen_name: "Dipta_cat" } }, false, true )

Find tweets between two dates ([here](http://www.ruddwire.com/handy-code/date-to-millisecond-calculators/) to convert to milliseconds):

    db.twitterStatus.count( { timestamp_ms: { "$gte": "1443337200000", "$lt": "1443376800000" } })

Insert the results of a query to a new collection:

    db.twitterStatus27S.insert(db.twitterStatus.find({"text": {$regex: ".*#27S.*"}}).toArray())

A more efficient way to do that:

```
db.twitterStatus.aggregate( [
    { $match: {"text": {$regex: ".*#27S.*"} } },
    { $out : "twitterStatus27S" }
] )
```

Export a collection to CSV format:

    mongoexport --type=csv -d emovix -c twitterStatusCatalanElectionsFiltered -f "id","text","coordinates","timestamp_ms","entities.hashtags","user.id","user.location","user.screen_name","user.name" -o 27S.csv


Create a geospatial index:

    db.twitterStatus.createIndex( { coordinates: "2dsphere" } )

Query a geospatial index:

    db.twitterStatus.find( { coordinates: { $near: { $geometry: { type: "Point", coordinates: [2.1639, 41.389] }, $maxDistance: 1000 } } } )


Get documents with specific keywords:

```
db.twitterStatus.aggregate(
[
  { $match:
    { "text":
      { $in:
        [
          /.*europa.*/i, /.*identitat.*/i, /.*llengua.*/i, /.*anglès.*/i, 
          /.*.universitat*/i, /.*erasmus.*/i, /.*estudis.*/i, 
          /.*catalunya.*/i, /.*turista.*/i, /.*resident.*/i, 
          /.*immigrant.*/i, /.*europe.*/i, /.*identity.*/i, /.*language.*/i, 
          /.*english.*/i, /.*university.*/i, /.*studies.*/i, 
          /.*catalonia.*/i, /.*tourist.*/i, /.*resident.*/i
        ]
      }
    }
  },
  { $out: "twitterStatusIdentity" }
])
```

db.twitterStatus.aggregate(
[
  { $match:
    { "text":
      { $in:
        [
          /.*MareaGranate.*/i, /.*ANCEngland.*/i, /.*EscociaGranate.*/i, /.*15mlondon.*/i, 
          /.*.NoNosVamosPARIS*/i, /.*InjuveSpain.*/i, /.*juventudsin.*/i, 
          /.*RescataMiVoto.*/i, /.*NOalVotoRogado.*/i, /.*ValoraTuVoto.*/i, 
          /.*VotoRogadoVotoRobado.*/i, /.*TodoSobreMiVoto.*/i, /.*QueremosVotar.*/i, /.*VotoRogado.*/i, 
          /.*SinCienciaNoHayFuturo.*/i, /.*QueremosVotar.*/i, /.*Somos2Millones.*/i
        ]
      }
    }
  },
  { $out: "social_twitterStatus" }
])