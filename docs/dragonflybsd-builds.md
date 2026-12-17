# DragonFly source builds

Two pipelines build the DragonFly source repository. Each one runs for every
branch its Jenkins job selects, so master and the current release branch share
the same pipeline.

| Pipeline | Job | What it does |
|---|---|---|
| `jenkins/Jenkinsfile.dragonflybsd` | DragonFlyBSD | buildworld, buildkernel, a package-less nrelease ISO (`make nopkgs quick`), then installworld/installkernel into a scratch DESTDIR. A build check; it publishes nothing. |
| `jenkins/Jenkinsfile.dragonflybsd-complete` | dragonflybsd-complete | world and kernel once, `/usr/obj` shipped through the obj cache on pkgbox64, then in parallel the nrelease ISO/IMG (packages built by dsynth) and a world tarball, uploaded to `releases/`. |

## Branches

Both jobs are Multibranch Pipelines on `dragonfly.git`. The job's name filter
decides which branches are built; the pipeline reads `BRANCH_NAME` and accepts
only `master` or `DragonFly_RELEASE_x_y`. Today both filters are:

```text
master DragonFly_RELEASE_6_6
```

dragonflybsd-complete names its artifacts
`DragonFly-x86_64-<date>-<DEV|REL>-<git describe>`: DEV for master, REL for a
release branch (the short forms `newvers.sh` writes into `vers.txt`). The
`git describe` part comes from the tags: the development tag on master
(`v6.7.0`) and the RC/final tags on the release branch (`v6.6.0rc1`, ...).
Both branches upload to the same `releases/` directory; the names do not
collide.

For a new release, add its `DragonFly_RELEASE_x_y` to both filters and drop the
previous one. The next branch scan creates and builds the new branch's job.

Release branches before 6.6 build the ISO with cdrtools' `mkisofs`, which the
pipelines no longer install (6.6 and master use `makefs(8)`). Adding such a
branch to a filter needs that install back.

## Jenkins setup

For each of the two jobs:

1. **New Item → Multibranch Pipeline.** A job name can only be used once:
   rename the old single-branch job first if the new one should keep its name.
2. **Branch Sources → Git:** project repository
   `git://git.dragonflybsd.org/dragonfly.git`. Behaviours: **Discover
   branches**, and **Filter by name (with wildcards)** with Include
   `master DragonFly_RELEASE_6_6`. Without the filter, every release branch back
   to 1.x gets a job and a build.
3. **Build Configuration → Mode:** `by Remote Jenkins File Plugin`; **Script
   Path** `jenkins/Jenkinsfile.dragonflybsd` (or `...-complete`); **SCM**
   `https://github.com/DragonFlyBSD/cicd.git`, `master`.
4. **Scan Multibranch Pipeline Triggers:** periodically if not otherwise run,
   e.g. every 15 minutes. Without a webhook, a scan that finds a new branch
   head is what starts a build.
5. dragonflybsd-complete uploads with the `RSYNC_PKGBOX64_ASSETS` credential,
   which must be visible to the new job.

The first scan builds every matching branch at once: for dragonflybsd-complete
that is two builds of about four hours each.

The old single-branch jobs (DragonFlyBSD, DragonFlyBSD_RELEASE,
dragonflybsd-complete) keep their build history. Disable them once the
multibranch jobs have built successfully.
