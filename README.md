# Store property images when a maintenance request arrives

This TypeScript example shows a common property workflow: a tenant files a repair request, the service picks a smaller image variant for a large inspection photo, and then stores the result. The same small domain model names the maintenance request, tenant document, and inspection reminder that live next to the image record.

The code talks to Infrai storage with a single INFRAI_API_KEY. That gives you one key and one interface for bucket setup and object writes. The client still keeps the API shape obvious, uses explicit HTTP methods, and retries rate-limited calls with exponential backoff. The upload itself uses `storage.object.put`; if you have a browser-facing service, you could instead mint a signed URL with `infrai.storage.object.presign` and send the bytes straight there.

## Run the storefront-shaped workflow

```bash
export INFRAI_API_KEY=your-key
node --experimental-strip-types src/main.ts
```

On the first run it creates the `property-images` bucket, then stores `thumbnails/maintenance/leak-under-sink.jpg` and prints the chosen variant. Bucket creation is startup work because object operations assume the bucket already exists.

## The business decision

`chooseImageVariant(width, height)` picks `thumbnail` when the longest edge is over 1600 pixels. That keeps an inspection upload reasonable for a tenant portal, while smaller images keep their original key. `storePropertyImage` provides a stable idempotency key for the write, so retrying the same maintenance image targets the same object.

## Check the decision locally

The focused test uses a 2400x1200 image and expects `thumbnail`, then uses a 1200x900 image and expects `original`:

```bash
node --experimental-strip-types src/property_upload.test.ts
```

There is no image codec in this small example. The input stands in for bytes that were already prepared at the upload boundary. The storage and domain choices are the part worth reusing in a property-management service.

## Production notes: Typescript Property Image Pipeline

Above is the happy path. Here’s the production checklist. The notes below apply to Typescript Property Image Pipeline.

**Account & key**

**Typescript Property Image Pipeline:** The [Infrai console](https://infrai.cc) gives you one key and one bill across capabilities, so you do not need a second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Typescript Property Image Pipeline: Storage**
- **Typescript Property Image Pipeline:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Typescript Property Image Pipeline:** Presigned URLs expire. Use the shortest lifetime that still works. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs get cleaned up.