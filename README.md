# hacs-isy994 (mike2)

Custom Home Assistant integration for Universal Devices ISY/IoX, based on [shbatm/hacs-isy994](https://github.com/shbatm/hacs-isy994), with local **mike2** changes.

Library: [mjcumming/pyisyox](https://github.com/mjcumming/pyisyox) (`1.0.0b0-mike2`).

## Production install

Do **not** let HACS auto-update this from GitHub. HACS previously wiped the local copy when the GitHub repo 404'd.

1. Copy `custom_components/isy994` onto the HA host.
2. Vendor `pyisyox` at `/config/pyisyox`, then copy the two files in `vendor/pyisyox` over it.
3. Keep `manifest.json` requirements as `pyisyox @ file:///config/pyisyox`.

After editing this repo, copy those two trees onto cabin and Queen.

### Installing without internet

Home Assistant builds `/config/pyisyox` whenever the installed library is missing, such as after its container is rebuilt. `vendor/pyisyox/offline_build.py` builds it with the Python standard library, so nothing is downloaded. The usual `setuptools` backend needs PyPI, and the integration can't load if the internet is down at that moment.

To go back to `setuptools`, replace `/config/pyisyox/pyproject.toml` with:

```toml
[build-system]
requires = ["setuptools"]
build-backend = "setuptools.build_meta"

[project]
name = "pyisyox"
version = "1.0.0b0+mike2"

[tool.setuptools.packages.find]
include = ["pyisyox*"]
```
