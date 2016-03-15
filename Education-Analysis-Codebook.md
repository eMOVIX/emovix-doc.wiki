# Education Analysis for the Spanish Investiture Attempt

## Data gathered

[Tweets using the Twitter Streaming API](https://github.com/eMOVIX/emovix-twitter-streaming/blob/master/emovix_twitter_edu.py)


## Filtered Data

There are a total of 25 CSV files of filtered data. These files have been filtered by keyword and political party.

|    | lomce | ley wert | reforma laboral | #acuerdoreformas | educación |
|----|----------|----------|---|---|---|
| PP | lomce_pp.csv | ley-wert_pp.csv | reforma-laboral_pp.csv | acuerdoreformas_pp.csv | educacion_pp.csv |
| PSOE | lomce_psoe.csv | ley-wert_psoe.csv | reforma-laboral_psoe.csv | acuerdoreformas_psoe.csv | educacion_psoe.csv |
| Cs | lomce_cs.csv | ley-wert_cs.csv | reforma-laboral_cs.csv | acuerdoreformas_cs.csv | educacion_cs.csv |
| PODEMOS | lomce_podemos.csv | ley-wert_podemos.csv | reforma-laboral_podemos.csv | acuerdoreformas_podemos.csv | educacion_podemos.csv |
| IU | lomce_iu.csv | ley-wert_iu.csv | reforma-laboral_iu.csv | acuerdoreformas_iu.csv | educacion_iu.csv |

### Database Queries

#### LOMCE

```
mongoexport -d emovix -c edu_twitterStatus -q '{ "$and" : [ { "text": { $regex: ".*LOMCE.*", $options: "i" } }, { "$or": [ { "text": { $regex: ".*PP.*", $options: "i" } }, { "text": { $regex: ".*Partido Popular.*", $options: "i" } } ] } ] }' --out lomce_pp.csv --type csv --fields created_at,text

mongoexport -d emovix -c edu_twitterStatus -q '{ "$and" : [ { "text": { $regex: ".*LOMCE.*", $options: "i" } }, { "$or": [ { "text": { $regex: ".*PSOE.*", $options: "i" } }, { "text": { $regex: ".*Partido Socialista.*", $options: "i" } } ] } ] }' --out lomce_psoe.csv --type csv --fields created_at,text

mongoexport -d emovix -c edu_twitterStatus -q '{ "$and" : [ { "text": { $regex: ".*LOMCE.*", $options: "i" } }, { "$or": [ { "text": { $regex: ".*Cs.*", $options: "i" } }, { "text": { $regex: ".*Ciudadanos.*", $options: "i" } } ] } ] }' --out lomce_cs.csv --type csv --fields created_at,text

mongoexport -d emovix -c edu_twitterStatus -q '{ "$and" : [ { "text": { $regex: ".*LOMCE.*", $options: "i" } }, { "text": { $regex: ".*PODEMOS.*", $options: "i" } } ] }' --out lomce_podemos.csv --type csv --fields created_at,text

mongoexport -d emovix -c edu_twitterStatus -q '{ "$and" : [ { "text": { $regex: ".*LOMCE.*", $options: "i" } }, { "$or": [ { "text": { $regex: ".*iunida.*", $options: "i" } }, { "text": { $regex: ".*Izquierda Unida.*", $options: "i" } } ] } ] }' --out lomce_iu.csv --type csv --fields created_at,text
```

#### Ley Wert

```
mongoexport -d emovix -c edu_twitterStatus -q '{ "$and" : [ { "text": { $regex: ".*Ley Wert.*", $options: "i" } }, { "$or": [ { "text": { $regex: ".*PP.*", $options: "i" } }, { "text": { $regex: ".*Partido Popular.*", $options: "i" } } ] } ] }' --out ley-wert_pp.csv --type csv --fields created_at,text

mongoexport -d emovix -c edu_twitterStatus -q '{ "$and" : [ { "text": { $regex: ".*Ley Wert.*", $options: "i" } }, { "$or": [ { "text": { $regex: ".*PSOE.*", $options: "i" } }, { "text": { $regex: ".*Partido Socialista.*", $options: "i" } } ] } ] }' --out ley-wert_psoe.csv --type csv --fields created_at,text

mongoexport -d emovix -c edu_twitterStatus -q '{ "$and" : [ { "text": { $regex: ".*Ley Wert.*", $options: "i" } }, { "$or": [ { "text": { $regex: ".*Cs.*", $options: "i" } }, { "text": { $regex: ".*Ciudadanos.*", $options: "i" } } ] } ] }' --out ley-wert_cs.csv --type csv --fields created_at,text

mongoexport -d emovix -c edu_twitterStatus -q '{ "$and" : [ { "text": { $regex: ".*Ley Wert.*", $options: "i" } }, { "text": { $regex: ".*PODEMOS.*", $options: "i" } } ] }' --out ley-wert_podemos.csv --type csv --fields created_at,text

mongoexport -d emovix -c edu_twitterStatus -q '{ "$and" : [ { "text": { $regex: ".*Ley Wert.*", $options: "i" } }, { "$or": [ { "text": { $regex: ".*iunida.*", $options: "i" } }, { "text": { $regex: ".*Izquierda Unida.*", $options: "i" } } ] } ] }' --out ley-wert_iu.csv --type csv --fields created_at,text
```

#### Reforma Laboral

```
mongoexport -d emovix -c edu_twitterStatus -q '{ "$and" : [ { "text": { $regex: ".*Reforma Laboral.*", $options: "i" } }, { "$or": [ { "text": { $regex: ".*PP.*", $options: "i" } }, { "text": { $regex: ".*Partido Popular.*", $options: "i" } } ] } ] }' --out reforma-laboral_pp.csv --type csv --fields created_at,text

mongoexport -d emovix -c edu_twitterStatus -q '{ "$and" : [ { "text": { $regex: ".*Reforma Laboral.*", $options: "i" } }, { "$or": [ { "text": { $regex: ".*PSOE.*", $options: "i" } }, { "text": { $regex: ".*Partido Socialista.*", $options: "i" } } ] } ] }' --out reforma-laboral_psoe.csv --type csv --fields created_at,text

mongoexport -d emovix -c edu_twitterStatus -q '{ "$and" : [ { "text": { $regex: ".*Reforma Laboral.*", $options: "i" } }, { "$or": [ { "text": { $regex: ".*Cs.*", $options: "i" } }, { "text": { $regex: ".*Ciudadanos.*", $options: "i" } } ] } ] }' --out reforma-laboral_cs.csv --type csv --fields created_at,text

mongoexport -d emovix -c edu_twitterStatus -q '{ "$and" : [ { "text": { $regex: ".*Reforma Laboral.*", $options: "i" } }, { "text": { $regex: ".*PODEMOS.*", $options: "i" } } ] }' --out reforma-laboral_podemos.csv --type csv --fields created_at,text

mongoexport -d emovix -c edu_twitterStatus -q '{ "$and" : [ { "text": { $regex: ".*Reforma Laboral.*", $options: "i" } }, { "$or": [ { "text": { $regex: ".*iunida.*", $options: "i" } }, { "text": { $regex: ".*Izquierda Unida.*", $options: "i" } } ] } ] }' --out reforma-laboral_iu.csv --type csv --fields created_at,text
```

#### AcuerdoReformas

```
mongoexport -d emovix -c edu_twitterStatus -q '{ "$and" : [ { "text": { $regex: ".*AcuerdoReformas.*", $options: "i" } }, { "$or": [ { "text": { $regex: ".*PP.*", $options: "i" } }, { "text": { $regex: ".*Partido Popular.*", $options: "i" } } ] } ] }' --out acuerdoreformas_pp.csv --type csv --fields created_at,text

mongoexport -d emovix -c edu_twitterStatus -q '{ "$and" : [ { "text": { $regex: ".*AcuerdoReformas.*", $options: "i" } }, { "$or": [ { "text": { $regex: ".*PSOE.*", $options: "i" } }, { "text": { $regex: ".*Partido Socialista.*", $options: "i" } } ] } ] }' --out acuerdoreformas_psoe.csv --type csv --fields created_at,text

mongoexport -d emovix -c edu_twitterStatus -q '{ "$and" : [ { "text": { $regex: ".*AcuerdoReformas.*", $options: "i" } }, { "$or": [ { "text": { $regex: ".*Cs.*", $options: "i" } }, { "text": { $regex: ".*Ciudadanos.*", $options: "i" } } ] } ] }' --out acuerdoreformas_cs.csv --type csv --fields created_at,text

mongoexport -d emovix -c edu_twitterStatus -q '{ "$and" : [ { "text": { $regex: ".*AcuerdoReformas.*", $options: "i" } }, { "text": { $regex: ".*PODEMOS.*", $options: "i" } } ] }' --out acuerdoreformas_podemos.csv --type csv --fields created_at,text

mongoexport -d emovix -c edu_twitterStatus -q '{ "$and" : [ { "text": { $regex: ".*AcuerdoReformas.*", $options: "i" } }, { "$or": [ { "text": { $regex: ".*iunida.*", $options: "i" } }, { "text": { $regex: ".*Izquierda Unida.*", $options: "i" } } ] } ] }' --out acuerdoreformas_iu.csv --type csv --fields created_at,text
```
#### Educación

```
mongoexport -d emovix -c edu_twitterStatus -q '{ "$and" : [ { "text": { $regex: ".*Educación.*", $options: "i" } }, { "$or": [ { "text": { $regex: ".*PP.*", $options: "i" } }, { "text": { $regex: ".*Partido Popular.*", $options: "i" } } ] } ] }' --out educacion_pp.csv --type csv --fields created_at,text

mongoexport -d emovix -c edu_twitterStatus -q '{ "$and" : [ { "text": { $regex: ".*Educación.*", $options: "i" } }, { "$or": [ { "text": { $regex: ".*PSOE.*", $options: "i" } }, { "text": { $regex: ".*Partido Socialista.*", $options: "i" } } ] } ] }' --out educacion_psoe.csv --type csv --fields created_at,text

mongoexport -d emovix -c edu_twitterStatus -q '{ "$and" : [ { "text": { $regex: ".*Educación.*", $options: "i" } }, { "$or": [ { "text": { $regex: ".*Cs.*", $options: "i" } }, { "text": { $regex: ".*Ciudadanos.*", $options: "i" } } ] } ] }' --out educacion_cs.csv --type csv --fields created_at,text

mongoexport -d emovix -c edu_twitterStatus -q '{ "$and" : [ { "text": { $regex: ".*Educación.*", $options: "i" } }, { "text": { $regex: ".*PODEMOS.*", $options: "i" } } ] }' --out educacion_podemos.csv --type csv --fields created_at,text

mongoexport -d emovix -c edu_twitterStatus -q '{ "$and" : [ { "text": { $regex: ".*Educación.*", $options: "i" } }, { "$or": [ { "text": { $regex: ".*iunida.*", $options: "i" } }, { "text": { $regex: ".*Izquierda Unida.*", $options: "i" } } ] } ] }' --out educacion_iu.csv --type csv --fields created_at,text
```

### Educación - Related words

All tweets containing the "Educación" keyword.

```
mongoexport -d emovix -c edu_twitterStatus -q '{ "text" : { $regex: ".*Educación.*", $options: "i" } }' --out educacion.csv --type csv --fields text
```

Then, see which words are most used around the "Educación" keyword.

