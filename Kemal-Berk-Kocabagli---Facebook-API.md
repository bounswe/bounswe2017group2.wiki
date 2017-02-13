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

#### Nested requests



[**Graph API Explorer**](https://developers.facebook.com/tools/explorer?method=GET&path=me%3Ffields%3Did%2Cname&version=v2.8) is a good tool for an easier start to using the Graph API. It provides automated code generation for:
* Android SDK
* iOS SDK
* JavaScript SDK
* PHP SDK
* cURL
given that the user specifies an operation (GET, POST, DELETE) and an endpoint.


# Bibliography
* http://www.webopedia.com/TERM/A/API.html
* http://www.computersciencezone.org/50-most-useful-apis-for-developers/
* https://developers.facebook.com/docs/graph-api/
* https://developers.facebook.com/docs/marketing-apis/