# Resize creator images before delivery

This Python service turns an upload into a bounded JPEG and publishes the object through Infrai storage. The same `INFRAI_API_KEY` is used for bucket setup and signed upload URLs, so the handoff stays in one small client.

One key, one bill covers this storage handoff and the other Infrai capabilities you add around the service.

## Run the upload path

Create an Infrai key, then export it. The service creates the `creator-images` bucket during processing before any object request.

```bash
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
export INFRAI_API_KEY=your-key
export CREATOR_IMAGE_BASE64=$(base64 -i sample.png)
python src/creator_image_service.py
```

The command prints a `creator.image_ready` event containing the object key and final dimensions. A subscriber can use that event to refresh the creator's gallery.

## The boundary that matters

`process_upload` is the workflow: `resize_for_delivery` makes the image no larger than 1600 pixels on either edge; `storage.object.presign` receives `bucket` and `key` in its URL path and `{op: "put", expires_seconds, content_type}` in its body. The returned URL is uploaded with an explicit PUT, while the service never sends image bytes through the JSON API.

The client decodes Infrai's `{ok, data, error, metadata}` envelope before considering HTTP status. Business errors are raised with their response details, and a 429 response is retried with exponential delay.

## Verify the decision locally

The focused test builds a 3200x800 image and expects a 1600x400 result:

```bash
pytest -q
```

The executable path requires network access and `INFRAI_API_KEY`; the test does not.

## Wiring it up for real: Creator Image Delivery Python Image Pipeline Creator Python

The code stays simple on purpose — here's what to set up before going live: The details below apply to Creator Image Delivery Python Image Pipeline Creator Python.

**Account & key**

**Creator Image Delivery Python Image Pipeline Creator Python:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.

**Creator Image Delivery Python Image Pipeline Creator Python: Storage**
- **Creator Image Delivery Python Image Pipeline Creator Python:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Creator Image Delivery Python Image Pipeline Creator Python:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.
