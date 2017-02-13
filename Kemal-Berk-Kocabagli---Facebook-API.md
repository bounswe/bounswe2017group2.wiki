# What is an API?

API stands for Application Programming Interface. It is a set of subroutines, protocols and tools offered to programmers to help them build application software. APIs are also used in creating graphical user interfaces(GUI). Basically, an API provides the bricks and specifies how those bricks can be used and the programmer builds the house. APIs can be public or private.

There are different types of APIs. For example, operating systems (OS) come with built-in APIs so that the programmers can easily create software compatible with the OS. APIs can be for a web-based system, a database system or a software library. Most APIs have documentation to facilitate usage.

# Facebook API

Facebook offers two main APIs:
* Graph API
  - Public feed API
  - Chat API (deprecated!)
* Marketing API

I will be talking about the Graph API.

## The Graph API

**Purpose:** Read from and write to the Facebook social graph. 

(For example, I could find the cumulative average likes per day of all of my friends for the year 2016.
* calculate the total number of 'like' edges having date field between 01/01/2016 and 01/01/2017 and connected to the profile of a friend
* sum the total likes of all of my friends
* divide the result by 365 )

**Features**:
* Low-level
* HTTP-oriented

**Use-cases:**
* Query data
* Post stories
* Manage advertisements
* Upload media

**Compatible with**: *Any* language with a HTTP library

### Facebook Social Graph

The structure Facebook uses to hold information is a graph, which is composed of:

| Component        | Represents        | Example           |
| ------------- |:-------------:|:-----------------:|
| **Node(s)**      | Any object | A user, a comment, a story |
| **Edge(s)**    | A relationship between objects | Photos on a page, comments under a picture | 
| **Field(s)**     | Information related to objects | Name of a user, date of a picture |

**To perform requests via Graph API, the programmer needs *access tokens* that he can get by embedding Facebook Login to his application. Permissions should be asked at the time of token generation.**

### REQUESTS

#### HTTP GET
To get data, one has to refer to the edges and fields via their node, which can be accessed by a unique ID.
Example:
```
GET graph.facebook.com/{node-id}/{edge-name}
```

#### HTTP POST
```
POST graph.facebook.com/{node-id}/{edge-name}
```
#### HTTP DELETE
Deletion is achieved by HTTP DELETE requests to the same endpoints.

#### ACCESSING VERSIONS
Graph API has multiple [versions](https://developers.facebook.com/docs/apps/changelog). Making a call to a specific version is as follows:
```
GET graph.facebook.com/vA.B/{request-path}
```
This makes a call to version A.B

#### /me
/me is a special endpoint that is equivalent to the user ID that was used to generate access tokens.

#### Choosing fields
Faster and more efficient calls depend upon restricting the search space. In this case, by choosing the fields.
```
GET graph.facebook.com/me?fields=id,name
```
This request will only return the user ID and name.

#### NESTED REQUESTS

One can query the first N photos of the first K albums of a user by using nested requests.
Calling .limit(n) restricts the number of objects returned.

```
GET graph.facebook.com/{node-id}?fields=<first-level>{<second-level>}
```

Example:
```
GET graph.facebook.com/me?fields=albums.limit(3){name, photos.limit(1)}
```
This query will return the names and the first photos in my last 3 albums.


[**Graph API Explorer**](https://developers.facebook.com/tools/explorer?method=GET&path=me%3Ffields%3Did%2Cname&version=v2.8) is a good tool for an easier start to using the Graph API. It provides automated code generation for:
* Android SDK
* iOS SDK
* JavaScript SDK
* PHP SDK
* cURL

given that the user specifies an operation (GET, POST, DELETE) and an endpoint.

### SCENARIOS FOR USE CASES BY APPLICATIONS

* Getting gender, age, friend list of a user (if permitted)
* Automated, timed posts
* Uploading photo albums on behalf of the user
* Sharing links
* Setting privacy when publishing
* Creating content that will not be published

# Bibliography
* http://www.webopedia.com/TERM/A/API.html
* http://www.computersciencezone.org/50-most-useful-apis-for-developers/
* https://developers.facebook.com/docs/graph-api/
* https://developers.facebook.com/docs/graph-api/overview
* https://developers.facebook.com/docs/graph-api/using-graph-api