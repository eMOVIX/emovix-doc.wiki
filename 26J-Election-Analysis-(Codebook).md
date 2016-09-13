# Electoral campaign

## Used Filters

List of all users, keywords and hashtags used as filters:

```
# Global hashtags
    "#26J",
    "#Elecciones26j",
    "#Elecciones2016",
    "#Elecciones26J",
    "#ReformaLaboral",
    "#RescataMiVoto",
    "#NOalVotoRogado",
    "#ValoraTuVoto",
    "#VotoRogado",
    "#VotoRobado",
    "#VotoRogadoVotoRobado",
    "#MareaGranate",
    # Partido Popular
    "#PartidoPopular",
    "#Afavor",
    u"#BuenaGestión",
    u"#EspañaEnSerio",
    "#VotaPP",
    "#PP",
    "#YoVotoPP",
    "#EmpleoEnSerio",
    # PSOE
    "#PSOE",
    u"#LaHoraDelSí",
    u"#UnSíPorElCambio",
    u"#MotivosParaElSí",
    "#PSC",
    "#FemForaRajoy",
    "#SomLaSolucio",
    "#OrgulloSocialista",
    "#VOTAPSOE",
    "#PedroPresidente",
    u"#UnFuturoParaLaMayoría",
    "ElCambioqueUne",
    # Ciudadanos-Partido de la Ciudadanía
    "#AlbertRivera",
    "#RutaCiudadana",
    "#ConIlusion",
    u"#Ilusión",
    "#Ciudadanos",
    "#AlbertPresidente",
    "#IlusionNaranja",
    u"#IlusiónNaranja",
    # Podemos
    "#Podemos",
    "#UnidosPodemos",
    "#UNPAISCONTIGO",
    u"#Unpaíscontigo",
    u"#TúHacesPodemos",
    "#LeyDeImpunidad",
    "#SumamosParaGanar",
    u"#LaSonrisaDeUnPaís",
    # Democràcia i llibertat
    "@DemocratesCAT", "@reagrupament", "#possible", "@20dl_cat", "@joseprull", "@joanbague",
    "@peresalo68", "@Ferran_Bel", "@franceschoms", "Artur Mas",
    # ERC
    "ERC", u"#SomRepública", "Esquerra_ERC", "@GabrielRufian", "@JoanTarda", "@junqueras", "@MartaRovira",
    "catalunyasi", "RTmetropolitanTour",
    # Euskal Herria Bildu
    "ehbildu", "BilduErabakira", "@ehbildu_legebil",
    # Unió
    "unio_cat", "@DuranLleida", u"#Solucions!", "@Marti_Barbera", "@Ramon_Espadaler", "Duran", "DuranLleida",
    # UPyD
    "UPyD", "#VotaUPYD", u"#MásEspaña", "@Herzogoff", "@sryuriaguilar",
    # Unidad Popular
    "Unidad Popular", "Unidadpopular__", "IzquierdaUnida", "UnidadPopular20D",
    # Partido Nacionalista Vasco
    "eajpnv", "PNV", "Egibar",
    # En Comú Podem
    "EnComu_Podem",
    # Nós-Candidatura Galega
    "noscgalega", "coalicion",
    # Coalición Canaria-Partido Nacionalista Canario
    "TDCanarias",
    # Compromís-Podemos-És el moment
    "EsElMoment", u"#ÉsElMoment",
    # Geroa Bai
    "geroabai",
    # En Marea
    "En_Marea", "GZtenquestar",
    # Education
    u"#Educación",
    "#Educacion",
    "LOMCE",
    "Empleo juvenil",
    "Ley Wert"
```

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
|#PartidoPopular|15,813|
|#Afavor|299,861|
|#BuenaGestión|41|
|#EspañaEnSerio|1,197|
|#YoVotoPP|857|
|#VotaPP|49,358|
|#EmpleoEnSerio|0|
|#PP|105,712|
|**TOTAL:**|472,839|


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
|#LaHoraDelSí|93|
|#UnSíPorElCambio|71,484|
|#MotivosParaElSí|1,279|
|#PSC|2,999|
|#OrgulloSocialista|6,920|
|#FemForaRajoy|4|
|#SomLaSolucio|0|
|#UnFuturoParaLaMayoría|5|
|#ElCambioqueUne|64|
|#VOTAPSOE|258,868|
|#PedroPresidente|2,246|
|**TOTAL:**|395,766|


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
|#Ciudadanos|26,271|
|#AlbertRivera|3,972|
|#RutaCiudadana|347|
|#ConIlusion|106|
|#Ilusión|2,316|
|#AlbertPresidente|259|
|#IlusionNaranja|468|
|#IlusiónNaranja|404|
|**TOTAL:**|34,143|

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
|#UNPAISCONTIGO|96|
|#LeyDeImpunidad|11|
|#Podemos|51,287|
|#Unpaiscontigo|96|
|#Unpaíscontigo|1|
|#UnidosPodemos|193,433|
|#TúHacesPodemos|483|
|#SumamosParaGanar|4,070|
|#LaSonrisaDeUnPaís|38,061|
|**TOTAL:**|287,538|

## Social Movements-related hashtags

```
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#RescataMiVoto.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#NOalVotoRogado.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#ValoraTuVoto.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#VotoRogado.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#VotoRobado.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#VotoRogadoVotoRobado.*", $options: "i" } } )
db.j26_twitterStatus.count( { timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" }, text: { $regex: ".*#MareaGranate.*", $options: "i" } } )
```



## Export data

```
mongoexport --type=csv -d emovix -c j26_twitterStatus -f "timestamp_ms","text","coordinates.coordinates.0","coordinates.coordinates.1","place.country","user.screen_name" -o j26_coord.csv -q '{ timestamp_ms: { $gte: "1465509600000", $lt: "1466805600000" } }'
```