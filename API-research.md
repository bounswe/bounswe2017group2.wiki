# What is an API?

API stands for Application Programming Interface. It is a set of subroutines, protocols and tools offered to programmers to help them build application software. APIs are also used in creating graphical user interfaces(GUI). Basically, an API provides the bricks and specifies how bricks can be used and the programmer builds the house. APIs can be public or private.

There are different types of APIs. For example, operating systems (OS) come with built-in APIs so that the programmers can easily create software compatible with the OS. APIs can be for a web-based system, a database system or a software library. Most APIs have documentation to facilitate usage.

Here is a list of APIs grouped by their platforms:

* Web APIs
  * Google Maps API
  * YouTube API
  * Flickr API
  * Amazon API

* OS APIs

The APIs we looked at are:
* [YouTube API](https://github.com/bounswe/bounswe2017group2/wiki/Elif-G%C3%BCler-YouTube-API)
* [Facebook Graph API](https://github.com/bounswe/bounswe2017group2/wiki/Kemal-Berk-Kocabagli---Facebook-Graph-API)
* [Facebook Marketing API](https://github.com/bounswe/bounswe2017group2/wiki/Haluk-Alper-Karaevli-Facebook-Marketing-API)
* [Speaker Recognition API](https://github.com/bounswe/bounswe2017group2/wiki/Speaker-Recognition-API)
* [Video4Linux API] (https://github.com/bounswe/bounswe2017group2/wiki/Enes-Hecan-Video4Linux-API)
* [Google Maps Java API] (https://github.com/bounswe/bounswe2017group2/wiki/Google-Maps-Java-API)
* [Dropbox Core API] (https://github.com/bounswe/bounswe2017group2/wiki/Furkan-%C5%9Eenharputlu-Dropbox-Core-API)


# YouTube API

* Like most of the API's, YouTube's API also requires an API Key for you to submit API requests.
* You have to create a project in the [Google Developers Console](https://console.developers.google.com/apis/library) and obtain authorization credentials to submit API requests.
* You also have to know about JSON (JavaScript Object Notation) so that you can extract the information you need from the API response.

##Resources
"A resource is an individual data entity with a unique identifier." This is the description of a resource according to [YouTube's API](https://developers.google.com/youtube/v3/getting-started). There are several resources that you can interact with using the API. Here are some examples:
* **channel:** Contains information about a single YouTube channel.
* **subscription:** Contains information about a YouTube user subscription. A subscription notifies a user when new videos are added to a channel or when another user takes one of several actions on YouTube, such as uploading a video, rating a video, or commenting on a video.
* **video:** Represents a single YouTube video.
* **playlist:** Represents a single YouTube playlist. A playlist is a collection of videos that can be viewed sequentially and shared with other users.
* **playlistItem:** Identifies a resource, such as a video, that is part of a playlist. The playlistItem resource also contains details that explain how the included resource is used in the playlist.

##Supported Operations
There are operations you can perform on resources to retrieve information about that resource or edit it. Some of the methods supported by the API are:
* **list:** Retrieves (GET) a list of zero or more resources.
* **insert:** Creates (POST) a new resource.
* **update:** Modifies (PUT) an existing resource to reflect data in your request.
* **delete:** Removes (DELETE) a specific resource.

Some of the resources support all of the methods above while some of them support none.

##Quota Usage
As a note, I'd like to say that this part was really interesting for me. I've seen that most API's have limits like 40 requests per minute, meaning you can't send more than 40 requests in a minute. However, YouTube has a different way of setting a limit.

Every developer has a default quota of 1 million units per day. All API requests, including invalid requests, has at least a one-point quota cost. Google calculates the quota usage by assigning a cost to each request. I'm not going to write all of the calculations, but to sum up, here are some of the things you can do with that 1.000.000 units:
* 200,000 read operations that each retrieve two resource parts.
* 10,000 write operations and 90,000 additional read operations that each retrieve two resource parts.
* 400 video uploads, 1500 write operations, and 50,000 read operations that each retrieve two resource parts.

##The Two Request Parameters: Part & Field

"The API supports two request parameters that enable you to identify the resource properties that should be included in API responses."

###The Part Parameter
The part parameter is where you tell the API which parts of info of the resource you want to be returned to you. They are the JSON Objects returned. You could just say "Why should I specify a part? I could just get all the info about a resource." Well, keep in mind that every part you retrieve has quota costs! Some of the part parameters of a video resource are: snippets, contentDetails, statistics, etc.

###The Field Parameter
The field parameter acts the same way as a part parameter, except that it can also filter nested properties. 

##An Example
Below, you can find two example API requests for a video resource and the responses you get:

This first one is the request we make using only part parameters `snippet` and `statistics`:

```
URL: https://www.googleapis.com/youtube/v3/videos?id=7lCDEYXw3mM&key=YOUR_API_KEY
     &part=snippet,statistics

API response:

{
 "kind": "youtube#videoListResponse",
 "etag": "\"UCBpFjp2h75_b92t44sqraUcyu0/sDAlsG9NGKfr6v5AlPZKSEZdtqA\"",
 "videos": [
  {
   "id": "7lCDEYXw3mM",
   "kind": "youtube#video",
   "etag": "\"UCBpFjp2h75_b92t44sqraUcyu0/iYynQR8AtacsFUwWmrVaw4Smb_Q\"",
   "snippet": {
    "publishedAt": "2012-06-20T22:45:24.000Z",
    "channelId": "UC_x5XG1OV2P6uZZ5FSM9Ttw",
    "title": "Google I/O 101: Q&A On Using Google APIs",
    "description": "Antonio Fuentes speaks to us and takes questions on working with Google APIs and OAuth 2.0.",
    "thumbnails": {
     "default": {
      "url": "https://i.ytimg.com/vi/7lCDEYXw3mM/default.jpg"
     },
     "medium": {
      "url": "https://i.ytimg.com/vi/7lCDEYXw3mM/mqdefault.jpg"
     },
     "high": {
      "url": "https://i.ytimg.com/vi/7lCDEYXw3mM/hqdefault.jpg"
     }
    },
    "categoryId": "28"
   },
   "statistics": {
    "viewCount": "3057",
    "likeCount": "25",
    "dislikeCount": "0",
    "favoriteCount": "17",
    "commentCount": "12"
   }
  }
 ]
}
```

In the second example, we can see that by adding `id,snippet(channelId,title,categoryId),statistics` as field parameters, we only got the info we wanted:

```
URL: https://www.googleapis.com/youtube/v3/videos?id=7lCDEYXw3mM&key=YOUR_API_KEY
     &fields=items(id,snippet(channelId,title,categoryId),statistics)&part=snippet,statistics

API response:

{
 "videos": [
  {
   "id": "7lCDEYXw3mM",
   "snippet": {
    "channelId": "UC_x5XG1OV2P6uZZ5FSM9Ttw",
    "title": "Google I/O 101: Q&A On Using Google APIs",
    "categoryId": "28"
   },
   "statistics": {
    "viewCount": "3057",
    "likeCount": "25",
    "dislikeCount": "0",
    "favoriteCount": "17",
    "commentCount": "12"
   }
  }
 ]
}
```

***
# What is Speaker Recognition API
 
  Basically this API's principle is similar to a using password.However this API has some different features and it is more appropriate for authenticity because a human has biometric characteristic such as voice,finger and face.Speaker Recognition was developed by using voice.Speaker Recognition has two phases verification and idetification.

In this link [https://www.youtube.com/watch?v=jarIq9s3w5c] ,you can see the identification of API and an example how it works.

### Verification

 Voice has unique characteristics that can be used to uniquely identify a person, just like a fingerprint. Using voice as a signal for access control and authentication scenarios has emerged as a new authentication experience for customers.
 In verification phase,system use a phrase for enrollment.While you are enrolling the your voice,data recognize the input and specific phrase.After that specific phrase and unigue voice are saved.Together, both extracted voice features and the chosen phrase form a unique voice signature.   
  
* The result of the verification is accept or reject.
* The confidence level of the verification is low,normal or high.

### Identification

 In verification phase,every voice which is a specific person to person is registered by data.I n verification phase a person don't have to read a simple phase.Enrollment for identification is provided during the reading any text.The voice is recorded for personel signature.After the enrollment ,the input voice is compared with all group members to determine whose voice it is.If input voice is matched with any voice of the list,the Speaker Identification API can automatically identify the person speaking in an audio file.

In this link,[https://www.microsoft.com/cognitive-services/en-us/speaker-recognition-api] you can make an example.

# About Google Maps API on Java

You may be developing a project on Java that is somehow related with users location,  then you are in need of a navigation API to support you such as Yahoo Maps, Yandex Maps, Amazon Maps or Google Maps API, which we will be examining here.

The Google Maps Services is the general name for all APIs including Google Maps APIs such as Directions API, Places API, Roads API, Distance Matrix API, Time Zone API etc. This services are public, meaning they are open to everyone to use with their projects and Google says they will try to support users for the difficulties users have while using this services. Users will need to have their own API keys, which they can get for free with a google account. This API can be added to users project via Maven or Gradle.

Using this APIs , users can :
-	Look up their current position,
-	Search for a place(street, restaurant, church etc.) and get directions to that place if it is available on Google Maps Database
-	Calculating distance and amount of time required to go that place depending on traffic jam
-	Offline mode usage, depending on downloaded parts of map
-	Public transport information (available only in some regions)

This API also has some features such as allowing users to limit rate at which requests are sent to Google Servers and what to do in case of any failures, such as disabling retries or giving timeout error after certain amount of time. It is also compatible with different platforms ; it has Java and Android client library written in Java, ios Utility library written in objective C, Node.js library written in Javascript etc.

#Video4Linux API
##Definition
An API makes things easier for the developers who want to write an application or graphical user interface or an algorithm etc. In that manner, Video4Linux API helps developers in order for getting their applications which are related to video operations running on Linux platforms. For example, if you want to see the video on your Linux computer which you are shooting with your digital camera, Video4Linux has essential interface functions to make your work easier.

##Specifications
This API is started to being developed in 1998 by Bill Dirks. It has upgraded many times and still going under some improvements. API has several interfaces, most fundamental ones are,

* Video Capture Interface takes the stream from a capture device such as a camera,
* Video Output Interface gives video stream to any peripheral such as screen, camera etc.,
* Video Overlay Interface simultaneously directs stream to display which is coming from camera. While doing that stream does not pass through the CPU,
* VBI Interfaces gives you the opportunity to access data while transferring,
* Radio Interface allows developers to access radio stream from AM and FM tuners.

Other than the interfaces, transformation styles of streams and supporting wide variety of stream types are not implemented very well during the development process. I think Windows has a better background in Video API evolution and more efficient interfaces compared to Linux APIs like Video4Linux.

#Facebook Marketing API

##What is Marketing API?
Marketing API is the programmatic access to Facebook's Marketing platforms. It provides flexibility upon custom controls such as automation of common tasks, integration to other services and scalability of users advertising through technology that facebook ads interface does not able to give. Facebook doesn't currently charge for Marketing API calls.


##Use Cases of Marketing API
There are three common use cases for Marketing API.  
1. Audience Management  
2. Ads Management  
3. Ads Insight  

###1. Audience Management
Marketing API can be used to integrate customer relationship management systems to Custom Audiences. Custom Audiences allows the user to target people he/she already knows for the ads. For example, serving particular ads to subscribers or buyers of a products.  

###2. Ads Management
Marketing API can also be used to build a full fledget ads management tool. With it the user becomes able to automate actions like pausing/starting ads or changing budgets of advertisements. Another feature of that ads management tool would be to create campaigns for ads.  

###3. Ads Insight  
Last common usage of the Marketing API is ads Insight. In this part the api is used to build custom analytics tool. The companies that uses marketing API often wants to add facebook to their internal analytics pipeline, or to built seperate views graphs that interfaces don't offer.

You can access to thorough explanations for these cases and examples on how to do what from [here](https://developers.facebook.com/docs/marketing-api/using-the-api).  
For sample codes you can look [here](https://www.facebookmarketingdevelopers.com/samples/).


##The Architecture of Marketing API
Through the API everything in it represented as a part of graph. Objects are nodes, relationships between objects are -as you can guess- edges. To understand architecture of Marketing API the user should know about ads hierarchy.  
At top there are businessses. Which are used to organize all facebook assets. The bussiness sets who has access to which ad accounts and which pages. Then comes an ad account. Where all the ads are putting into. To organize the ads there are campaigns. Campaigns define objective of the ad. Under the campaign there is ad sets which defines the duration, budged and targeting of the ad. And at the bottom there comes the actuall ad. The purpose of the ad level is to customize visualization of our ads.


#The Core API
The Core API is the underlying interface for all of their official Dropbox mobile apps and their SDKs. It's the most direct way to access the API. This reference document is designed for those interested in developing for platforms not supported by the SDKs or for those interested in exploring API features in detail.

This API will evolve. Future versions of this API may add new endpoints or parameters. In order to keep older clients working, the behavior and return value of APIs with given parameter values will not change from the currently documented behavior and return values, with two important exceptions: currently undocumented request parameters (whether they are actually ignored or not) may be given a specific meaning, and objects returned in responses may contain additional keys in the future.

Thus, clients that want to be future-proof should avoid passing undocumented parameters (as they may cause different behavior in the future), and they should avoid strict checks on the keys of objects found in responses.

The current list of API hostnames is: api.dropboxapi.com, content.dropboxapi.com, and notify.dropboxapi.com

Previously, these hostnames were used: api.dropbox.com, api-content.dropbox.com, and api-notify.dropbox.com. These will continue to be supported for v1, but the dropboxapi.com hostnames are preferred.




# Bibliography
* http://www.webopedia.com/TERM/A/API.html
* http://www.computersciencezone.org/50-most-useful-apis-for-developers/
* https://developers.facebook.com/docs/graph-api/
* https://developers.facebook.com/docs/marketing-apis/
* https://developers.google.com/youtube/v3/getting-started
* https://github.com/googlemaps/google-maps-services-java
* https://lwn.net/Articles/203924/
* https://linuxtv.org/wiki/index.php/Development:_Video4Linux_APIs
* https://www.dropbox.com/developers-v1/core/docs  
* https://www.programmableweb.com/api/dropbox