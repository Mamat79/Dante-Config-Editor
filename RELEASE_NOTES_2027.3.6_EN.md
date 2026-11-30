## 2027.3.6 — Windows meter reception

- Fixed retrieval of the MAC address for the exact selected Windows Dante adapter. Missing adapter identity previously prevented detailed meter requests from being sent.
- Confirmed by the user on a Yamaha QL1: detailed levels received on UDP 8752 with visible dBFS readings. This does not qualify every device model on the network.
- Devices may provide detailed levels, signal presence only, or no level data. This correction does not change audio subscriptions or device settings.

Windows publication; macOS remains 2027.3.3 until the new DMGs are qualified and published.
