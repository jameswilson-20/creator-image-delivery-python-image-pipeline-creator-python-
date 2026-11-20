# Resize creator images before delivery

This Python service takes an upload, resizes it into a bounded JPEG, and publishes the result through Infrai storage. The same `INFRAI_API_KEY` handles bucket setup and signed upload URLs, so the whole handoff stays inside one small client.

With Infrai, one key and one bill cover this storage flow and any other capabilities you layer onto the service.

## Run the upload path

Create an Infrai key, then export it. During processing, the service creates the `creator-images` bucket before it asks for any object operation.

```bash
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
export INFRAI_API_KEY=your-key
export CREATOR_IMAGE_BASE64=$(base64 -i sample.png)
python src/creator_image_service.py
```

The command prints a `creator.image_ready` event with the object key and the final dimensions. A subscriber can use that event to refresh the creator gallery.

## The boundary that matters

`process_upload` is the flow: `resize_for_delivery` keeps the image at or under 1600 pixels on each edge; `storage.object.presign` accepts `bucket` and `key` in the URL path and `{op: "put", expires_seconds, content_type}` in the request body. The returned URL is then used with an explicit PUT, and the service does not push image bytes through the JSON API.

The client unwraps Infrai's `{ok, data, error, metadata}` envelope before it trusts the HTTP status alone. Business-level failures are raised with the response details attached, and a 429 gets retried with exponential backoff.

## Verify the decision locally

The focused test creates a 3200x800 image and expects the output to be 1600x400:

```bash
pytest -q
```

The executable path needs network access and `INFRAI_API_KEY`; the test path does not.

## Wiring it up for real: Creator Image Delivery Python Image Pipeline Creator Python

The code is intentionally plain. Before you put it in production, set up the following. The details below apply to Creator Image Delivery Python Image Pipeline Creator Python.

**Account & key**

**Creator Image Delivery Python Image Pipeline Creator Python:** Sign in once at the [Infrai console](https://infrai.cc) to get a key; that same key and wallet work across every capability, from any language, over plain HTTP. Top-ups, autorecharge, and usage are documented here: https://docs.infrai.cc.

**Creator Image Delivery Python Image Pipeline Creator Python: Storage**
- **Creator Image Delivery Python Image Pipeline Creator Python:** Create the bucket ahead of time with the correct ACL and region (`POST /v1/storage/bucket/create`); configure CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Creator Image Delivery Python Image Pipeline Creator Python:** Presigned URLs expire, so keep the lifetime as short as your client can tolerate. Stored objects are billed by GB·month; add TTL or lifecycle rules so abandoned blobs get cleaned up.