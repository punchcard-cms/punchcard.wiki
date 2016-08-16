# API

The Holmes API will be for *output* only.

### Requirements

* Public API
  * All currently available *public* content
    * *Public* content means: **Content on or past its *sunrise* date, before its *sunset* date, and considered *publish-able* as per workflow**
      * This content would be considered "Published"
  * REST endpoint for individual pieces
  * Graph endpoint for all content in Graph relationship
  * Allow subscription that will send notifications of new updates 
    * Includes published content going live
    * Includes published content going down
* Private API
  * Separate port from public API
  * Requires authentication
  * Access for all sunrise/sunset/published/unpublished requests

### TODO

* Flesh out API requirements