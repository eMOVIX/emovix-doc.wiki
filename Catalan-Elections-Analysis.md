# Analysis of the Catalan Elections 2015

**Time period:** 27/09/2015 09:00 - 27/09/2015 20:00

```
db.twitterStatus.aggregate( [
    { $match: {"timestamp_ms": { $gte: "1443337200000", $lt: "1443376800000" } } },
    { $out : "twitterStatusCatalanElections" }
] )
```

**Tweet count:** 1.264.308

***

**Text filter:** Anything containing the ```#27S``` hashtag

    db.twitterStatusCatalanElectionsFiltered.insert(db.twitterStatusCatalanElections.find({"text": {$regex: ".*#27S.*"}}).toArray())

**Tweet count:** 1.068

***

Languages:

    db.twitterStatusCatalanElectionsFiltered.aggregate( { "$group": { "_id": "$lang", "count": { "$sum": 1 } } } )

```
{ "_id" : "cy", "count" : 1 }
{ "_id" : "et", "count" : 8 }
{ "_id" : "no", "count" : 7 }
{ "_id" : "de", "count" : 2 }
{ "_id" : "es", "count" : 673 }
{ "_id" : "sl", "count" : 8 }
{ "_id" : "und", "count" : 50 }
{ "_id" : "it", "count" : 37 }
{ "_id" : "en", "count" : 66 }
{ "_id" : "ht", "count" : 11 }
{ "_id" : "fi", "count" : 10 }
{ "_id" : "bs", "count" : 1 }
{ "_id" : "vi", "count" : 1 }
{ "_id" : "pt", "count" : 81 }
{ "_id" : "hr", "count" : 1 }
{ "_id" : "sk", "count" : 1 }
{ "_id" : "pl", "count" : 1 }
{ "_id" : "ro", "count" : 26 }
{ "_id" : "hu", "count" : 5 }
{ "_id" : "fr", "count" : 78 }
```

