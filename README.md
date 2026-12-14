# plume-relay

A scheduled GitHub Actions job that carries rocket launch data from
[Launch Library 2](https://thespacedevs.com/llapi) (The Space Devs) to Plume's backend every 15 minutes.

The backend tells the job what to fetch (`GET /v1/relay/next`), the job fetches it, and posts it back
(`POST /v1/relay/result`). Both calls need the `PLUME_INGEST_SECRET` repository secret.

Launch data: The Space Devs / Launch Library 2.
