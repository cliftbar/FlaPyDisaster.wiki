# To-Do List
This is a running list of new features/tests/improvements that need to happen.  Scala side improvements will be listed here as well.  There is some indication of how difficult things are expected to be.

## Small
* Make Scala server configurable from front end.
* Create pip/easy_install instructions for users without Anaconda.
* Start tracking things that go here in Issues section, since that's really what this is
* Evaluate flattening time-series loop in Scala for parallel calculations, currently it is not.  

## Medium
* Unit Testing: Both the Python and Scala sides need unit testing, especially for the scientific calculations.  After a good set are built up, a Continuous Integration tool like Travis needs to get set up
* The front end doesn't look nice, that needs to get cleaned up at some point
* Cyclone drawing tools need to be implemented using Leaflet
* Implement running model on multiple storms at once (Catalog level)
* Figure out how to have several Scala calculation servers running for multiple storms in parallel
* Re-evaluate api endpoints for REST compliance
* Improve Scala server program flow, add more options, move more calculations to that side
* Research and add more track sources
* Dockerize Scala and Python apps

## Hard/Research
* Add Willoughby Cyclone model
* Validation of NWS23 model
* Add earthquake model
* Work in Spark for calculations
* Add a database behind this instead of flat-files.  
