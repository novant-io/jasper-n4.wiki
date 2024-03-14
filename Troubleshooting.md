## Enable additional logging

Some solutions here require enabling additional logging for `JasperService`.  To modify the log level: 

  1. Open the `Remote Spy` by right-clicking your station in the Nav sidebar and select **Spy** (_not_ Spy Local).
  2. Click the `logSetup` link
  3. Locate the `jasper` row and click the `ALL` checkbox

To return logging to the default level, follow these steps again and click the `DEFAULT` checkbox for `jasper`.

## Points not found

If you are not seeing sources or points on the client side of a Jasper API request, you can enable logging to see if the station points are being discovered and/or being ignored:

  1. Enable additional logging (see above)
  2. Invoke the **Rebuild Index** action on `JasperService` 

The station log will contain additional details on points it found but may be ignored:

```
INFO [12:02:28 14-Mar-24 BOT][jasper] JasperReindexJob started
FINE [12:02:28 14-Mar-24 BOT][jasper] Source not found for point: expiry [slot:/Services/SecurityService/certificates/tridium/expiry]
FINE [12:02:28 14-Mar-24 BOT][jasper] Total BComponents searched in station: 416
INFO [12:02:28 14-Mar-24 BOT][jasper] JasperReindexJob complete [16 ms, 9 sources, 33 points]
```

## High station CPU load

xxx