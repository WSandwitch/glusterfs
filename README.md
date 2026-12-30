<h1 align="center"><img src="https://www.gluster.org/wp-content/uploads/2016/03/gluster-ant.png" width="320" height="240" alt="Gluster is a free and open source software scalable network filesystem."></h1>

<h4 align="center">
    <a href="https://gluster.slack.com/"><img src=https://img.shields.io/badge/CHATON-SLACK-green></a> 
    <a href="https://www.youtube.com/playlist?list=PLUjCssFKEMhXBqPAGtOA1lYtzS1eWaJuN"><img src=https://img.shields.io/badge/DEV%20SESSIONS-YOUTUBE-red></a> 
    <a href="https://twitter.com/gluster"><img src=https://img.shields.io/badge/FOLLOW-ON%20TWITTER-blue></a><br/><br/>
    <a href="https://docs.gluster.org/en/latest/Quick-Start-Guide/Quickstart/"><img src=https://img.shields.io/badge/%20%20-Quick%20Start%20Guide-yellowgreen?style=for-the-badge></a> 
    <a href="https://docs.gluster.org/en/latest/release-notes/"><img src=https://img.shields.io/badge/%20%20-Release%20Notes-%2341EDF5?style=for-the-badge></a> 
    <a href="https://lists.gluster.org/mailman/listinfo"><img src=https://img.shields.io/badge/%20%20-Mailing%20List-%23F59E41?style=for-the-badge></a> 
    <a href="https://www.gluster.org/community/"><img src=https://img.shields.io/badge/%20-COMMUNITY-%237D41F5?style=for-the-badge></a><br/><br/>
    <a href="https://docs.gluster.org/en/latest/Contributors-Guide/Index/"><img src=https://readme-typing-svg.herokuapp.com?color=%23000000&size=32&center=true&width=600&lines=Contribute+to+Gluster></a>
</h4>


---

<p align="left">
    <a href="https://github.com/gluster/Gluster-Builds/actions"><img src="https://github.com/gluster/Gluster-Builds/actions/workflows/Nightly_Build_Fedora_Latest.yml/badge.svg" alt="Build Status"></a>
    <a href="https://github.com/gluster/Gluster-Builds/actions"> <img src="https://github.com/gluster/Gluster-Builds/actions/workflows/Nightly_Build_Centos7.yml/badge.svg" alt="Coverage Status"></a>
    <a href="https://github.com/gluster/Gluster-Builds/actions"><img src="https://github.com/gluster/Gluster-Builds/actions/workflows/Nightly_Build_Centos8.yml/badge.svg"></a>
    <a href="https://github.com/gluster/Gluster-Builds/actions"><img src="https://github.com/gluster/Gluster-Builds/actions/workflows/nightly-build-debian.yml/badge.svg"></a>
    <a href="https://github.com/gluster/Gluster-Builds/actions"><img src="https://github.com/gluster/Gluster-Builds/actions/workflows/nightly-build-ubuntu.yml/badge.svg"></a>
    <a href="https://ci.centos.org/view/Gluster/job/gluster_build-rpms/"><img src="https://ci.centos.org/buildStatus/icon?job=gluster_build-rpms"></a>
    <a href="https://scan.coverity.com/projects/gluster-glusterfs"><img src="https://scan.coverity.com/projects/987/badge.svg"></a>
 </p>


# Gluster
  Gluster is a software defined distributed storage that can scale to several
  petabytes. It provides interfaces for object, block and file storage.

## Local fork modifications

