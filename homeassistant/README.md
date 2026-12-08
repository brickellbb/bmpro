# Home Assistant snippets

## Play Family Room Bell

Plays a school-period style electric bell on `media_player.family_room_david_s_fire_tv_cube`, triggered from a dashboard button.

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

Or call notify directly:

```yaml
action: notify.alexa_media
data:
  target:
    - media_player.family_room_david_s_fire_tv_cube
  message: >-
    <audio src='soundbank://soundlibrary/musical/amzn_sfx_buzzer_loud_alarm_01'/>
    <audio src='soundbank://soundlibrary/musical/amzn_sfx_buzzer_loud_alarm_01'/>
  data:
    type: tts
```

### Notes

- Alexa’s sound library has no true “school bell.” This uses the loud electric buzzer twice — the closest built-in to a class-change ring.
- Alternatives in the script comments: electronic buzz, small buzzer, bell timer.
- If notify doesn’t reach the Fire TV Cube, try a nearby Echo, or fall back to `media_player.play_media` with `media_content_type: sound` and `media_content_id: buzzers_pistols_01`.
- To wire a physical Z-Wave/Zigbee button instead of a dashboard card, create an automation: trigger on the button press → action `script.play_family_room_bell`.
