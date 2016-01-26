```
db.twitterStatus.aggregate( [
    { $match: {"lang": "es" },
    { $out : "twitterStatusDigitalization" }
] )
```

    db.twitterStatusDigitalization.count( { text: { $regex: ".*facebook.*", $options: "i" } } )
    db.twitterStatusDigitalization.count( { text: { $regex: ".*google+.*", $options: "i" } } )
    db.twitterStatusDigitalization.count( { text: { $regex: ".*instagram.*", $options: "i" } } )
    db.twitterStatusDigitalization.count( { text: { $regex: ".*twitter.*", $options: "i" } } )
    db.twitterStatusDigitalization.count( { text: { $regex: ".*linkedin.*", $options: "i" } } )
