---
title: "Internal error"
status: 500
description: "The service failed. Its log has the details; quote the trace id {{traceId}}."
members:
  traceId: string, quote it when asking for the log
used-by:
  - py-vlinder-ca / Timestamp server
---

The service failed in a way it did not expect. The details are in its log under `traceId`, and are not in the response. The request may or may not have had an effect.
