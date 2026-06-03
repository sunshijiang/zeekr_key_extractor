# Zeekr Home Assistant CN SMS-login patch

This repository is the `wysie/zeekr_key_extractor` project, not the upstream
`Fryyyyy/zeekr_homeassistant` custom integration. The requested integration code
is provided as a ready-to-apply patch in:

- `patches/zeekr_homeassistant_cn_sms.patch`

Apply it from the root of a `Fryyyyy/zeekr_homeassistant` checkout:

```bash
git apply /path/to/zeekr_key_extractor/patches/zeekr_homeassistant_cn_sms.patch
```

The patch adds:

- a `CN` region option;
- a CN-only config-flow branch that asks for `phone_number` and `sms_code`
  instead of `password`;
- a local `ZeekrChinaApi` auth shim using `api-gw-toc.zeekrlife.com` and
  `X-API-SIGNATURE-VERSION: 2.1` HMAC headers;
- SMS-code error messages and a note about using a dedicated sub-account to avoid
  mobile-app session conflicts;
- README setup instructions for China-region users.

The endpoint paths and response-shape normalisation are intentionally isolated in
`custom_components/zeekr_ev/api.py` so maintainers can adjust them if a newer
Zeekr Life APK changes the exact captured route names or JSON field names.
