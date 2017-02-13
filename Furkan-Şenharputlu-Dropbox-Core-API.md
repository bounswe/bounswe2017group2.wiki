#The Core API
The Core API is the underlying interface for all of their official Dropbox mobile apps and their SDKs. It's the most direct way to access the API. This reference document is designed for those interested in developing for platforms not supported by the SDKs or for those interested in exploring API features in detail.

This API will evolve. Future versions of this API may add new endpoints or parameters. In order to keep older clients working, the behavior and return value of APIs with given parameter values will not change from the currently documented behavior and return values, with two important exceptions: currently undocumented request parameters (whether they are actually ignored or not) may be given a specific meaning, and objects returned in responses may contain additional keys in the future.

Thus, clients that want to be future-proof should avoid passing undocumented parameters (as they may cause different behavior in the future), and they should avoid strict checks on the keys of objects found in responses.

The current list of API hostnames is: api.dropboxapi.com, content.dropboxapi.com, and notify.dropboxapi.com

Previously, these hostnames were used: api.dropbox.com, api-content.dropbox.com, and api-notify.dropbox.com. These will continue to be supported for v1, but the dropboxapi.com hostnames are preferred.


#References
https://www.dropbox.com/developers-v1/core/docs  
https://www.programmableweb.com/api/dropbox

