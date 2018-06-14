*This page is work in progress, by @avsm*

Have you submitted a new opam package after testing it on your desktop, and
then wondered if it builds on OpenSUSE or CentOS, or on an ARM or PowerPC
architecture, or against a different version of the OCaml compiler, or if older
version continue to work?  But you don't have the resources to check all these
interactions manually, especially as the opam package database now contains
thousands of revisions of OCaml source code.  The `opam ci` plugin comes to the
rescue!

`opam-ci` provides an interface to the opam2 continuous integration cluster,
which regularly rebuilds the full package repository across a variety of OCaml
compiler versions, operating system distributions and CPU architectures. These
builds are done regularly in remote infrastructure and the results are pushed
to a [metadata repository](https://github.com/ocaml/obi-logs) where they are
fetched by a CLI client to let you query the status of your packages.

- `opam ci status` shows a dashboard of the build results across this matrix.
  Packages can be filtered by maintainer substrings or tag names in the opam
  package description, so you see only those relevant to you.

- `opam ci logs` will show you the build errors so you can fix them. It also
  generates a Dockerfile of the precise build to reproduce the environment
  locally for you.

To get started, try these commands with the maintainer argument replaced with
your own information or tags:

```
# show all the failing MirageOS packages
opam ci status -m org:mirage | less -R
# show all the packages maintained by anil@recoil.org
opam ci status -m anil@recoil.org --filter=all | less -R
# show all the packages failing on the latest RC of the OCaml compiler
opam ci status --filter=variants:rc | less -R
# display all failure logs for the mirage-xen package
opam ci logs mirage-xen
```

See below for more detailed use cases.

## Uses

### Check your own package builds

See all failing builds by specifying the maintainer:

    opam ci status -m anil@recoil.org | less -R

See all builds, including successes:

    opam ci status -m anil@recoil.org -f all | less -R

### Check on a project's libraries

You can specify additional `-m` fields, which match based on the `maintainer:` or
`tags:` field in the opam metadata.  For example, the [MirageOS](https://mirage.io)
uses `org:mirage` in its tags to group libraries:

    opam ci status -m org:mirage | less -R

### Package you have forgotten about

Sometimes you constrain a package due to an incompatibility with a newer
version of OCaml, but then forget to release a new version.

You can query for "lagging" packages whose latest version is incompatible with
the latest release of OCaml due to constraints:

    opam ci status -f lagging | less -R

### Fix specific issues around OCaml features

Newer releases of OCaml come with some backwards incompatible changes.  You can
find packages with some of those particular problems.

#### Migration to safe-string

OCaml shifted from mutable to immutable strings by default in OCaml 4.06,
but there is a variant of the compiler with the old behaviour.  You can
list packages which break with the new immutable default, but that work
with the older setting.

    opam ci status -f variants:ss | less -R

#### Flambda inliner compilation

There is an experimental inliner available with the `flambda` configure
time variant of the compiler. A few packages fail to compile with the
new option, so you can list those explicitly to determine what's wrong:

    opam ci status -f variants:fl | less -R

#### Testing on trunk / release candidate OCaml

When there are release candidates for OCaml, it is helpful to test packages
on those pre-release versions. You can find packages that compile successfully
on a stable release but fail on the bleeding edge compiler:

    opam ci status -f variants:rc | less -R

Note that this shows actual build failures.  You can use the "lagging" filter to
find packages that have been constrained to prevent them from being compiled
on the latest version entirely, which is useful to figure out what needs porting.

    opam ci status -f lagging | less -R

### Community service

You can find all unmaintained packages that might seem some assistance since
their maintainer fields are blank:

    opam ci status -f orphaned | less -R

## Fixing issues

Once you have identified a package that is failing, you can inspect
the build logs to figure out how to fix the issue.

Firstly, use `opam ci logs` to find out what's wrong.  For example, I might
run this on the `xen-gnt-unix` package.

```
$ opam ci logs xen-gnt-unix
xen-gnt-unix: multiple build failures found with different configuration parameters.
Please refine the command to select exactly one of the following:
  opam-ci logs xen-gnt-unix.3.0.0 --compiler=4.06 --arch=amd64 --distro=ubuntu-18.04
  opam-ci logs xen-gnt-unix.3.0.0 --compiler=4.06 --arch=amd64 --distro=fedora-28
  opam-ci logs xen-gnt-unix.3.0.0 --compiler=4.06 --arch=amd64 --distro=debian-9
  opam-ci logs xen-gnt-unix.3.0.0 --compiler=4.06+flambda --arch=amd64 --distro=debian-9
  opam-ci logs xen-gnt-unix.3.0.0 --compiler=4.06+default-unsafe-string --arch=amd64 --distro=debian-9
  opam-ci logs xen-gnt-unix.3.0.0 --compiler=4.05 --arch=amd64 --distro=debian-9
  opam-ci logs xen-gnt-unix.3.0.0 --compiler=4.04 --arch=amd64 --distro=debian-9
  opam-ci logs xen-gnt-unix.3.0.0 --compiler=4.06 --arch=amd64 --distro=alpine-3.7
  opam-ci logs xen-gnt-unix.3.0.0 --compiler=4.06 --arch=ppc64le --distro=debian-9
  opam-ci logs xen-gnt-unix.3.0.0 --compiler=4.06 --arch=arm64 --distro=debian-9
  opam-ci logs xen-gnt-unix.3.0.0 --compiler=4.06 --arch=amd64 --distro=opensuse-42.3
  opam-ci logs xen-gnt-unix.3.0.1 --compiler=4.06 --arch=ppc64le --distro=debian-9
  opam-ci logs xen-gnt-unix.3.0.1 --compiler=4.06 --arch=amd64 --distro=opensuse-42.3
```

In this case, there were several build failures for different build time compilation modes.
TODO

