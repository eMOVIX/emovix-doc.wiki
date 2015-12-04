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

**Raw file:** [27S.json](https://raw.githubusercontent.com/eMOVIX/emovix-doc/master/catalan-elections/27S.json)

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

| Language Code 	| Language Name 	| # Tweets 	|
|---------------	|---------------	|----------	|
| es            	| Spanish       	| 673      	|
| pt            	| Portuguese    	| 81       	|
| fr            	| French        	| 78       	|
| en            	| English       	| 66       	|
| und           	| Undefined     	| 50       	|
| it            	| Italian       	| 37       	|
| ro            	| Romanian      	| 26       	|
| ht            	| Haitian       	| 11       	|
| fi            	| Finnish       	| 10       	|
| sl            	| Slovenian     	| 8        	|
| et            	| Estonian      	| 8        	|
| no            	| Norwegian     	| 7        	|
| hu            	| Hungarian     	| 5        	|
| de            	| German        	| 2        	|
| cy            	| Welsh         	| 1        	|
| bs            	| Bosnian       	| 1        	|
| vi            	| Vietnamese    	| 1        	|
| hr            	| Croatian      	| 1        	|
| sk            	| Slovak        	| 1        	|
| pl            	| Polish        	| 1        	|


## Distribution of tweets grouped by day

### Map function

```
function map_groupDay() {
    // Turn ObjectId --> ISODate
    var date = this._id.getTimestamp();
    // Format the date however you want
    var year = date.getFullYear();
    var month = date.getMonth();
    var day = date.getDate();

    // Yields date string as key, 1 as value
    emit(year+"-"+month+"-"+day, 1);
}
```

### Reduce function

```
function reduce_groupDay(keys, values) {
    var result = 0;
    values.forEach(function (value) {result += 1;});
    return {"date":keys, "docs":result};
}
```

### Execution

```
db.twitterStatus.mapReduce( map_groupDay, reduce_groupDay, { out: "27S_tweetsPerDay" } )
```
