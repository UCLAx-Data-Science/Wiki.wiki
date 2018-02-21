It is possible to use the MongoDB desktop program to filter through the Twitter database to find tweets that have specific geographic coordinates.  The Instagram sourced tweets all contain this information, which MongoDB can turn into a geo-referenced map.  Using MongoDB's "graphic query" feature, we can filter out the information and attach it to a map.  We can also use the MongoDB program to zoom in on tweets in geographic areas of interest.

This is important because the samples of tweets are distributed across California, so if we are interested in just those originating in the vicinity of the boundary box, we can get pretty close to them with this tool.

The query used for the California map:

```
{source: '<a href="http://instagram.com" rel="nofollow">Instagram</a>'}
```

The query used for the zoom-in on Los Angeles:

```
{source: '<a href="http://instagram.com" rel="nofollow">Instagram</a>',coordinates: {$geoWithin: { $centerSphere: [ [ -118.4458645416889, 33.853173243813245 ], 0.020228893295032753 ]}}}
```

You could probably enter the coordinates for the boundary box to zoom in on the precise area.

The presentation we developed can be accessed through the link below.  Feel free to download the PDF for reference.

[Presentation by Nicolas, Asutosh, and Steven](https://github.com/seslezak/UCLAx-Data-Science/blob/master/DRAFT%20Mongo%20Instagram%20Geo.pdf)



# B. How to generate the pixel map : 
Using Python (pymongo client for MongoDB)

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
## B.4. Plot as a map.
This is done by assigning a matrix's cells a geo coordinates delimiters and then  
mapping the number of tweets coming from these geo coordinates :   
```
lat_max = geo_df['lat'].max()
lat_min = geo_df['lat'].min()
long_max = geo_df['long'].max()
long_min = geo_df['long'].min()
```
```
def drawMap(n):
    MapMatrix = [[0 for x in range(n)] for y in range(n)] 
    long_bin_width = (long_max - long_min)
    lat_bin_width = (lat_max - lat_min)
    bin_width = max(long_bin_width,lat_bin_width )/n

    for i in range(n):
        lat_low = lat_min + (i) * bin_width
        lat_high = lat_min + (i+1) * bin_width
        in_lat_bin = (geo_df['lat']> lat_low) & (geo_df['lat']<= lat_high)
        for j in range(n):
            long_high = long_min + (j+1) * bin_width
            long_low = long_min + j * bin_width
            in_long_bin = (geo_df['long']> long_low) & (geo_df['long']<= long_high)

            MapMatrix[n-i-1][j] = (in_long_bin & in_lat_bin).sum()
    
    plt.imshow(np.log(MapMatrix))
    plt.colorbar()  
    plt.show()
```
```
drawMap(20)
```
