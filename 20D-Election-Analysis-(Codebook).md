# Electoral campaign

All tweets from Dec 4 00:00:00 until Dec 18 24:00:00:

    db.twitterStatus20D.count( { timestamp_ms: { $gte: "1449183600000", $lt: "1450479600000" } } )

**Result: 8.398.033**

All tweets from Dec 4 00:00:00 until Dec 18 24:00:00 containing the #20D hashtag:

        db.twitterStatus20D.count( { timestamp_ms: { $gte: "1449183600000", $lt: "1450479600000" }, text: { $regex: ".*#20D.*", $options: "i" } } )

**Result: 571.494**

## PP-related hashtags

|Hashtag|Count	|
|---	|---	|
|#YoVotoPP|60869|
|#VotaPP|70514|
|#EmpleoEnSerio|1650|
|#PP|105242|
|**TOTAL:**|238275|

## PSOE-related hashtags

|Hashtag|Count	|
|---	|---	|
|#PSOE|186918|
|#OrgulloSocialista|11215|
|#FemForaRajoy|4461|
|#SomLaSolucio|3000|
|#UnFuturoParaLaMayoría|15096|
|#ElCambioqueUne|2847|
|#VOTAPSOE|223442|
|#PedroPresidente|99104|
|**TOTAL:**|546083|

## Ciudadanos-related hashtags

|Hashtag|Count	|
|---	|---	|
|#AlbertRivera|7328|
|#RutaCiudadana|13822|
|#ConIlusion|9331|
|#Ilusión|6671|
|#AlbertPresidente|36697|
|#IlusionNaranja|10601|

## Podemos-related hashtags

|Hashtag|Count	|
|---	|---	|
|#UNPAISCONTIGO|31096|
|#LeyDeImpunidad|7161|
|#Podemos|312508|
|#Unpaiscontigo|31096|
|#Unpaíscontigo|8001|

## Democràcia i llibertat hashtags

|Hashtag|Count	|
|---	|---	|
|#possible|44214|

## ERC hashtags

|Hashtag|Count	|
|---	|---	|
|#SomRepública|11622|


## Voting-related hashtags

|Hashtag|Count|
|---|---|
|RescataMiVoto|2780|
|NOalVotoRogado|324|
|ValoraTuVoto|27|
|VotoRogadoVotoRobado|1100|

*rogado* --> 8125


# All words via Map / Reduce

```
var map = function() {  
    var text = this.text;
    var timestamp_ms = parseInt(this.timestamp_ms);
    if(timestamp_ms >= 1449183600000 && timestamp_ms <= 1450479600000 && text) {
        // quick lowercase to normalize per your requirements
        text = text.toLowerCase().split(" "); 
        for (var i = text.length - 1; i >= 0; i--) {
            // might want to remove punctuation, etc. here
            if (text[i])  {      // make sure there's something
               emit(text[i], 1); // store a 1 for each word
            }
        }
    }
};
```

```
var reduce = function( key, values ) {    
    var count = 0;    
    values.forEach(function(v) {            
        count +=v;    
    });
    return count;
};
```

```
> db.twitterStatus20D.mapReduce(map, reduce, {out: "20D_word_count"})
```

Get the most used ones:

    db['20D_word_count'].find().sort( { "value": -1 } ).limit( 100 )

Get tweets with coordinates that mention a specific hashtag:

    db.twitterStatus20D.aggregate ( [ { $match: { timestamp_ms: { $gte: "1449183600000", $lt: "1450479600000" }, coordinates: { $ne: null }, text: { $regex: ".*#RescataMiVoto.*", $options: "i" } } }, { $out: "20D_coordinates_RescataMiVoto" } ] )