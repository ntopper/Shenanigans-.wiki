
## Class Diagram

![](http://i.imgur.com/9p4LiwX.png)

LatitudeList and LongitudeList associate a latitude or longitude with a set of Shenanigan Id's.   
   
  
Each Shenanigan has a Content attribute, which holds a JSON string, as well as a time stamp specifying when the entry was created and when the entry is to be depreciated. 
    
The Search utility is instantiated with a latitude, longitude, range (kilometers) and N, the number of entries to fetch (optional). getShenanigans() returns a list of up to N (or the maximum defined in the configuration) Shenanigan models.  

## Search Algorithm

1. Find all latitudes in range (use 'haversine' formula)   
2. Find all Longitudes in range (use 'haversine' formula)   
   
    If no lattitudes or longitudes in range: return empty list    
    Else:    
    3.

## Database Schema

![](http://i.imgur.com/e8Z9Oup.png)
