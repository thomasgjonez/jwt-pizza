# Incident: 2026-12-03 08-38-00

## Summary

> [!NOTE]
> Around 8:37am on Dec 3rd, 2026, the Grafana pizza dashboard indicated there were as many as 1-3 errors per minute relating to the pizza factory, along with 2-6 HTTP 5xx errors per minute, along with pizza order failures exceeding 2/min. The event was triggered by a pizza factory issue around 8:38 that same day.

The main issue belonged to the JWT Pizza factory, which wasn't returning any pizzas. Once the errors started happening, Grafana alerts were able to notice the errors passing a certain threshold and then notify Thomas Jones, a developer on the team, who started to resolve the issue around 9:18am the same day by first looking at the alerts and the Grafana dashboard to see where the problems were stemming from. Once he discovered the errors were coming from the pizza factory, Thomas looked at the pizza factory logs, where he encountered an error message that stated "click here to stop the chaos". Once that was clicked, the system stabilized, pizza was available to be served again, and the alerts were resolved. This high-severity error affected all users trying to buy a pizza.

## Detection

> [!NOTE]
> The incident was detected when the following alert types were triggered: High HTTP Error Rate, High Pizza Factory Error Rate, High Order Failure Rate. The alerts were then sent to Thomas Jones.

However, it took Thomas 30 minutes to notice the alerts, which led to a larger audience being impacted. To improve the system, multiple engineers will be notified, and if no one has acknowledged the alert after 10 minutes, it will be escalated to senior management.

## Impact

> [!NOTE]
> Around 65-70 failed orders over ~2 hours, worst of it in a 40-minute stretch (8:35-9:15am). Latency spiked to 30-45ms during that window. Most users were impacted.

## Timeline

> [!NOTE]

Local (MST):

- _8:33am_ - "Chaos monkey" (500) shows up, with a report link in the response.
- _8:35-9:13am_ - Worst of it — failures peak, latency peaks at 45ms.
- _9:15-9:20am_ - Bug fix(by clicking report link), errors start tapering off.
- _9:30am_ - Failure rate back to 0.

## Response

> [!NOTE]
> Thomas Jones, the on-call engineer, responded around 9:10am to the Grafana alerts. Once he diagnosed the errors as stemming from the pizza factory, he looked at the logs and discovered an error message with a link that would stop the chaos. Most delays came from him not being available to respond to the errors when they happened.

## Root cause

> [!NOTE]
> The backend's chaos-injection feature (enableChaos) in src/routes/orderRouter.js, toggled via the admin-only POST /api/order/chaos/:state endpoint, was left in the enabled state. While enableChaos is true, order creation has a 50% chance of throwing a StatusCodeError("Chaos monkey", 500) before it ever reaches the factory. Additionally, /api/order forwards the factory's reportUrl back to the client as followLinkToEndChaos on every failed order, so the fix link was sitting right there in the failure response message.

## Resolution

> [!NOTE]
> Describe how the service was restored and the incident was deemed over. Detail how the service was successfully restored and how you knew what steps you needed to take for recovery.
> Depending on the scenario, consider these questions: How could you improve time to mitigation? How could you have cut that time by half?

One of the failed orders came back with a `reportUrl` to end chaos: `https://pizza-factory.cs329.click/api/support/67611c688b3a4ee0b96f8b0ff0d7613c/report/0b7qaqt2`. Hitting that link turned chaos back off.

## Prevention

> [!NOTE]

> No other incidents resulted from the aforementioned root cause. Prevention would be to make sure to toggle off the chaos feature.

## Action items

> [!NOTE]
>
> 1. Add a time limit to the chaos toggle so that it expires after some time window
> 2. Better error handling for the /api/order endpoint, especially when calling the factory
