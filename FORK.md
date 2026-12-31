# Fork of CloudStream

Public fork of [recloudstream/cloudstream](https://github.com/recloudstream/cloudstream), the
extension-based Android media player used on the Fire TV Stick of the house.

|                |                                                   |
| -------------- | ------------------------------------------------- |
| Upstream       | <https://github.com/recloudstream/cloudstream>    |
| Fork of        | `master` at `9299c23f7` (`v4.9.1`)                |
| `origin`       | this fork (public)                                |
| `upstream`     | the original project, read-only source of updates |
| GitHub Actions | disabled in this repository                       |

Why a fork: a fork keeps the whole history and stays reachable from GitHub even if the upstream
repository moves or disappears. It is public because the project is **GPL-3.0** (`LICENSE`) — free
to copy and redistribute.

Update from upstream:

```sh
git fetch upstream --prune && git merge upstream/master
```

Nothing here is our code except this file and `docs/registro-attivita.md`. The APK installed on the
stick (4.9.1, sha256 `2b78169337c017e223c6130fea8cbdd14280eac9bd8109670c323c09d15a8f67`) is kept in
`~/Projects/apk-fire-tv/`, not here. Setup notes and the Italian provider repository (`doGior`):
`~/Projects/AI_Knowledge/docs/fire-tv-animeworld.md`.

The extension repositories are separate projects — for the Italian ones,
`doGior/doGiorsHadEnough`, of which we keep a private mirror in `~/Projects/dogior`.

## Contributing upstream

Follow the upstream `AI-POLICY.md`: say when AI was used, test the code, be able to explain it.
