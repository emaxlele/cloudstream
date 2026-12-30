# Mirror of CloudStream

Private mirror of [recloudstream/cloudstream](https://github.com/recloudstream/cloudstream), the
extension-based Android media player used on the Fire TV Stick of the house.

|                |                                                   |
| -------------- | ------------------------------------------------- |
| Upstream       | <https://github.com/recloudstream/cloudstream>    |
| Cloned         | 2026-12-31, `master` at `9299c23f7` (`v4.9.1`)    |
| `origin`       | this private repository                           |
| `upstream`     | the original project, read-only source of updates |
| GitHub Actions | disabled in this repository                       |

Update from upstream:

```sh
git fetch upstream && git merge upstream/master
```

The APK installed on the stick (4.9.1, sha256 `2b78169337c017e223c6130fea8cbdd14280eac9bd8109670c323c09d15a8f67`)
is kept in `~/Projects/apk-fire-tv/`, not here. Setup notes and the Italian provider repository
(`doGior`): `~/Projects/AI_Knowledge/docs/fire-tv-animeworld.md`.

## License

GPL-3.0 (see `LICENSE`). Unlike a private copy of unlicensed code, this project **is** open source:
a public fork would be allowed. It is kept private here only so the account does not publish a
streaming app; if a patch is worth sharing, open a pull request on the upstream repository and
follow its `AI-POLICY.md` (say when AI was used, test the code, be able to explain it).

The mirror does not include the extension repositories: those are separate projects (for the
Italian ones, `doGior/doGiorsHadEnough`, mirrored privately as `~/Projects/dogior`).
