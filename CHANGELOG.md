# Container image changelog

This changelog covers changes to the `networkstatic/iperf3` image. See
[ESnet's release notes](https://software.es.net/iperf/news.html) for changes to
the iperf3 binary.

## Unreleased

- Update iperf3 from 3.21 to [3.22.1](https://github.com/esnet/iperf/releases/tag/3.22.1),
  which includes the security fixes in [3.22](https://github.com/esnet/iperf/releases/tag/3.22).
- Publish version and unique build tags alongside `latest`. The build tag
  identifies the workflow run and attempt, including for monthly rebuilds.
- Add OCI labels for the iperf3 version, source repository, and commit.

## Previous image

- The Dockerfile pinned iperf3 3.21 on Debian Trixie Slim. The workflow published
  to `latest`, including on scheduled rebuilds.
