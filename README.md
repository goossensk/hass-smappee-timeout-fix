# Smappee: cloud timeout fix (temporary)

Temporary override of the built-in Smappee integration from Home Assistant 2026.12.2,
with time-outs on the cloud requests (home-assistant/core#198980).

- Updates time out after 60 s, so the sensors don't freeze anymore.
- The token refresh times out after 30 s.
- Setup times out after 60 s and is then retried.
- Uses [pysmappee-ng](https://github.com/goossensk/pysmappee-ng) 0.3.1 instead of pysmappee 0.2.29: every cloud request times out after 30 s, and the realtime power values (MQTT) keep coming instead of staying stuck on an old value (e.g. car charging power) for hours.
- MQTT connections are closed when the integration is reloaded, instead of piling up.

Remove `custom_components/smappee` once the fix is in a Home Assistant release.
