From the [Estimating Demand and Supply at Different Time Intervals](https://github.com/murtuswami/Data-Analysis-and-Optimization-for-Bike-Sharing-in-London/wiki/Estimating-Demand-and-Supply-at-Different-Time-Intervals) section we have a DataFrame containing information on the bike station locations and their average demand/supply value at the end of a week and at the end of a day. We can use maps to visualize how the demand and supply varies across London and get useful insights. 

# Initializing the base map 
We use Folium, a python library for mapping and visualizations. We first initialize a base map of London to use to later visualize the demand data. 

   
```python
map = folium.Map(location = [51.5073219, -0.1276474], tiles='cartodbdark_matter' , zoom_start = 13 )
```
This creates a base map for us to visualize the demand/supply data on. 

![london-base-map](https://github.com/murtuswami/Data-Analysis-and-Optimization-for-Bike-Sharing-in-London/blob/main/Data%20Analysis/LondonBaseMap.png)