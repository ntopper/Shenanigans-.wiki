## API
    
### GET 

#### Input:
* Latitude
* Longitude
* Range
* N (optional)    

#### Output
 JSON containing metadata and content from N closest Shenanigans to given Latitude/Longitude within given range

### PUT

#### Input:
* Latitude
* Longitude
* Content
* Expiration    

#### Output
 adds new entry to corresponding tables, returns server status. 

## Class Diagram

![](http://i.imgur.com/9p4LiwX.png)

LatitudeList and LongitudeList associate a latitude or longitude with a set of Shenanigan Id's.   
   
  
Each Shenanigan has a Content attribute, which holds a JSON string, as well as a time stamp specifying when the entry was created and when the entry is to be depreciated. 
    
The Search utility is instantiated with a latitude, longitude, range (kilometers) and N, the number of entries to fetch (optional). getShenanigans() returns a list of up to N (or the maximum defined in the configuration) Shenanigan models.  

## Search Algorithm
   
Given a latitude, longitude, range, and N:   

1. Find all latitudes in range (use 'haversine' formula)   
2. Find all longitudes in range (use 'haversine' formula)   
3. If any latitudes and longitudes in range    
    4. Sort all lat/long pairs by distance    
    5. For each lat/long pair:    
        6. Join: (LattitudeList where latitude = latitude) and (LongitudeList where longitude = longitude)    
        7. Sort results by newest    
        8. For each ShenaniganID    
            if result list length < N:    
                9. Add Shenanigan to result list    
            else:    
                9. break    
10. Return result List
    

## Database Schema

![](http://i.imgur.com/e8Z9Oup.png)