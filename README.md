# ASUS ZenWiFi XD4 Pro PEAP Firmware

Unofficial firmware for **ASUS ZenWiFi XD4 Pro (`XD4PRO`) only**.

Based on ASUS stock/GPL firmware **3.0.0.4.388_24221**.

## What changed

- Adds `802.1x PEAP (MSCHAPv2)` to the stock ASUS WAN authentication page.
- Supports wired PEAP/MSCHAPv2 with **no CA certificate (`no cert`)**.
- Keeps the original `802.1x MD5` option.
- Uses the original ASUS web interface for the username and password.
- PEAP settings persist across reboot.
- All other ASUS stock features and behavior are intended to remain unchanged.

## Firmware

```text
XD4PRO_3.0.0.4_388_24221_PEAP_GITHUB.w
```

Verify the file with `SHA256SUMS`, then upload it through:

```text
Administration > Firmware Upgrade > Manual firmware upload
```

## Notes

- Only for **ASUS ZenWiFi XD4 Pro**. Do not install it on XD4, XD4 Plus,
  XD4S, XD5, or any other model.
- Installing official ASUS firmware will remove the PEAP option.
- `no cert` means the PEAP server certificate is not validated. Use it only
  when required by your network administrator.

Source changes are provided in `asuswrt-xd4pro-peap.patch`.
