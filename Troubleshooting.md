## Enable additional logging

Some solutions here require enabling additional logging for `JasperService`.  To modify the log level: 

  1. Open the `Remote Spy` by right-clicking your station in the Nav sidebar and select **Spy** (_not_ Spy Local).
  2. Click the `logSetup` link
  3. Locate the `jasper` row and click the `ALL` checkbox

To return logging to the default level, follow these steps again and click the `DEFAULT` checkbox for `jasper`.


## Missing points

If you do not see sources or points on the client side of a Jasper API request that should be there:

**1. Rebuild Index**

The most common cause for missing points is an outdated index. Rebuild the Jasper index by right-clicking on the `JasperService` and invoking the `Rebuild index` action.

**2. Check Roles permissions**

If points are still missing, check that your user has sufficient permissions.  In particular, if using the `admin` role, verify there is a checkmark next to the "admin" label.  Your user must have at least read-only permissions for the desired points.

**3. Enable additional logging**

If points are still missing, enable logging to see if the station points are being discovered and/or being ignored:

  1. Enable additional logging (see above)
  2. Invoke the **Rebuild Index** action on `JasperService` 

The station log will contain additional details on points it found but may be ignored:

```
INFO [12:02:28 14-Mar-24 BOT][jasper] JasperReindexJob started
FINE [12:02:28 14-Mar-24 BOT][jasper] Source not found for point: expiry [slot:/Services/SecurityService/certificates/tridium/expiry]
FINE [12:02:28 14-Mar-24 BOT][jasper] Total BComponents searched in station: 416
INFO [12:02:28 14-Mar-24 BOT][jasper] JasperReindexJob complete [16 ms, 9 sources, 33 points]
```


## Niagara CPU load considerations

There are 3 primary ways Jasper can affect the load on a Niagara instance:

**1. Rebuild Index**

Initial indexing, where Jasper scans the entire component tree to index all the sources and points. Typically, you will see a CPU spike here. But this generally should not take more than a few minutes at the most. Once indexed, there is no need to re-index unless changes are made to the station.  After indexing, if there are no requests being serviced, there should be no additional CPU load above baseline.

**2. Point Subscriptions**

When a `/values` request is received, Jasper will issue a `lease` for all points under the given source specified by `source_id`. The default lease time for Jasper is `2min`. Given Jasper's poll-based design, the intent is that clients reading continuous live data will request data on a fixed interval less than `2min` (such as `30sec` or `1min`) to keep the desired points indefinitely subscribed.  

If a Niagara instance is near capacity and/or not designed to keep the desired points subscribed, then this may affect overall Niagara performance. In this case, the Jasper client should be tuned to reduce point requests and/or frequency to smooth out the load on Niagara.  

Remember that there is a delay during Niagara subscription, where the underlying fieldbus network is put into subscription, and live data may not be available on the initial request. Clients may need to issue multiple requests before reading actual data.  These requests should occur within the lease window to ensure the points remain subscribed.  Once data is retrieved, the next request should be spaced out to substantially allow the station to unsubscribe and reclaim resources before additional requests are made for the same `source_id`.

**3. WebService Requests**

Jasper clients issue standard HTTP requests to the `JasperServlet`, and relative considerations should apply. If clients request too much data and/or too frequently, this can affect overall Niagara performance.  Generally, these issues are closely tied to point #2.



