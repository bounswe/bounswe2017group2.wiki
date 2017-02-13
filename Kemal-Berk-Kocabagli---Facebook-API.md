# What is an API?

API stands for Application Programming Interface. It is a set of subroutines, protocols and tools offered to programmers to help them build application software. APIs are also used in creating graphical user interfaces(GUI). Basically, an API provides the bricks and specifies how bricks can be used and the programmer builds the house. APIs can be public or private.

There are different types of APIs. For example, operating systems (OS) come with built-in APIs so that the programmers can easily create software compatible with the OS. APIs can be for a web-based system, a database system or a software library. Most APIs have documentation to facilitate usage.

# Facebook API

Facebook offers two APIs:
* Graph API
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

**Compatile with**: *Any* language with a HTTP library

### Facebook Social Graph

The structure Facebook uses to hold information is a graph, which is composed of:

| Component        | Represents        | Example           |
| ------------- |:-------------:|:-----------------:|
| **Node**      | Any object | A user, a comment, a story |
| **Edge**    | A relationship between objects | Photos on a page, comments under a picture | 
| **Field**     | Information related to objects | Name of a user, date of a picture |

To perform requests via Graph API, the programmer needs *access tokens* that he can get by embedding Facebook Login to his application.


# Bibliography
* http://www.webopedia.com/TERM/A/API.html
* http://www.computersciencezone.org/50-most-useful-apis-for-developers/
* https://developers.facebook.com/docs/graph-api/
* https://developers.facebook.com/docs/marketing-apis/