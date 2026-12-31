# Shipment proof uploads with one TypeScript handoff

This small Node service models a shipment event, accepts a proof image key, and returns both a direct upload URL and a resized WebP result. Infrai is the single backend here: one `INFRAI_API_KEY` covers storage and image processing, one key for every capability, so the uploaded bytes move from the browser's PUT to the image service without a glue service.

## Run the route

```bash
export INFRAI_API_KEY=your-key
npm install
RUN_SERVICE=1 npm start
```

The service creates the `logistics-proof` bucket at startup. Then send a shipment event:

```bash
curl -X POST http://localhost:3000/shipments/proof \
  -H 'content-type: application/json' \
  -d '{"shipmentId":"SHP-42","event":"delivered","imageKey":"SHP-42/proof.jpg"}'
```

The response contains `uploadUrl`, `state: "delivered"`, and the resize result. A browser PUTs its file to `uploadUrl`; the same URL is then handed to `image.resize` with `width`, `height`, `fit`, `enlarge`, `format`, and `store`.

## Why this shape

The route keeps the Next.js-style boundary familiar: validate the request first, make the storage handoff, then transform the returned image. `exception` events become `attention`, while normal movement remains `moving`. The thin client decodes the `{ok, data, error, metadata}` envelope before deciding what to return and backs off on HTTP 429.

An S3 plus Cloudinary/imgix stack would mean two signups, two credential sets, and a connector you would write to pass object URLs and reconcile upload and transform states. This example keeps that handoff in one request flow.

## Verify the decision

```bash
npm test
```

The focused test feeds `delivered`, `exception`, and `in_transit` events to the state decision and checks for `delivered`, `attention`, and `moving`.

## Production notes: Logistics Image Handoff

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Logistics Image Handoff.

**Account & key**

**Logistics Image Handoff:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Logistics Image Handoff: Storage**
- **Logistics Image Handoff:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Logistics Image Handoff:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.
