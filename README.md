# Jermcee's Unraid templates

Docker templates for my apps, for Unraid's Community Applications.

| App | What it does | Template |
| --- | --- | --- |
| [TeslaMate-AIO](https://github.com/jjermany/teslamate-aio) | TeslaMate, PostgreSQL, Grafana and TeslaMateApi in one container, with optional real fast-charging costs | [teslamate-aio.xml](templates/teslamate-aio.xml) |
| [Optimizarr](https://github.com/jjermany/Optimizarr) | Shrinks a media library by re-encoding it on an Intel GPU | [optimizarr.xml](templates/optimizarr.xml) |
| [Plex Notifier](https://github.com/jjermany/plex-notifier) | Emails Plex users about new episodes of shows they watch | [plex-notifier.xml](templates/plex-notifier.xml) |

## Install without Community Applications

In the Unraid terminal, with the file name of the app you want:

```bash
wget -P /boot/config/plugins/dockerMan/templates-user/ https://raw.githubusercontent.com/jjermany/unraid-templates/main/templates/teslamate-aio.xml
```

Then open the Docker tab, choose **Add Container** and pick the app from the template list.

## Help

Open an issue in the app's own repository, linked in the table above.

## Adding or changing a template

- One XML file per app in `templates/`. The rules are in Unraid's [field reference](https://ca.unraid.net/submit/help/xml-field-reference).
- Starting values go in `Default`; the `Config` element itself stays empty. Never commit a template copied from a server: it holds real passwords and keys.
- When an app gets a new setting, add it here too. TeslaMate-AIO and Optimizarr also keep a template in their own repository.
- After a change, run **Validate** and **Scan** on the [submission page](https://ca.unraid.net/submit/new).

## License

[MIT](LICENSE)
