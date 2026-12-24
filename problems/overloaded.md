---
title: "Service overloaded"
status: 529
description: "The service is short of capacity and did not process the request. Nothing was committed, so wait for the number of seconds in Retry-After (in the error of a failed job, retryAfter), then send the same request again."
members:
  retryAfter: integer, only in the error of a failed job, seconds until a new job can succeed (LIM-8)
used-by:
  - py-vlinder-ca / Timestamp server
---

The service was within the client's limits and admitted the request, but could not finish it for lack of capacity (REST standard `LIM-3`). Nothing was committed, so the identical request can be sent again, a `POST` included, after the wait: the `Retry-After` header of a response, or the `retryAfter` member where the problem is the `error` of a failed job (`LIM-8`), which has no header of its own. Where the deployed path cannot carry status 529, the same problem arrives with status 500 (`LIM-10`), and `type` is what tells the client it is a retryable overload.
