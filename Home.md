Welcome to the Circulaire wiki!

This is a simple program, to write a circular on dating services. Its designed for many services with one interface and abstract class. So far i only realized the service "jappy.de", which is possible without JS.
For jappy i tried 3 Filtertypes: 


1.) Age
2.) Age - Maritalstatus 
3.) location - Age (100 km radius)

Disadvantages
1.) Age alone produces too many results beyond the limit, between the age 24 to 60 for each year. 
So I added a second Filter:
2.) Maritalstatus is a flirtfilter, which excludes all non "flirt" profiles.
The only non-flirtfilter left was
3.) Location. Only precice, when radius is 1 km. But then, we dont benefit from multithreading on many resultpages.
With 100 km radius, its difficult to say how many location Ids should be skipped. I tried with 500 and stopped at id 5000.

At this point my jappy.de blocked me. So next time it should be tried much slower. I implemented a bottleneck, for that requests dont clash, but even though, the server was impaired.

Webservices I only found for unanswered mails, which not really helps. 

Thank you for comments and hints. 

 

