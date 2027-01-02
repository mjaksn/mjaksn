# mjaksn

Small networking and hardware tools, a Windows memory forensics monitor, and
a shed for the scripts that belong to none of them. Mostly Python, mostly no
dependencies, and each one built to be read as well as run.

| Project | What it is | Latest | Build |
| --- | --- | --- | --- |
| [nettail](https://github.com/mjaksn/nettail) | `tail -f` for your network: a NetFlow and IPFIX collector that prints flows with hostnames, colour and a live status bar | [![PyPI](https://img.shields.io/pypi/v/nettail)](https://pypi.org/project/nettail/) | [![CI](https://github.com/mjaksn/nettail/actions/workflows/ci.yml/badge.svg)](https://github.com/mjaksn/nettail/actions/workflows/ci.yml) |
| [netflume](https://github.com/mjaksn/netflume) | NetFlow v5, NetFlow v9 and IPFIX collection and parsing, as a library | [![PyPI](https://img.shields.io/pypi/v/netflume)](https://pypi.org/project/netflume/) | [![CI](https://github.com/mjaksn/netflume/actions/workflows/ci.yml/badge.svg)](https://github.com/mjaksn/netflume/actions/workflows/ci.yml) |
| [lanname](https://github.com/mjaksn/lanname) | Address to hostname lookup on a local network: reverse DNS, mDNS and NetBIOS, cached and non-blocking | [![PyPI](https://img.shields.io/pypi/v/lanname)](https://pypi.org/project/lanname/) | [![CI](https://github.com/mjaksn/lanname/actions/workflows/ci.yml/badge.svg)](https://github.com/mjaksn/lanname/actions/workflows/ci.yml) |
| [readerboard](https://github.com/mjaksn/readerboard) | An HTTP service for BetaBrite and Alpha protocol LED signs, with alerts, scheduling and clock sync | [![PyPI](https://img.shields.io/pypi/v/readerboard)](https://pypi.org/project/readerboard/) | [![CI](https://github.com/mjaksn/readerboard/actions/workflows/ci.yml/badge.svg)](https://github.com/mjaksn/readerboard/actions/workflows/ci.yml) |
| [stormhook](https://github.com/mjaksn/stormhook) | Watches public weather data for one location and calls webhooks when configured triggers fire | [![PyPI](https://img.shields.io/pypi/v/stormhook)](https://pypi.org/project/stormhook/) | [![CI](https://github.com/mjaksn/stormhook/actions/workflows/ci.yml/badge.svg)](https://github.com/mjaksn/stormhook/actions/workflows/ci.yml) |
| [bravia-http-remote](https://github.com/mjaksn/bravia-http-remote) | A single-page console for controlling a Sony Bravia display over your network | [![Release](https://img.shields.io/github/v/release/mjaksn/bravia-http-remote)](https://github.com/mjaksn/bravia-http-remote/releases/latest) | [![CI](https://github.com/mjaksn/bravia-http-remote/actions/workflows/ci.yml/badge.svg)](https://github.com/mjaksn/bravia-http-remote/actions/workflows/ci.yml) |
| [cec-ir-bridge](https://github.com/mjaksn/cec-ir-bridge) | Volume control for an IR-only soundbar from the Apple TV Remote app, over HDMI-CEC and an ESP32 IR blaster | [![Release](https://img.shields.io/github/v/release/mjaksn/cec-ir-bridge)](https://github.com/mjaksn/cec-ir-bridge/releases/latest) | [![CI](https://github.com/mjaksn/cec-ir-bridge/actions/workflows/ci.yml/badge.svg)](https://github.com/mjaksn/cec-ir-bridge/actions/workflows/ci.yml) |
| [toolshed](https://github.com/mjaksn/toolshed) | Small scripts and helper apps that belong to no particular project, one directory per tool, and mixed languages on purpose | no releases | [![CI](https://github.com/mjaksn/toolshed/actions/workflows/ci.yml/badge.svg)](https://github.com/mjaksn/toolshed/actions/workflows/ci.yml) |

## Where everything stands

The badges above say whether the last build passed and what the registries
serve. They cannot say whether those two agree with each other, or whether a
tag is on the branch it claims to be on, so the table below asks, of every
repository in the table above.

[`scripts/sweep.py`](scripts/sweep.py) reads it fresh from GitHub, PyPI and
both container registries every morning and writes what it found here. It is
standard library only and clones nothing. When something is genuinely wrong,
as opposed to merely untidy, the run fails rather than quietly updating a
table nobody reads.

<!-- sweep:start -->

| Repo | Version | Release | Tags on main | Unreleased | CI | PRs | Unmerged | Published |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| nettail | 0.23.1 | v0.23.1 | all 30 | 1 commit | success | 2 | dependabot/docker/python-08a4c22 (+1/-3), dependabot/github_actions/actions/download-artifact-8.0.2 (+1/-4) | PyPI 0.23.1, GHCR 0.23.1, Docker Hub 0.23.1 |
| netflume | 0.6.0 | v0.6.0 | all 8 | 12 commits | success | 3 | dependabot/pip/dot-github/requirements/librt-0.17.0 (+1/-2), dependabot/pip/dot-github/requirements/mypy-extensions-1.2.0 (+1/-2), dependabot/pip/dot-github/requirements/pycparser-3.11 (+1/-2) | PyPI 0.6.0 |
| lanname | 0.5.0 | v0.5.0 | all 6 | 8 commits | success | 2 | dependabot/pip/tools/poker/pyside6-essentials-6.12.1 (+1/-0), dependabot/pip/tools/poker/shiboken6-6.12.1 (+1/-0) | PyPI 0.5.0 |
| readerboard | 0.10.1 | v0.10.1 | all 19 | 11 commits | success | 5 | dependabot/docker/python-3.15.3-slim (+1/-4), dependabot/github_actions/actions/upload-artifact-7.0.2 (+1/-5), dependabot/pip/fastapi-gte-0.141.1-and-lt-0.166 (+1/-3), dependabot/pip/pytest-asyncio-1.5.0 (+1/-5), dependabot/pip/ruff-gte-0.16.2-and-lt-0.18 (+1/-5), docs/sign-content-diagrams (+4/-3) | PyPI 0.10.1, GHCR 0.10.1, Docker Hub 0.10.1 |
| stormhook | 0.4.0 | v0.4.0 | all 6 | 1 commit | success | 1 | dependabot/docker/python-3.15.3-slim (+1/-0) | PyPI 0.3.0, GHCR 0.4.0, Docker Hub missing 0.4.0 |
| bravia-http-remote | 1.4.0 | v1.4.0 | all 5 | 10 commits | success | 2 | dependabot/docker/python-3.15.3-slim (+1/-0), dependabot/github_actions/actions/setup-node-7.2.0 (+1/-0), split-app-js (+2/-32) | GHCR 1.4.0, Docker Hub 1.4.0 |
| cec-ir-bridge | 0.1.4 | v0.1.4 | all 5 | 1 commit | success | 0 | none | none |
| toolshed | none | none | none | n/a | success | 1 | dependabot/pip/dot-github/ruff-0.17.8 (+1/-0) | none |

Worth knowing:

- stormhook: PyPI has 0.3.0, main says 0.4.0
- stormhook: docker.io/mjaksn/stormhook has no 0.4.0 tag

<sub>Generated: 2027-01-02 07:03 UTC</sub>

<!-- sweep:end -->

Read the columns this way. **Tags on main** counts tags that are ancestors of
`main`; a tag put on a release branch before it was squash merged is not one,
and the history stops describing it. **Unreleased** is how far `main` has
moved since the newest release, which is normal in itself. **Published** is
what the registries actually serve, asked of them rather than inferred from a
green publish job. **CI** is the latest run of each workflow on `main`,
leaving out any the sweep is told is a fixture rather than a check: toolshed's
Dungeon Crawl exists to be dispatched at and fails on purpose when fed bad
input, so its runs are not read. A repository that releases nothing, which is
what the shed is and what Memlapse is for now, shows `none` and `n/a` where
those questions do not apply, and the columns that say anything about it are
CI, PRs and Unmerged.

## Are you cool enough

Nothing third-party is used within seven days of its release. Dependabot has
a cooldown setting for that, and the repositories above that use Dependabot
set it, but it only holds where the registry tells Dependabot when a version
came out, and Docker Hub does not.
[`scripts/are_you_cool_enough.py`](scripts/are_you_cool_enough.py) asks the
registries itself, every morning after the sweep, for each open Dependabot
pull request in the repositories above, and writes the ones that have waited
long enough here, then the ones still waiting with the moment each clears.
One it could not date at all is only in the run's summary, with the reason.
It reads the project table above for the repositories to check, so a row
added there is a row checked here.

<!-- cool:start -->

- nettail: [ci: bump actions/download-artifact from 8.0.1 to 8.0.2](https://github.com/mjaksn/nettail/pull/93)
- netflume: [ci: bump pycparser from 3.0 to 3.11 in /.github/requirements](https://github.com/mjaksn/netflume/pull/74)
- netflume: [ci: bump librt from 0.15.0 to 0.17.0 in /.github/requirements](https://github.com/mjaksn/netflume/pull/73)
- netflume: [ci: bump mypy-extensions from 1.1.0 to 1.2.0 in /.github/requirements](https://github.com/mjaksn/netflume/pull/72)
- lanname: [poker: bump pyside6-essentials from 6.12.0 to 6.12.1 in /tools/poker](https://github.com/mjaksn/lanname/pull/52)
- lanname: [poker: bump shiboken6 from 6.12.0 to 6.12.1 in /tools/poker](https://github.com/mjaksn/lanname/pull/51)
- readerboard: [deps: bump python from 3.15.2-slim to 3.15.3-slim](https://github.com/mjaksn/readerboard/pull/137)
- readerboard: [ci: bump actions/upload-artifact from 7.0.1 to 7.0.2](https://github.com/mjaksn/readerboard/pull/134)
- readerboard: [deps: bump pytest-asyncio from 1.4.1 to 1.5.0](https://github.com/mjaksn/readerboard/pull/133)
- readerboard: [deps: update fastapi requirement from <0.163,>=0.141.1 to >=0.141.1,<0.169](https://github.com/mjaksn/readerboard/pull/132)
- readerboard: [deps: update ruff requirement from <0.17,>=0.16.2 to >=0.16.2,<0.18](https://github.com/mjaksn/readerboard/pull/131)
- stormhook: [deps: bump python from 3.15.2-slim to 3.15.3-slim](https://github.com/mjaksn/stormhook/pull/56)
- bravia-http-remote: [ci: bump actions/setup-node from 7.1.0 to 7.2.0](https://github.com/mjaksn/bravia-http-remote/pull/40)
- bravia-http-remote: [deps: bump python from 3.15.2-slim to 3.15.3-slim](https://github.com/mjaksn/bravia-http-remote/pull/39)
- toolshed: [ci: bump ruff from 0.17.5 to 0.17.8 in /.github](https://github.com/mjaksn/toolshed/pull/66)

<sub>Checked: 2027-01-02 07:33 UTC</sub>

<!-- cool:end -->

## Tooling

Claude Code is my preferred coding assistant, and this is the one place it
is named. Individual projects, commits and files do not credit the agent or
model behind them; a credit on every item reads as an advertisement. The
same thinking puts agent instructions in AGENTS.md rather than one vendor's
file, and keeps JetBrains and VS Code configurations in parallel. I am not
in the business of promoting one commercial tool over another, and none of
them should be a condition of using or adopting anything here.
