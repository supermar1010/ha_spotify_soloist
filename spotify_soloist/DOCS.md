# Spotify Soloist add-on

Runs [Spotify Soloist](https://developer.spotify.com/documentation/soloist),
Spotify's official headless Spotify Connect receiver, on Home Assistant.
Audio plays through the host's audio output (see the **Audio** section on
this add-on's page).

This add-on is unofficial and not affiliated with Spotify. It does not ship
Soloist: on first start it downloads Soloist from Spotify's CDN on your
machine. Soloist is subject to Spotify's terms.

## Setup

1. Create a Soloist API key on the
   [Spotify for Developers dashboard](https://developer.spotify.com/dashboard).
   This needs a Spotify Premium account.
2. Enter the key as `api_key` and start the add-on.
3. In the Spotify app on the same network, select the device named
   `device_name`. Soloist stores the session, so pairing happens once.
4. Optionally, install the **Spotify Soloist** integration to control the
   device from Home Assistant automations.

## Choosing the audio output

Soloist plays through Home Assistant's audio service (PulseAudio). To pick
the speaker, open this add-on's **Configuration** tab, set **Output** in the
**Audio** section to your device (for example a USB DAC or HDMI), save, and
restart the add-on. The log shows the output in use at startup
(`Audio output: ...`).

The output may come and go, for example a USB DAC that an automation switches
on when music starts. If it disappears while Soloist has an audio stream (for
example while paused), the stream falls back to the system default output.
As soon as the output appears again, the add-on moves playback to it and logs
`Moved playback to ...`.

Since Soloist 2.0 (December 2026), Soloist cannot *start* playback while the
output is missing. Pressing play then fails without a sound and the player
stays paused: Home Assistant never sees "playing" or "buffering", so an
automation that switches the output on when playback starts does not run.
Switch the output on when the device is selected in Spotify instead:

- Turn the output on when the media player leaves `off` (the device was
  picked as the Spotify Connect target), then press play again once the
  output is ready.
- When an automation switches the output off, also turn the media player off
  (`media_player.turn_off`), so the device is released. Picking it again in
  Spotify then turns the output back on.

```yaml
triggers:
  - trigger: state
    entity_id: media_player.my_soloist
    from: "off"
actions:
  - action: switch.turn_on
    target: {entity_id: switch.dac_power}
  - delay: {seconds: 10}   # until the DAC is ready
  - action: media_player.media_play
    target: {entity_id: media_player.my_soloist}
```

The log also shows `Output ... appeared` / `disappeared`. If Soloist reports
playing but has no audio stream for 20 seconds (for example after Home
Assistant's audio service restarted), the add-on logs a warning with a short
`Audio (...)` snapshot (outputs with state, mute and volume, and Soloist's
stream). After 60 seconds it restarts Soloist as a last resort; press play
again in Spotify.

With `verbose` on, such snapshots are also logged when playback starts or
moves and when an output appears or disappears. They report whether audio
actually reaches the output (`signal=audio` or `signal=silent`) and the
stream latency, and are repeated 15 seconds after playback starts or moves and
every 5 minutes while playing. Turn `verbose` on while tracking down a
no-sound problem, and include the snapshots when reporting it.

If the list is empty or the device is missing, check what the host sees
with the [Terminal & SSH add-on](https://github.com/home-assistant/addons/tree/master/ssh):

```bash
ha audio info                        # lists outputs and the default
ha audio default output --name <output-name>   # sets the system default
ha audio reload                      # after plugging in a USB DAC
```

With **Default** selected, the add-on uses the system default output.

## Options

| Option | Default | Description |
|---|---|---|
| `device_name` | `Home Assistant` | Name in Spotify's device picker. |
| `api_key` | | Your Soloist API key. Required. |
| `websocket_port` | `9090` | Port of the local control API, bound to `127.0.0.1`. |
| `initial_volume` | | Volume 0–100 at startup. Empty uses Soloist's default (40). |
| `cache_size_mb` | | Playback cache limit. `0` means unlimited, otherwise at least 100. |
| `update_check_interval_hours` | `12` | How often to look for a new Soloist build. |
| `update_hour` | `4` | Local hour (0–23) when a downloaded update is installed. |
| `reset_pairing` | `false` | Clear the stored Spotify session at start. Turn it off again afterwards. |
| `verbose` | `false` | Verbose Soloist logs. |

## Updates

Soloist builds expire 90 days after they are built. The add-on checks
Spotify's CDN regularly, downloads new builds in the background, and
installs them at `update_hour`. If a build expires anyway, the add-on
replaces it right away. The log shows the installed build at every start.

## Troubleshooting

- **Device does not show up in Spotify:** the phone must be on the same
  network as Home Assistant, and mDNS must not be blocked between them.
- **No sound:** check the output in the add-on's **Audio** section and run
  `ha audio info` (see [Choosing the audio output](#choosing-the-audio-output)).
- **"Could not install Soloist":** Home Assistant cannot reach
  `soloist-builds.spotifycdn.com`. The add-on retries every 5 minutes.
- **Wrong account / start over:** enable `reset_pairing`, restart, pair
  again, then disable it.

Do not post your API key, unredacted logs or the `/data` folder in public
issues.
