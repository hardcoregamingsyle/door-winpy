# Windows Python example: door access check

Opens an access-controlled door for enrolled staff. I put this together in Python for Windows Python.

Reader captures, the on-site service matches against the enrolled list, and the controller gets a yes or no.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## Getting it running

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the liveness service on port 8093.
3. Run `python app.py` and open http://127.0.0.1:8000.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Things to know

The liveness service has no auth either. Bind it to localhost unless you have a gateway.

Fixes and questions are welcome. Open an issue if something breaks.
