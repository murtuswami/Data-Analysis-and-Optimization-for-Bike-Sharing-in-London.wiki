As a starting point to solving the bike reposition problem, we want to understand how the supply and demand of bikes change at particular bike stations over time. The two relevant axis to analyze over are Temporal and Spatial. An effective way to visualize spatial characteristics are through mapping. 

We have two DataFrames, the bikestation spatial data and trip data with start and end locations corresponding to bike stations. 

## Creating Base Map
To start with we want to plot the location of the bike stations over a map of London. To this we will use [Folium](https://python-visualization.github.io/folium/). We create a map with coordinates pointing to Central London and adjust the zoom to an appropriate level. 

```python
map = folium.Map(location = [51.5073219, -0.1276474], tiles='cartodbdark_matter' , zoom_start = 13 )
```
This creates a base map for us to visualize the demand/supply data on. 

## Processing Demand/Supply 

We need some sort of way of estimating what the demand and supply would be at different points. We will take two approaches to this. 

* Demand/Supply at end of 24hours
* Demand/Supply at end of the week 

We can estimate these values in the following way. 

* Set demand at each station to 0 
* Iterate from 1-24 (for 24 hours) or 0-6 for weeks.
     * At each iteration record a bike leaving a station as an increase in demand (+1) and a bike arriving the station as decrease in demand (-1).
     * Divide the demand by the number of days/weeks respectively 

This will leave us with a DataFrame containing the the Bike Station's locations and their average demand at the end of the specified time period.

We calculate the days and weeks over the total period as follows 

```python
first = trips["Start Date"].min()
last = trips["Start Date"].max()
def diff(start, end):
    x = pd.to_datetime(end) - pd.to_datetime(start)
    return int(x / np.timedelta64(1, 'W'))
weeks = diff(first,last)
months = weeks /4
days = weeks * 7 
```

To analyze the data over time we a refactorable function with the following inputs 

```python
def processTripsOverTime(trips,bikeStations,av,range,t):
```
trips and bikeStations are the relevant DataFrames. Av is the number of weeks or days. Range is a range object for the iterations. t is a boolean specifying "W" for weeks and "D" for days. 

For weeks we call the function like so 
```python
bikeStations = processOverTime.processTripsOverTime(trips,bikeStations,weeks,range(0,6),"W")
```
and for days like so 
```python
bikeStations = processOverTime.processTripsOverTime(trips,bikeStations,days,range(1,25),"D")
```

### ProcessTripsOverTime Logic 

The function iterates over the input range object like so 
```python
for i in range:
```
It then creates a time mask depending on whether it is a 24 hour or week calculation 

```python
 if t == "W":
            timeMaskEnd = (trips['End Date'].dt.day_of_week >= i) & (trips['End Date'].dt.day_of_week  < i +1)
            timeMaskStart = (trips['Start Date'].dt.day_of_week  >= i) & (trips['Start Date'].dt.day_of_week  < i +1)
 if t =="D":
            timeMaskEnd = (trips['End Date'].dt.hour >= i) & (trips['End Date'].dt.hour < i +1)
            timeMaskStart = (trips['Start Date'].dt.hour >= i) & (trips['Start Date'].dt.hour < i +1)
```
It then counts the number of trips starting and ending at that time frame

```python
endFrame= trips[timeMaskEnd]
endFrameCounts = endFrame['EndStation Id'].value_counts().to_frame()
startFrame = trips[timeMaskStart]
startFrameCounts = startFrame['StartStation Id'].value_counts().to_frame()
```





