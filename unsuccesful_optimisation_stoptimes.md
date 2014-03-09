# Is precalculation of stoptimes a good idea?

My hypothesis was that given a stable trip, and a variable number of route_stops to iterate over, it might be a good idea to precalculate a list of arrival/departure times. Because this would reduce the overhead of checking trip oriented attributes such as the availability of realtime data. Secondary it may reduce the checking for arrive_by.

I have determined that at least once occurance of tdata_stoptime could not be improved because "trips" were in this case variable. There is no way to improve on a variable trip, since the variability is introduced per trip (being realtime or not).

In the following commit my progress has be logged. I have benchmarked a 1000 request before and after the change. I could do 1000 requests in 38s before, and 40s after. I have done in total 6 benchmark runs.

https://github.com/bliksemlabs/rrrr/commit/406ec5bff7326a96de443f1b2f91828bc750c825