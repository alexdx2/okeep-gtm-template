# OKeep Analytics for Google Tag Manager

Installs [OKeep Analytics](https://okeep.io/analytics) on a site from its own
Tag Manager container: visits, leads and calls, joined to the ad that brought
them.

## Tags

| Tag type | Trigger | Fields |
|---|---|---|
| Load | Initialization - All Pages | Public key |
| Event | any trigger of yours (form sent, thank-you page, call click) | Public key, Event name, Event properties |
| Identify | any trigger where the person is known | Public key, E-mail / Phone / User id (variables) |

The public key (`pk_...`) is in OKeep under Settings › Install. One key per
site; a Constant variable keeps it in one place across the three tags.

## Consent

**My banner controls tags (Google consent mode)**, on the Load tag, off by
default.

- Off: visits are counted without device memory (no cookie, no local storage),
  and nothing is said on ads: no banner gave an answer, so Google reads the
  conversions' consent as unspecified.
- On: the tag follows the banner: `analytics_storage` for device memory,
  `ad_user_data` and `ad_personalization` for what conversions may tell ad
  networks, each switching the moment the banner updates it.

## Permissions

| Permission | Scope |
|---|---|
| Injects scripts | `https://a.okeep.io/okeep.js` |
| Accesses global variables | `okeepq` (read, write) |
| Accesses consent state | `analytics_storage`, `ad_user_data`, `ad_personalization` (read) |
| Logs to console | debug and preview only |

Data is stored in the EU. Terms: https://okeep.io/terms · Privacy:
https://okeep.io/privacy

## License

Apache License 2.0, see [LICENSE](LICENSE).
