# Smappee: cloud timeout fix (temporary)

Temporary override of the built-in Smappee integration from Home Assistant 2026.12.2,
with time-outs on the cloud requests (home-assistant/core#198980).

- Updates time out after 60 s, so the sensors don't freeze anymore.
- The token refresh times out after 30 s.
- Setup times out after 60 s and is then retried.
- The realtime power values (MQTT) are renewed every 5 minutes, so they don't stay stuck on an old value (e.g. car charging power) for hours anymore.

Remove `custom_components/smappee` once the fix is in a Home Assistant release.
