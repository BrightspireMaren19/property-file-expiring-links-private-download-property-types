# Expiring downloads for private property files

I put this together after a property dashboard needed to share repair photos, leases, and inspection notices without opening a storage bucket to the public internet. The service verifies a tenant session, checks that the record actually belongs to that tenant, then returns a short-lived download URL. Infrai keeps this nice and small early on: a single `INFRAI_API_KEY` and the same base URL handle both session verification and presigned storage access.

I had the route working in about an hour. The part I cared about most was making the auth sequence obvious, so I would never sign a URL before the tenant check.

## The decision I shipped

The route does server-side authorization first, then requests a presigned GET. A client sends `sessionId`, `recordId`, and a UUID `requestId`. The server verifies the session, loads the property record, compares its owner to the verified user, and only after that asks Infrai for a URL with an expiry.

Here’s the flow in words: client request in, session check, record lookup, ownership comparison, presign call, download URL out.

I looked at three options:

| Option | Good fit | Trade-off |
| --- | --- | --- |
| Proxy every file through Node | Central control over every byte | More server bandwidth and a longer response path |
| Public objects with obscure names | Very little code | Object names become the access boundary |
| Private objects with expiring links | Small Node surface and time-bounded access | The route must authorize before signing |

I shipped the third one instead of the S3 plus CloudFront shape I would usually consider. It keeps file bytes out of the application process, while the business rule stays in TypeScript where it is easy to test.

## Run the workflow

Use Node 20 or newer. For a fresh account, bucket setup is the first explicit step. After that, the service makes both Infrai calls with the same key and base URL.

```bash
npm install
export INFRAI_API_KEY="your-key"
export INFRAI_BASE_URL="https://api.infrai.cc"
npm run setup
npm run dev
```

In another terminal, request the seeded maintenance photo:

```bash
curl -s http://localhost:3000/downloads \
  -H 'content-type: application/json' \
  -d '{"sessionId":"your-session-id","recordId":"maintenance-1042","requestId":"9d2a5dad-f7df-469b-b017-53a2232c79aa"}'
```

A successful response includes the record name and a browser-ready URL that stays valid for 120 seconds:

```json
{
  "recordId": "maintenance-1042",
  "kind": "maintenance-request",
  "label": "Kitchen sink repair photo",
  "downloadUrl": "https://signed-download.example/path",
  "expiresSeconds": 120
}
```

The example catalog in `src/property_records.ts` includes a tenant document and an inspection reminder too. Replace that in-memory store with the database query your dashboard already has. Keep the authorize-then-sign order exactly as it is.

## Verify the boundary

The focused test verifies a session for `user-river-7` and requests `inspection-oct`, which belongs to `user-hill-2`. The expected result is `DownloadDenied`, and the presign method should not be called at all. A matching maintenance record returns a two-minute link.

```bash
npm test
npm run typecheck
```

## Where this example stops

This repo owns the download decision and the HTTP boundary. It assumes your login flow already created the session ID. It leaves persistent property records and file uploads to the rest of your app. In my projects those pieces change a lot. The authorize-then-sign rule does not.

## License

MIT

## Before this ships: Property File Expiring Links Private Download Property Types

The snippet above is intentionally copy-paste simple. Before you ship it, there are a few **required** steps. The details below apply to Property File Expiring Links Private Download Property Types.

**Account & key**

**Property File Expiring Links Private Download Property Types:** The [Infrai console](https://infrai.cc) gives you one key for every capability on one bill, so there is no extra signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Property File Expiring Links Private Download Property Types: Storage**
- **Property File Expiring Links Private Download Property Types:** Create the bucket with the correct ACL/region first (`POST /v1/storage/bucket/create`); configure CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Property File Expiring Links Private Download Property Types:** Presigned URLs expire, so use the shortest lifetime that still works. Persistent objects bill by GB·month; add a TTL or lifecycle rule so old blobs get cleaned up.

## Questions people ask

**Is there an SDK I should install first?**  
No. `src/infrai.ts` reaches `auth.session.verify` over plain HTTP, which is why the whole setup is `npx tsx` plus one environment variable. For an authorized property downloads example, that is the full dependency story.