# Electoral campaign

All tweets from Dec 4 00:00:00 until Dec 18 24:00:00:

    db.twitterStatus20D.count( { timestamp_ms: { $gte: "1449183600000", $lt: "1450479600000" } } )

**Result: 8.398.033**

All tweets from Dec 4 00:00:00 until Dec 18 24:00:00 containing the #20D hashtag:

    db.twitterStatus20D.count( { timestamp_ms: { $gte: "1449183600000", $lt: "1450479600000" }, text: { $regex: ".*#20D.*" } } )

**Result: 563.285**

## PP-related hashtags

    db.twitterStatus20D.count( { timestamp_ms: { $gte: "1449183600000", $lt: "1450479600000" }, text: { $regex: ".*#YoVotoPP.*" } } )
    db.twitterStatus20D.count( { timestamp_ms: { $gte: "1449183600000", $lt: "1450479600000" }, text: { $regex: ".*#VotaPP.*" } } )
    db.twitterStatus20D.count( { timestamp_ms: { $gte: "1449183600000", $lt: "1450479600000" }, text: { $regex: ".*#EmpleoEnSerio.*" } } )


|Hashtag|Count	|
|---	|---	|
|#YoVotoPP|49.339|
|#VotaPP|60.736|
|#EmpleoEnSerio|1.615|
|#PP   	|94.140	|

## PSOE-related hashtags

|Hashtag|Count	|
|---	|---	|
|#PSOE|170.736|
|#OrgulloSocialista|10.254|
|#FemForaRajoy||
|#SomLaSolucio||
|#UnFuturoParaLaMayoría|14.891|
|#ElCambioqueUne|2847|
|#VOTAPSOE||
|#PedroPresidente||