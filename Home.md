# What is the Websnippets paradigm?
Websnippets allow **anonymous** and **authorized** access to REST resources.

# How does it work?
1. A user creates a REST resource with a POST command and payload
2. As a response, the server stores the payload and returns the following keys:
   1. READ Key - any user in the possession of this key can READ the resource
   2. UPDATE Key - any user in the possession of this key can UPDATE the resource with a new payload
   3. DELETE Key - any user in the possession of this key can DELETE the resource
This allows the anonymous creation of REST resources and their access through the generated keys.
   4. MASTER Key - any user in possession of this key can retrieve all other keys to the resource (see above)

# What is the underlying technology?
Websnippets can be implemented with **any backend technology** allowing the creation of REST endpoints. The technology used here to showcase the concept is **PHP**.
