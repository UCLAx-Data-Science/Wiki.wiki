It is possible to use the MongoDB desktop program to filter through the Twitter database to find tweets that have specific geographic coordinates.  The Instagram sourced tweets all contain this information, which MongoDB can turn into a geo-referenced map.  Using MongoDB's "graphic query" feature, we can filter out the information and attach it to a map.  We can also use the MongoDB program to zoom in on tweets in geographic areas of interest.

This is important because the samples of tweets are distributed across California, so if we are interested in just those originating in the vicinity of the boundary box, we can get pretty close to them with this too,

The presentation we developed can be accessed through the link below.  Feel free to download the PDF for reference.

[Presentation by Nicolaus, Asutosh, and Steven](https://github.com/seslezak/UCLAx-Data-Science/blob/master/DRAFT%20Mongo%20Instagram%20Geo.pdf)

[Presentation by Nicolaus, Asutosh, and Steven](https://github.com/seslezak/UCLAx-Data-Science/blob/master/DRAFT%20Mongo%20Instagram%20Geo.pdf)

# B. How to generate the pixel map : 

## B.1. Load required packages
```
import pandas as pd
from pymongo import MongoClient
import random
```
## B.2. Connect to the Mongo collection
```
mongo_client = MongoClient('this-mongo.cc', 27016)
database_reference = mongo_client.twitter
collection_reference = database_reference.instructor_test_group
```

## B.3. Pull the data
```
cur = collection_reference.find(non_null_geo, just_the_geo)
geo_list = list(cur)
```
```
geo_list_clean = []
for x in geo_list:
    x = { 'lat' : x['geo']['coordinates'][0],
          'long' : x['geo']['coordinates'][1]}
    geo_list_clean.append(x)
geo_df = pd.DataFrame(geo_list_clean)
```