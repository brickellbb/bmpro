# Home Assistant snippets

## Play Family Room Bell

Plays a built-in Alexa church-bell sound on `media_player.family_room_david_s_fire_tv_cube`, triggered from a dashboard button.

### 1. Create the script

**UI path (recommended)**

1. Go to **Settings → Automations & scenes → Scripts**
2. **Create script → Create new script**
3. Open the three-dot menu → **Edit in YAML**
4. Replace the contents with the body from [`scripts/play_family_room_bell.yaml`](scripts/play_family_room_bell.yaml) (the `play_family_room_bell:` block, without needing an outer `script:` key if the UI already scopes it)
5. **Save**

**YAML package path**

If you use packages, include:

```yaml
script: !include scripts/play_family_room_bell.yaml
```

Or copy the script key under your existing `script:` section.

### 2. Add a dashboard button

1. Open a dashboard → **Edit** → **Add card** → **Manual**
2. Paste [`lovelace/family_room_bell_button.yaml`](lovelace/family_room_bell_button.yaml)
3. **Save**

Tap the button to ring the bell.

### 3. Quick test

**Developer tools → Actions**:

```yaml
action: script.play_family_room_bell
```

Or call `media_player.play_media` directly with:

- `entity_id`: `media_player.family_room_david_s_fire_tv_cube`
- `media_content_type`: `sound`
- `media_content_id`: `amzn_sfx_church_bell_1x_02`

### Notes

- This uses Amazon’s built-in sound library via Alexa Media Player–style `play_media` (`sound` content type). No MP3 hosting is required.
- Fire TV Cubes sometimes handle sounds less reliably than Echo speakers. If you hear nothing, try `bell_02` or `amzn_sfx_doorbell_chime_01`, or point the script at a nearby Echo entity.
- To wire a physical Z-Wave/Zigbee button instead of a dashboard card, create an automation: trigger on the button press → action `script.play_family_room_bell`.
