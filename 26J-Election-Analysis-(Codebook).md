## Results

All tweets from Jun 10 00:00:00 until Jun 24 24:00:00:

    db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" } } )

**Result: 4,601,272**

All tweets from Jun 10 00:00:00 until Jun 24 24:00:00 containing the #26J hashtag:

    db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#26J.*", $options: "i" } } )

**Result: 625,686**

## PP-related hashtags

```
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#YoVotoPP.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#VotaPP.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#EmpleoEnSerio.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#PP.*", $options: "i" } } )
```

|Hashtag|Count	|
|---	|---	|
|#YoVotoPP|857|
|#VotaPP|49,358|
|#EmpleoEnSerio|0|
|#PP|105,712|
|**TOTAL:**||

## PSOE-related hashtags

```
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#PSOE.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#OrgulloSocialista.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#FemForaRajoy.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#SomLaSolucio.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#UnFuturoParaLaMayoría.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#ElCambioqueUne.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#VOTAPSOE.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#PedroPresidente.*", $options: "i" } } )
```

|Hashtag|Count	|
|---	|---	|
|#PSOE|51,804|
|#OrgulloSocialista|6,920|
|#FemForaRajoy|4|
|#SomLaSolucio|0|
|#UnFuturoParaLaMayoría|5|
|#ElCambioqueUne|64|
|#VOTAPSOE|258868|
|#PedroPresidente|2,246|
|**TOTAL:**||

## Ciudadanos-related hashtags

```
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#AlbertRivera.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#RutaCiudadana.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#ConIlusion.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#Ilusión.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#AlbertPresidente.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#IlusionNaranja.*", $options: "i" } } )
```

|Hashtag|Count	|
|---	|---	|
|#AlbertRivera||
|#RutaCiudadana||
|#ConIlusion||
|#Ilusión||
|#AlbertPresidente||
|#IlusionNaranja||

## Podemos-related hashtags

|Hashtag|Count	|
|---	|---	|
|#UNPAISCONTIGO||
|#LeyDeImpunidad||
|#Podemos||
|#Unpaiscontigo||
|#Unpaíscontigo||
