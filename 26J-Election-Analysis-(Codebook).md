## Results

All tweets from Jun 10 00:00:00 until Jun 24 24:00:00:

    db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" } } )

**Result: 4,601,272**

All tweets from Jun 10 00:00:00 until Jun 24 24:00:00 containing the #26J hashtag:

    db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#26J.*", $options: "i" } } )

**Result: 625,686**

## PP-related hashtags

```
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#PartidoPopular.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#Afavor.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#BuenaGestión.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#EspañaEnSerio.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#YoVotoPP.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#VotaPP.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#EmpleoEnSerio.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#PP.*", $options: "i" } } )
```

|Hashtag|Count	|
|---	|---	|
|#PartidoPopular||
|#Afavor||
|#BuenaGestión||
|#EspañaEnSerio||
|#YoVotoPP|857|
|#VotaPP|49,358|
|#EmpleoEnSerio|0|
|#PP|105,712|
|**TOTAL:**||


## PSOE-related hashtags

```
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#PSOE.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#LaHoraDelSí.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#UnSíPorElCambio.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#MotivosParaElSí.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#PSC.*", $options: "i" } } )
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
|#LaHoraDelSí||
|#UnSíPorElCambio||
|#MotivosParaElSí||
|#PSC||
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
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#Ciudadanos.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#AlbertRivera.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#RutaCiudadana.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#ConIlusion.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#Ilusión.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#AlbertPresidente.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#IlusionNaranja.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#IlusiónNaranja.*", $options: "i" } } )
```

|Hashtag|Count	|
|---	|---	|
|#Ciudadanos||
|#AlbertRivera|3,972|
|#RutaCiudadana|347|
|#ConIlusion|106|
|#Ilusión|2,316|
|#AlbertPresidente|259|
|#IlusionNaranja|468|
|#IlusiónNaranja||

## Podemos-related hashtags

```
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#UNPAISCONTIGO.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#LeyDeImpunidad.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#Podemos.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#Unpaiscontigo.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#Unpaíscontigo.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#UnidosPodemos.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#TúHacesPodemos.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#SumamosParaGanar.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#LaSonrisaDeUnPaís.*", $options: "i" } } )
```

|Hashtag|Count	|
|---	|---	|
|#UNPAISCONTIGO||
|#LeyDeImpunidad||
|#Podemos||
|#Unpaiscontigo||
|#Unpaíscontigo||
|#UnidosPodemos||
|#TúHacesPodemos||
|#SumamosParaGanar||
|#LaSonrisaDeUnPaís||
