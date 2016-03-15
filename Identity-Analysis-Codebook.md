# Identity Analysis Codebook

## DOCUMENT 1

All the Catalan tweets containing one of the following keywords: Europa, identitat, llengua, anglès, universitat, Erasmus, estudis, Catalunya, turista, resident, immigrant, Europe, identity, language, English, university, Erasmus, studies, Catalonia, tourist, resident, immigrant

```
mongoexport -d emovix -c twitterStatus -q '{ "$and" : [ { "language_detections.language": "ca" }, { "$or": [ { "text": { $regex: ".*Europa.*", $options: "i" } }, { "text": { $regex: ".*identitat.*", $options: "i" } }, { "text": { $regex: ".*llengua.*", $options: "i" } }, { "text": { $regex: ".*anglès.*", $options: "i" } }, { "text": { $regex: ".*universitat.*", $options: "i" } }, { "text": { $regex: ".*Erasmus.*", $options: "i" } }, { "text": { $regex: ".*estudis.*", $options: "i" } }, { "text": { $regex: ".*Catalunya.*", $options: "i" } }, { "text": { $regex: ".*turista.*", $options: "i" } }, { "text": { $regex: ".*resident.*", $options: "i" } }, { "text": { $regex: ".*immigrant.*", $options: "i" } }, { "text": { $regex: ".*Europe.*", $options: "i" } }, { "text": { $regex: ".*identity.*", $options: "i" } }, { "text": { $regex: ".*language.*", $options: "i" } }, { "text": { $regex: ".*English.*", $options: "i" } }, { "text": { $regex: ".*university.*", $options: "i" } }, { "text": { $regex: ".*studies.*", $options: "i" } }, { "text": { $regex: ".*Catalonia.*", $options: "i" } }, { "text": { $regex: ".*tourist.*", $options: "i" } }, { "text": { $regex: ".*resident.*", $options: "i" } }, { "text": { $regex: ".*immigrant.*", $options: "i" } } ] } ] }' --out identity_document1.csv --type csv --fields created_at,text
```

## DOCUMENT 2

All the tweets made within Catalonia containing one of the following keywords: Europa, identitat, llengua, anglès, universitat, Erasmus, estudis, Catalunya, turista, resident, immigrant, Europe, identity, language, English, university, Erasmus, studies, Catalonia, tourist, resident, immigrant

```
mongoexport -d emovix -c twitterStatus -q '{ "$and" : [ { "coordinates.coordinates" : { $geoWithin : { $box : [ [0, 40.42], [3.51 , 43] ] } } }, { "$or": [ { "text": { $regex: ".*Europa.*", $options: "i" } }, { "text": { $regex: ".*identitat.*", $options: "i" } }, { "text": { $regex: ".*llengua.*", $options: "i" } }, { "text": { $regex: ".*anglès.*", $options: "i" } }, { "text": { $regex: ".*universitat.*", $options: "i" } }, { "text": { $regex: ".*Erasmus.*", $options: "i" } }, { "text": { $regex: ".*estudis.*", $options: "i" } }, { "text": { $regex: ".*Catalunya.*", $options: "i" } }, { "text": { $regex: ".*turista.*", $options: "i" } }, { "text": { $regex: ".*resident.*", $options: "i" } }, { "text": { $regex: ".*immigrant.*", $options: "i" } }, { "text": { $regex: ".*Europe.*", $options: "i" } }, { "text": { $regex: ".*identity.*", $options: "i" } }, { "text": { $regex: ".*language.*", $options: "i" } }, { "text": { $regex: ".*English.*", $options: "i" } }, { "text": { $regex: ".*university.*", $options: "i" } }, { "text": { $regex: ".*studies.*", $options: "i" } }, { "text": { $regex: ".*Catalonia.*", $options: "i" } }, { "text": { $regex: ".*tourist.*", $options: "i" } }, { "text": { $regex: ".*resident.*", $options: "i" } }, { "text": { $regex: ".*immigrant.*", $options: "i" } } ] } ] }' --out identity_document2.csv --type csv --fields created_at,text
```

```
db.twitterStatus.aggregate(
    [
        { $match: { "coordinates.coordinates" : { $geoWithin : { $box : [ [0, 40.42], [3.51 , 43] ] } } } },
        { $out : "temp_Identity_Document2" } 
    ] )
```


```
mongoexport -d emovix -c temp_Identity_Document2 -q '{ "$or": [ { "text": { $regex: ".*Europa.*", $options: "i" } }, { "text": { $regex: ".*identitat.*", $options: "i" } }, { "text": { $regex: ".*llengua.*", $options: "i" } }, { "text": { $regex: ".*anglès.*", $options: "i" } }, { "text": { $regex: ".*universitat.*", $options: "i" } }, { "text": { $regex: ".*Erasmus.*", $options: "i" } }, { "text": { $regex: ".*estudis.*", $options: "i" } }, { "text": { $regex: ".*Catalunya.*", $options: "i" } }, { "text": { $regex: ".*turista.*", $options: "i" } }, { "text": { $regex: ".*resident.*", $options: "i" } }, { "text": { $regex: ".*immigrant.*", $options: "i" } }, { "text": { $regex: ".*Europe.*", $options: "i" } }, { "text": { $regex: ".*identity.*", $options: "i" } }, { "text": { $regex: ".*language.*", $options: "i" } }, { "text": { $regex: ".*English.*", $options: "i" } }, { "text": { $regex: ".*university.*", $options: "i" } }, { "text": { $regex: ".*studies.*", $options: "i" } }, { "text": { $regex: ".*Catalonia.*", $options: "i" } }, { "text": { $regex: ".*tourist.*", $options: "i" } }, { "text": { $regex: ".*resident.*", $options: "i" } }, { "text": { $regex: ".*immigrant.*", $options: "i" } } ] }' --out identity_document2.csv --type csv --fields created_at,text
```

## DOCUMENT 3

All the tweets containing the following keyword: ERASMUS

```
mongoexport -d emovix -c twitterStatus -q '{ "text": { $regex: ".*ERASMUS.*", $options: "i" } }' --out identity_document3.csv --type csv --fields created_at,text
```
