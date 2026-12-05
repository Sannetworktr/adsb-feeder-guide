# ADS-B Feeder Guide

## Connect in three steps

1. Open the [guided ADSB setup](https://www.sannetwork.net/connect/adsb?lang=en). Choose your existing receiver; a second container is not required. New Raspberry Pi users should first install a local decoder using the ADS-B / adsb.im guide.
2. Sign in, open **Stations → Add station**, give the receiver a name, select **ADSB**, accept the Data Supply Declaration and create its sending connection. Copy the key once. Use a separate connection for each physical receiver and data type. Existing station keys and UUIDs remain valid; do not rotate or recreate them to use this guide.
3. Follow the generated setup, send real decoded data, then refresh **Stations**, claim the matching station and save its location and equipment. Check accepted uploads and last received time. A TCP connection alone is not evidence of accepted data. Claimed station locations appear on the member map; radio messages and VHF audio need not contain entity positions.

Keep your existing destinations and decoder configuration. Do not replace a global Ultrafeeder UUID. The setup does not enable redistribution of a third party's data.

### Existing adsb.im / Ultrafeeder / readsb

Copy the station-specific connector generated in the member panel:

```text
adsb,ingest.sannetwork.net,30004,beast_reduce_plus_out,uuid=YOUR_SAN_UUID;
```

- adsb.im: Setup → Expert → Additional ultrafeeder parameters → append to `ULTRAFEEDER_CONFIG`.
- Ultrafeeder: append the connector to existing `ULTRAFEEDER_CONFIG`, retaining all other entries. Validate with `docker compose config --quiet`, then recreate only `ultrafeeder`. Recreation can briefly interrupt reception.
- readsb: append `--net-connector=ingest.sannetwork.net,30004,beast_reduce_plus_out,uuid=YOUR_SAN_UUID` to the existing service arguments.
- Do not run Beast and the HTTPS uploader against the same SAN connection simultaneously.

### Optional MLAT

After claiming the ADS-B station, save accurate antenna latitude, longitude and height above mean sea level. Use this station's ADS-B sending key and station ID. Download [san-mlat.py](https://www.sannetwork.net/san-mlat.py) and install the official [mlat-client](https://github.com/wiedehopf/mlat-client).

```sh
python3 san-mlat.py --configure ~/.config/san-mlat/config.json
python3 san-mlat.py --config ~/.config/san-mlat/config.json
# Separate terminal / service; replace the three location placeholders:
mlat-client --input-type dump1090 --input-connect 127.0.0.1:30005 --server 127.0.0.1:31094 --no-udp --user SAN --lat LATITUDE --lon LONGITUDE --alt HEIGHT_M
```

The TLS relay binds only localhost. MLAT needs your own raw receiver timestamps, not merged or rebroadcast positions. Never loop MLAT results back into the raw input. **Connected · waiting for peers** differs from **Synchronized**; at least four suitably placed receivers with common coverage are recommended. The ADS-B connector itself is not MLAT.

Share aircraft positions decoded by your own 1090 MHz ADS-B receiver.

## Direct Ultrafeeder / Beast

Members open https://www.sannetwork.net/member?lang=en#api, create an ADS-B **sending** key using the existing data-sharing declaration, then click **Create connection** in **Direct Ultrafeeder / Beast connection**. Copy the complete generated line:

```text
adsb,ingest.sannetwork.net,30004,beast_reduce_plus_out,uuid=YOUR_SAN_UUID;
```

Append this line to the existing `ULTRAFEEDER_CONFIG`; keep every existing destination. Validate the existing Compose project and recreate only its Ultrafeeder service (replace the service name when different):

```sh> [!TIP]
> **SAN station setup**
> 1. Sign in, then open the [ADSB setup guide](https://www.sannetwork.net/connect/adsb?lang=en). Choose your decoder or local source and name the station.
> 2. Create a sending connection for that receiver and data type. Apply the generated setup locally and start the sender. Keep existing keys, UUIDs and feed destinations.
> 3. In **Member → Stations**, verify an accepted upload from that connection. If **Check data flow** is available, use it to find the matching station.
> 4. Open the claim form, save the location and equipment, then confirm the station and its last-received time under **Stations**.


docker compose config --quiet
docker compose up -d ultrafeeder
```

Recreating Ultrafeeder briefly interrupts decoding; existing destinations reconnect automatically. Do not paste this fragment as a replacement for the whole environment variable. The per-connector `uuid=` keeps the UUID used for other networks unchanged. A global Ultrafeeder UUID alone is not registered with SAN: use the line from SAN's panel.

Fresh decoded positions enter the same contributor API/storage, station claim, coverage, ranking and map flow as HTTPS uploads. After the first positions arrive, claim the station and enter its location and receiver details. An unclaimed station is excluded from public aircraft maps. The receiver must currently have decodable aircraft positions; an established socket alone does not create position records. Positions publish in bounded snapshots every 15 seconds (maximum 1,000 fresh aircraft), not a raw-message archive. Do not run the HTTPS adapter and Beast feed on the same SAN ADS-B key simultaneously.

This endpoint accepts ADS-B / Mode-S input. It is **not** an MLAT-server connection and does not calculate MLAT positions. Known MLAT timestamp markers and stale/MLAT/TIS-B JSON position records are excluded. Share only your own receiver data or data you are authorized to share.

Beast TCP is unencrypted. The registered UUID is an attribution identifier, not cryptographic proof of the sender. Keep your personal connection line private. Existing partner key IP allowlists, active/paused state, member disabling and key revocation are enforced at authorization and before publishing. Remove the connection in the panel or revoke/pause the ADS-B sending key to stop access; active connections are rechecked every 15 seconds.



## Send data

Endpoint `POST https://ingest.sannetwork.net/api/contribute/adsb`

Content type `application/json`

Supply the key through the `X-Ingest-Key` request header. Keep it in a local secret store or an environment variable and out of source control, URLs, logs and screenshots.

### Payload structure

The example below documents the shape only. Replace zero timestamps with current Unix seconds and use only real, authorized observations. Do not submit example records.

```json
{"now":0,"aircraft":[{"hex":"abc123","lat":39.9,"lon":32.8,"seen":2}]}
```

Upload your own file after setting `SAN_INGEST_KEY` securely.

```bash
curl --fail-with-body --silent --show-error \
  -H "X-Ingest-Key: ${SAN_INGEST_KEY:?Set your SAN ingest key}" \
  -H 'Content-Type: application/json' \
  --data-binary '@adsb.json' \
  'https://ingest.sannetwork.net/api/contribute/adsb'
```

## Verify and troubleshoot

Check that your decoder clock is correct and that the aircraft position was received within 60 seconds. Inspect the ADS-B tab on the SAN coverage page after claiming the station.

A successful response includes `ok: true` and `stationId`. For HTTP 401 or 403, check the key scope and account access. For HTTP 422, check the payload and timestamps. For HTTP 429, wait at least ten seconds before retrying. Submit only data you are authorized to share.


Updated 5 December 2026. Setup UI changes preserve existing ingest endpoints, validation, consent, ownership and feed destinations. Examples are documentation only; never upload synthetic observations to the public network.
