#What is Marketing API?
Marketing API is the programmatic access to Facebook's Marketing platforms. It provides flexibility upon custom controls such as automation of common tasks, integration to other services and scalability of users advertising through technology that facebook ads interface does not able to give. Facebook doesn't currently charge for Marketing API calls.


#Use Cases of Marketing API
There are three common use cases for Marketing API.  
1. Audience Management  
2. Ads Management  
3. Ads Insight  

##1. Audience Management
Marketing API can be used to integrate customer relationship management systems to Custom Audiences. Custom Audiences allows the user to target people he/she already knows for the ads. For example, serving particular ads to subscribers or buyers of a products.  

##2. Ads Management
Marketing API can also be used to build a full fledget ads management tool. With it the user becomes able to automate actions like pausing/starting ads or changing budgets of advertisements. Another feature of that ads management tool would be to create campaigns for ads.  

##3. Ads Insight  
Last common usage of the Marketing API is ads Insight. In this part the api is used to build custom analytics tool. The companies that uses marketing API often wants to add facebook to their internal analytics pipeline, or to built seperate views graphs that interfaces don't offer.

You can access to thorough explanations for these cases and examples on how to do what from [here](https://developers.facebook.com/docs/marketing-api/using-the-api).  
For sample codes you can look [here](https://www.facebookmarketingdevelopers.com/samples/).


#The Architecture of Marketing API
Through the API everything in it represented as a part of graph. Objects are nodes, relationships between objects are -as you can guess- edges. To understand architecture of Marketing API the user should know about ads hierarchy.  
At top there are businessses. Which are used to organize all facebook assets. The bussiness sets who has access to which ad accounts and which pages. Then comes an ad account. Where all the ads are putting into. To organize the ads there are campaigns. Campaigns define objective of the ad. Under the campaign there is ad sets which defines the duration, budged and targeting of the ad. And at the bottom there comes the actuall ad. The purpose of the ad level is to customize visualization of our ads.
