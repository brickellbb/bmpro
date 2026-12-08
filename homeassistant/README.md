# Home Assistant snippets

## Play Family Room Bell

Rings a **service / call bell** (classic double ding) on `media_player.family_room_david_s_fire_tv_cube` from a dashboard button.

Alexa has no built-in servant/call-bell clip that matches, so this uses a real Mixkit service-bell sample hosted by Home Assistant.

### 1. Host the sound file

1. Copy [`www/call_bell.mp3`](www/call_bell.mp3) to your Home Assistant machine at:
   - `/config/www/call_bell.mp3`
2. Confirm it loads in a browser:
   - `https://brickellhome.duckdns.org/local/call_bell.mp3`
3. Optional single ding: also copy [`www/call_bell_single.mp3`](www/call_bell_single.mp3) the same way.

License notes: [`www/call_bell.LICENSE.txt`](www/call_bell.LICENSE.txt).

### 2. Create the script

**UI path (recommended)**

1. Go to **Settings → Automations & scenes → Scripts**
2. **Create script → Create new script**
3. Open the three-dot menu → **Edit in YAML**
4. Paste the body from [`scripts/play_family_room_bell.yaml`](scripts/play_family_room_bell.yaml)
5. **Save**

If your HA URL is not `brickellhome.duckdns.org`, change the `audio src` hostname in the script.

### 3. Add a dashboard button

1. Open a dashboard → **Edit** → **Add card** → **Manual**
2. Paste [`lovelace/family_room_bell_button.yaml`](lovelace/family_room_bell_button.yaml)
3. **Save**

### 4. Quick test

**Developer tools → Actions**:

```yaml
action: script.play_family_room_bell
```

Or notify directly:

```yaml
action: notify.alexa_media
data:
  target:
    - media_player.family_room_david_s_fire_tv_cube
  message: >-
    <audio src='https://brickellhome.duckdns.org/local/call_bell.mp3'/>
  data:
    type: tts
```

### Notes

- The MP3 is converted to Alexa SSML requirements: 16 kHz, mono, 48 kbps.
- Alexa must be able to fetch the HTTPS URL (DuckDNS / Nabu Casa / similar). Local-only `http://homeassistant.local` will not work for Alexa.
- If the Fire TV Cube stays silent, try a nearby Echo with the same script target.
- To wire a physical Z-Wave/Zigbee button: automation trigger → `script.play_family_room_bell`.
