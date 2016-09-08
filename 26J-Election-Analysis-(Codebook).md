## Results

All tweets from Jun 10 00:00:00 until Jun 24 24:00:00:

    db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" } } )

**Result: 4.601.272**

All tweets from Jun 10 00:00:00 until Jun 24 24:00:00 containing the #26J hashtag:

    db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#26J.*", $options: "i" } } )

**Result: 625.686**

## PP-related hashtags

|Hashtag|Count	|
|---	|---	|
|#YoVotoPP||
|#VotaPP||
|#EmpleoEnSerio||
|#PP||
|**TOTAL:**||
