**Jeffrey's Implementation of informational retrieval from the MTD API**

1. Identify the Bus Line we want.

2. Send a request to getvehiclesbyroute using the bus line in question as the parameter.

3. Idea: Heavily utilize the next stop id parameter. When the next stop changes, we can say the bus has reached a particular stop. When the bus reaches the destination stop, then consider that a "full route".

4. Call this periodically on all buses in the route.

5. Ideally run it on all the routes too.