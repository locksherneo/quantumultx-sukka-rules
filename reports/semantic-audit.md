# Quantumult X Sukka semantic audit

- Sources: 69
- Native filter rules: 659503
- Removed Sukka markers: 1
- Removed duplicate rules: 1
- Deferred IP rules: 52
- URL rewrite rules: 179
- Unsupported no-resolve options: 1024

| Source | Policy | Rules | Deferred IP | Rewrite |
| --- | --- | ---: | ---: | ---: |
| `domainset/apple_cdn` | `direct` | 160 | 0 | 0 |
| `domainset/cdn` | `direct` | 4704 | 0 | 0 |
| `domainset/download` | `direct` | 1972 | 0 | 0 |
| `domainset/game-download` | `direct` | 53 | 0 | 0 |
| `domainset/icloud_private_relay` | `reject` | 7 | 0 | 0 |
| `domainset/reject` | `reject` | 148117 | 0 | 0 |
| `domainset/reject_extra` | `reject` | 362376 | 0 | 0 |
| `domainset/reject_phishing` | `reject` | 127860 | 0 | 0 |
| `domainset/speedtest` | `direct` | 3551 | 0 | 0 |
| `non_ip/ai` | `proxy` | 60 | 0 | 0 |
| `non_ip/apple_cdn` | `direct` | 0 | 0 | 0 |
| `non_ip/apple_cn` | `direct` | 10 | 0 | 0 |
| `non_ip/apple_intelligence` | `proxy` | 6 | 0 | 0 |
| `non_ip/apple_services` | `proxy` | 17 | 1 | 0 |
| `non_ip/cdn` | `direct` | 86 | 0 | 0 |
| `non_ip/cloudmounter` | `proxy` | 1 | 0 | 0 |
| `non_ip/direct` | `direct` | 184 | 0 | 0 |
| `non_ip/domestic` | `direct` | 879 | 0 | 0 |
| `non_ip/download` | `direct` | 10 | 0 | 0 |
| `non_ip/gitlab` | `proxy` | 2 | 0 | 0 |
| `non_ip/global` | `proxy` | 1279 | 0 | 0 |
| `non_ip/global_plus` | `proxy` | 0 | 0 | 0 |
| `non_ip/lan` | `direct` | 50 | 0 | 0 |
| `non_ip/microsoft` | `proxy` | 84 | 0 | 0 |
| `non_ip/microsoft_cdn` | `direct` | 51 | 0 | 0 |
| `non_ip/my_direct` | `direct` | 2 | 0 | 0 |
| `non_ip/my_git` | `proxy` | 8 | 0 | 0 |
| `non_ip/my_plus` | `proxy` | 16 | 0 | 0 |
| `non_ip/my_proxy` | `proxy` | 17 | 0 | 0 |
| `non_ip/my_reject` | `reject` | 49 | 0 | 0 |
| `non_ip/my_tw` | `proxy` | 13 | 0 | 0 |
| `non_ip/my_us` | `proxy` | 7 | 0 | 0 |
| `non_ip/neteasemusic` | `direct` | 5 | 0 | 0 |
| `non_ip/reject-drop` | `reject` | 31 | 0 | 0 |
| `non_ip/reject-no-drop` | `reject` | 51 | 0 | 0 |
| `non_ip/reject-url-regex` | `reject` | 1 | 0 | 176 |
| `non_ip/reject` | `reject` | 324 | 51 | 3 |
| `non_ip/sogouinput` | `direct` | 12 | 0 | 0 |
| `non_ip/stream` | `proxy` | 322 | 0 | 0 |
| `non_ip/stream_biliintl` | `proxy` | 6 | 0 | 0 |
| `non_ip/stream_eu` | `proxy` | 11 | 0 | 0 |
| `non_ip/stream_hk` | `proxy` | 32 | 0 | 0 |
| `non_ip/stream_jp` | `proxy` | 28 | 0 | 0 |
| `non_ip/stream_kr` | `proxy` | 4 | 0 | 0 |
| `non_ip/stream_tw` | `proxy` | 38 | 0 | 0 |
| `non_ip/stream_us` | `proxy` | 52 | 0 | 0 |
| `non_ip/telegram` | `proxy` | 15 | 0 | 0 |
| `non_ip/domestic_cdn` | `proxy` | 47 | 0 | 0 |
| `ip/ai` | `proxy` | 844 | 0 | 0 |
| `ip/apple_services` | `proxy` | 10 | 0 | 0 |
| `ip/cdn` | `direct` | 3 | 0 | 0 |
| `ip/china_ip` | `direct` | 3875 | 0 | 0 |
| `ip/china_ip_ipv6` | `direct` | 1287 | 0 | 0 |
| `ip/domestic` | `direct` | 2 | 0 | 0 |
| `ip/download` | `direct` | 11 | 0 | 0 |
| `ip/lan` | `direct` | 11 | 0 | 0 |
| `ip/neteasemusic` | `direct` | 17 | 0 | 0 |
| `ip/reject` | `reject` | 781 | 0 | 0 |
| `ip/stream` | `proxy` | 19 | 0 | 0 |
| `ip/stream_biliintl` | `proxy` | 0 | 0 | 0 |
| `ip/stream_eu` | `proxy` | 0 | 0 | 0 |
| `ip/stream_hk` | `proxy` | 0 | 0 | 0 |
| `ip/stream_jp` | `proxy` | 0 | 0 | 0 |
| `ip/stream_kr` | `proxy` | 0 | 0 | 0 |
| `ip/stream_tw` | `proxy` | 0 | 0 | 0 |
| `ip/stream_us` | `proxy` | 0 | 0 | 0 |
| `ip/telegram` | `proxy` | 14 | 0 | 0 |
| `ip/telegram_asn` | `proxy` | 5 | 0 | 0 |
| `ip/teleproto` | `proxy` | 14 | 0 | 0 |
