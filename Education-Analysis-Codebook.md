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

#### Educación - All political parties

```
mongoexport -d emovix -c edu_twitterStatus -q '{ "$and" : [ { "text": { $regex: ".*Educación.*", $options: "i" } }, { "$or": [ { "text": { $regex: ".*PP.*", $options: "i" } }, { "text": { $regex: ".*Partido Popular.*", $options: "i" } }, { "text": { $regex: ".*PSOE.*", $options: "i" } }, { "text": { $regex: ".*Partido Socialista.*", $options: "i" } }, { "text": { $regex: ".*Cs.*", $options: "i" } }, { "text": { $regex: ".*Ciudadanos.*", $options: "i" } }, { "text": { $regex: ".*PODEMOS.*", $options: "i" } }, { "text": { $regex: ".*iunida.*", $options: "i" } }, { "text": { $regex: ".*Izquierda Unida.*", $options: "i" } } ] } ] }' --out educacion_all.csv --type csv --fields created_at,text
```
### Educación - Related words

All tweets containing the "Educación" keyword.

```
mongoexport -d emovix -c edu_twitterStatus -q '{ "text" : { $regex: ".*Educación.*", $options: "i" } }' --out educacion.csv --type csv --fields text
```

Then, see which words are most used around the "Educación" keyword.

```
#!/usr/bin/env python
# -*- coding: utf-8 -*-

import csv
from collections import Counter
from nltk.corpus import stopwords
import re
import string
from collections import Counter
import sys
import locale

locale.setlocale(locale.LC_ALL, 'es_ES')

cachedStopWords = stopwords.words("spanish")
pattern_stopwords = re.compile(r'\b(' + r'|'.join(stopwords.words('spanish')) + r')\b\s*')

counts = Counter()

def cleanTweet(text):
    result = text
    result = result.replace("ñ", "n")
    result = result.replace(".", " ")
    result = result.replace(",", " ")
    result = result.replace("“", "")
    result = result.replace("”", "")
    result = result.replace("…", "")
    result = result.replace("¿", "")
    result = result.replace("«", "")
    result = result.replace("»", "")
    result = pattern_stopwords.sub('', result)
    result = re.sub(r"(?:\@|https?\://)\S+", "", result)
    result = ' '.join([w.lower().strip().rstrip(string.punctuation)\
        .lstrip(string.punctuation).strip()\
        for w in result.split()\
        if w.strip().rstrip(string.punctuation).strip()])

    return result

if __name__ == "__main__":
    f = open('education2.csv', 'rU') # opens the csv file
    try:
        reader = csv.reader(f)
        for row in reader:
            result = ""
            if row:
                result = cleanTweet(row[0])
                counts.update(word for word in result.split())

    finally:
        f.close()

    ignore = ['educación','rt','la','el','https','en','q','los','es','de',
              'por','ser','d','ví','y','co','qué','un','con','a', '3', 'educaciÓn', 'que']

    for word in list(counts):
        if word in ignore:
            del counts[word]

    with sys.stdout as f:
        total_word_count = sum(counts.values())

        for word, count in counts.most_common(30):
            f.write('{: < 6} {:<7.2%} {}\n'.format(count, count / float(total_word_count), word))

        print "total"
        print total_word_count
```

```
 22355 0.74%   más
 19359 0.64%   calidad
 18057 0.60%   física
 17711 0.59%   pública
 13307 0.44%   superior
 13096 0.44%   no
 13093 0.44%   si
 11553 0.38%   ninos
 9048  0.30%   anos
 8921  0.30%   hoy
 8284  0.28%   mejor
 8080  0.27%   país
 7704  0.26%   sexual
 7187  0.24%   mala
 7038  0.23%   mundo
 6968  0.23%   derecho
 6939  0.23%   está
 6752  0.22%   gobierno
 6580  0.22%   ministerio
 6513  0.22%   ley
 6477  0.22%   salud
 6282  0.21%   gracias
 6175  0.21%   clases
 6053  0.20%   docentes
 5993  0.20%   estudiantes
 5820  0.19%   hijos
 5766  0.19%   media
 5462  0.18%   escuelas
 5391  0.18%   maestros
 5335  0.18%   igualdad

total
3001528
```