Name : Bhargavi Saipoojitha Chennupati



Class ID : 6


Task : 

Modify the MyMapsActivity class to display user’s current location with a marker on the mapalong with coordinate details (lat,long).

Tools Used:

Android Studio

Android Device

Code Screenshots:


First we have to get the Google API key to access the google maps using android studio.
We can get the Keys using Google developer site.
Once we acquire the key we have to place the key in the key field in google-maps_api.xml.
The API Key for Google Maps-based APIs is defined as a string resource.

![](https://github.com/bhargavi1411/CS551_team9_ICP/blob/4e58c711d98f0998514067521164c2b3fdf2c57e/icp5/documentation/Screen%20Shot%202018-09-24%20at%2012.03.34%20AM.png?raw=true)

The android name and value is assigned with the google API key we have acquired.
The API Key is linked with the encryption key used to sign the API.
You need the different API key for each encryption key,including the release key that is used to sign the API Key for publishing.

![](https://github.com/bhargavi1411/CS551_team9_ICP/blob/4e58c711d98f0998514067521164c2b3fdf2c57e/icp5/documentation/Screen%20Shot%202018-09-24%20at%2012.03.57%20AM.png?raw=true)


First we have created a MapActivity Class which implements OnMapReadyCallback.
We have obtained the SupportMapFragment which notifies us when the map is ready to be used.
And then we have used the LocationManager  to get the system service.
When the Location Service grants the permission  Activity Compat handles it.
We have to check whether the Location Manager has provided us with a Network Provider or a GPS Provider


![](https://github.com/bhargavi1411/CS551_team9_ICP/blob/4e58c711d98f0998514067521164c2b3fdf2c57e/icp5/documentation/Screen%20Shot%202018-09-24%20at%2012.01.14%20AM.png?raw=true)

If it is a Network Provider then we have to request the location updates from the Network Provider.
We have to acquire the latitude and longitude values using geocoder.
The GeoCoder uses the CameraUpdateFactory to display the user current location.
We can use the geocoder to get the locality,country name and so on.

![](https://github.com/bhargavi1411/CS551_team9_ICP/blob/4e58c711d98f0998514067521164c2b3fdf2c57e/icp5/documentation/Screen%20Shot%202018-09-24%20at%2012.02.34%20AM.png?raw=true)

If the location manager provides a GPS Provider then we have to request the updates from the GPS Provider.
We use the geocoder to acquire the latitude and the longitude values.
The geocoder uses the address list to acquire the latitude and longitude values.


![](https://github.com/bhargavi1411/CS551_team9_ICP/blob/4e58c711d98f0998514067521164c2b3fdf2c57e/icp5/documentation/Screen%20Shot%202018-09-24%20at%2012.02.41%20AM.png?raw=true)

we have to add the markers to display the required location.
when we add the markers the area we want to find is placed with a red marker.
we can get the location name using the markers and camera update factory.
![](https://github.com/bhargavi1411/CS551_team9_ICP/blob/4e58c711d98f0998514067521164c2b3fdf2c57e/icp5/documentation/Screen%20Shot%202018-09-24%20at%2012.02.51%20AM.png?raw=true)

In OnMapReady function check if the location is null or not.
If the location is null then set accuracy and set the last known location.
And then enable map if the location is disabled.
![](https://github.com/bhargavi1411/CS551_team9_ICP/blob/c4b9210d86021773b4091567f68294e8dcee2e7f/icp5/documentation/Screen%20Shot%202018-09-24%20at%207.38.45%20AM.png?raw=true)

Here we set the latitude and longitude in the LatLang Class.
And then we create a marker with user location and a title.

![](https://github.com/bhargavi1411/CS551_team9_ICP/blob/c4b9210d86021773b4091567f68294e8dcee2e7f/icp5/documentation/Screen%20Shot%202018-09-24%20at%207.38.48%20AM.png?raw=true)

Output Screenshot:

This the output.
It displays the user location with a marker and the corresponding latitude and the longitude values.

![](https://github.com/bhargavi1411/CS551_team9_ICP/blob/c4b9210d86021773b4091567f68294e8dcee2e7f/icp5/documentation/Output1.PNG?raw=true)

This is the output obtained when we connect to an android device.
It displays the users location with a marker and the corresponding latitude and longitude values.
![](https://github.com/bhargavi1411/CS551_team9_ICP/blob/81648ed475993bfe2741e094223f17864c7c5ed0/icp5/documentation/mobileoutput.png?raw=true)


This is our required ICP.