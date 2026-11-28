
ADS-B Feeder Guide
Share aircraft positions decoded by your own 1090 MHz ADS-B receiver.

Set up your station
Use a 1090 MHz receive antenna, a compatible SDR and a decoder such as readsb. Confirm that the decoder produces current positions. Convert its snapshot to the structure below, retaining the aircraft’s six-digit hexadecimal ICAO address and position age in seconds.
Sign in to SAN Network and open the member API Center. Create a key scoped to adsb.
Send an initial batch of real observations using the endpoint below. Note the returned station ID and claim it in the member panel.
Check SAN Network coverage and stations. Refresh the page and select the matching feed.
Send data
Endpoint POST https://www.sannetwork.net/api/contribute/adsb

Content type application/json

Supply the key through the X-Ingest-Key request header. Keep it in a local secret store or an environment variable and out of source control, URLs, logs and screenshots.

Payload structure
The example below documents the shape only. Replace zero timestamps with current Unix seconds and use only real, authorized observations. Do not submit example records.

{"now":0,"aircraft":[{"hex":"abc123","lat":39.9,"lon":32.8,"seen":2}]}
Upload your own file after setting SAN_INGEST_KEY securely.

curl --fail-with-body --silent --show-error \
  -H "X-Ingest-Key: ${SAN_INGEST_KEY:?Set your SAN ingest key}" \
  -H 'Content-Type: application/json' \
  --data-binary '@adsb.json' \
  'https://www.sannetwork.net/api/contribute/adsb'
Verify and troubleshoot
Check that your decoder clock is correct and that the aircraft position was received within 60 seconds. Inspect the ADS-B tab on the SAN coverage page after claiming the station.

A successful response includes ok: true and stationId. For HTTP 401 or 403, check the key scope and account access. For HTTP 422, check the payload and timestamps. For HTTP 429, wait at least ten seconds before retrying. Submit only data you are authorized to share.





