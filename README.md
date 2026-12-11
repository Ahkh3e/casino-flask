# Self-exclusion check (Linux Flask)

Checks guests at the door against the self-exclusion list. I put this together in Python for Linux Flask.

Entry capture, one match, and the probe image is deleted straight after the call.

The matching runs in the FaceOnLive SDK, so the images stay on your own device or server.

## Getting it running

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the recognition service on port 8092 and activate it with your key.
3. Run `REFERENCE_IMAGE=/path/to/ref.jpg python app.py` and open http://127.0.0.1:8000.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Gotchas

The Flask app is a thin proxy. Keep the reference photo on the server, not in the browser.

I tested this on a couple of devices only. Your results may differ.