This repository is a fork of [gluster/glusterfs](https://github.com/gluster/glusterfs)
(branch `rw1m-localbias`, based on upstream `release-11`, commit
`9b408556bc` = v11.2 plus later backports). The following changes are applied
on top of upstream:

### FUSE 1 MiB read/write requests (`d6c5de0d8b`)

- Raise FUSE `max_read` and `max_write` from 128 KiB to 1 MiB, negotiate
  `FUSE_MAX_PAGES` (256 pages) with the kernel, use FUSE protocol minor 28,
  size the FUSE iobuf for the maximum write and mount with
  `max_read=1048576`.
- Files: `contrib/fuse-include/fuse_kernel.h`,
  `xlators/mount/fuse/src/fuse-bridge.c`.

### AFR read-hash-mode 6: local-biased least-pending reads (`e2badf4201`)

- New value `6` for `cluster.read-hash-mode`. Each readable child gets score
  `pending_reads + (local ? 0 : AFR_LOCAL_READ_BIAS)`, with
  `AFR_LOCAL_READ_BIAS = 4`; local bricks win ties and reads spill to remote
  bricks once local pending reads exceed remote pending reads by more than the
  bias.
- Local brick discovery is performed for this mode even when `choose-local`
  is `off` (the mode is intended to be used with `choose-local off`). Clients
  without a local brick in the replica set fall back to least-pending
  selection (mode 3 behavior).
- Files: `xlators/cluster/afr/src/afr.h`,
  `xlators/cluster/afr/src/afr.c`,
  `xlators/cluster/afr/src/afr-common.c`.

### md-cache / readdir-ahead: stale iatt on ctime skew (`7e84811a5c`)

- Replicated bricks have independent clocks, so a completed write after
  create/truncate can carry an apparently older ctime. `md-cache` now
  invalidates the cached iatt and bumps the generation instead of discarding
  the update; `readdir-ahead` accepts the completed fop iatt for modification
  callbacks and keeps the cached iatt for older directory snapshots from
  readdirp.
- Files: `xlators/performance/md-cache/src/md-cache.c`,
  `xlators/performance/readdir-ahead/src/readdir-ahead.c`.

### AFR read-hash-mode 7: disk-utilization-aware reads (`this branch`)

- New value `7` for `cluster.read-hash-mode`. Each brick reports the
  utilization of the block device backing its brick filesystem (resolving
  `mountinfo` -> device-mapper -> writecache origin -> physical disk; top
  block device as fallback) through a service `getxattr`
  `trusted.glusterfs.brick-load` with value
  `util=<percent>;source=origin|fallback|none;dev=<dev>;age_ms=<ms>;valid=0|1`.
- `util` is computed from `delta(io_ticks) / dt * 100` using the brick-load
  probe (about 1 s with jitter, async, negative cache for unsupported
  bricks).
- The client keeps a per-inode sticky read child (`cluster.read-load-sticky-time`,
  default 5 s). While the current child has `util < 80%` it stays selected;
  when busy, it switches only to a child with enough headroom:
  `util_alt <= util_current - cluster.read-load-hysteresis` (default 25
  percentage points, range 0..100; 0 disables hysteresis). If all children
  are busy or probe metrics are unavailable/unsupported, selection falls back
  to mode 6 (local-biased least-pending).
- Mode 7 is intended to be used with `choose-local off`; an explicit
  `read-subvolume` still takes priority. Only data reads (`readv`) use the
  disk-utilization sticky selection; lookup/stat/metadata keep the fallback
  behavior. Sticky state is kept in memory in `afr_inode_ctx_t`.
- Files: `libglusterfs/src/glusterfs/glusterfs.h`,
  `xlators/storage/posix/src/posix-common.c`, `posix.h`,
  `posix-inode-fd-ops.c`, `posix-helpers.c`,
  `xlators/cluster/afr/src/afr-common.c`, `afr.c`, `afr.h`,
  `afr-read-txn.c`, `afr-mem-types.h`,
  `xlators/mgmt/glusterd/src/glusterd-volume-set.c`.

## Development
  The development workflow is documented in [Contributors guide](CONTRIBUTING.md)

## Documentation
  The Gluster documentation can be found at [Gluster Docs](http://docs.gluster.org).

## Deployment
  Quick instructions to build and install can be found in [INSTALL](INSTALL) file.

## Testing

  GlusterFS source contains some functional tests under `tests/` directory. All
  these tests are run against every patch submitted for review. If you want your
  patch to be tested, please add a `.t` test file as part of your patch submission.
  You can also submit a patch to only add a `.t` file for the test case you are
  aware of.

  To run these tests, on your test-machine, just run `./run-tests.sh`. Don't run
  this on a machine where you have 'production' glusterfs is running, as it would
  blindly kill all gluster processes in each runs.

  If you are sending a patch, and want to validate one or few specific tests, then
  run a single test by running the below command.

```
  bash# /bin/bash ${path_to_gluster}/tests/basic/rpc-coverage.t
```

  You can also use `prove` tool if available in your machine, as follows.

```
  bash# prove -vmfe '/bin/bash' ${path_to_gluster}/tests/basic/rpc-coverage.t
```


## Maintainers
  The list of Gluster maintainers is available in [MAINTAINERS](MAINTAINERS) file.

## License
  Gluster is dual licensed under [GPLV2](COPYING-GPLV2) and [LGPLV3+](COPYING-LGPLV3).

  Please visit the [Gluster Home Page](http://www.gluster.org/) to find out more about Gluster.
