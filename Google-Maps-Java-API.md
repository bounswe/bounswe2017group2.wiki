

You may be developing a project on Java that is somehow related with users location,  then you are in need of a navigation API to support you such as Yahoo Maps, Yandex Maps, Amazon Maps or Google Maps API, which we will be examining here.

The Google Maps Services is the general name for all APIs including Google Maps APIs such as Directions API, Places API, Roads API, Distance Matrix API, Time Zone API etc. This services are public, meaning they are open to everyone to use with their projects and Google says they will try to support users for the difficulties users have while using this services. Users will need to have their own API keys, which they can get for free with a google account. This API can be added to users project via Maven or Gradle.

Using this APIs , users can :
-	Look up their current position,
-	Search for a place(street, restaurant, church etc.) and get directions to that place if it is available on Google Maps Database
-	Calculating distance and amount of time required to go that place depending on traffic jam
-	Offline mode usage, depending on downloaded parts of map
-	Public transport information (available only in some regions)

This API also has some features such as allowing users to limit rate at which requests are sent to Google Servers and what to do in case of any failures, such as disabling retries or giving timeout error after certain amount of time. It is also compatible with different platforms ; it has Java and Android client library written in Java, ios Utility library written in objective C, Node.js library written in Javascript etc.