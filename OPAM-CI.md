Have you submitted a new opam package after testing it on your desktop, and
then wondered if it builds on OpenSUSE or CentOS, or on an ARM or PowerPC
architecture, or against a different version of the OCaml compiler, or if older
version continues to work after a few years of being publishes?  But you don't
have the resources to check all these interactions manually, especially as the
opam package database now contains thousands of revisions of OCaml source code.
The `opam ci` plugin comes to the rescue!  The remainder of this page describes
its [uses](#uses), how to [triage
issues](#identifying-issues) and then [fix them](#fixing-issues).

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

The status view shows a panel of icons that represent different
combinations of ways to build opam packages. From left to right, these
are:

- *Compiler:* The circled numbers represent OCaml compiler versions (a circled 6 is OCaml 4.06, a circled 7 is 4.07, and so on).
- *Distro*: The square letters indicate different OS distributions. D is Debian, F is Fedora, A is Alpine, U is Ubuntu and S is OpenSUSE.
- *CPU Architecture*: The small circled letters represent different CPU architectures. x represents x86_64, a is arm64 and p is PowerPC64LE.

Some compiler variants are also tested to track down specific problems, shown by the icons to the far right of the display. (see [below](#fix-specific-issues-around-ocaml-features) for more information on these).

- *safe-string*: The ss icon is for 'safe-string' failures, which would happen in OCaml 4.06 due to the switch to immutable strings.
- *flambda*: The fl icon is for packages that fail to compile with the flambda variant of the compiler.
- *release-candidate*: The flag icon is for packages that fail to compile with the latest release candidate of OCaml; this is useful to figure out how much of the ecosystem works with a soon-to-be-released compiler.

The colours indicate the result of the build: white indicates the package was not built due to constraints, green is a successful build, yellow indicates the build was skipped due to a dependency failure, red is a direct build failure of that package, and magenta and blue indicate package metadata errors such as a failure of the solver to find a solution or the package sources being unavailable. *(note: colors are currently mandatory but this [needs to be improved](https://github.com/ocaml/obi/issues/6))*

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

## Identifying issues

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

If just one failure is found, then the build logs are shown for that failure.
If there is more than one failure, the output will give you a more precise
command line to enter to select just one of the failures, as shown above.

Just pick the first one, and the output shows us the abbreviated failure log,
and some metadata such as which git revision of the [opam-repository](https://github.com/ocaml/opam-repository)
the package was built against.

    opam-ci logs xen-gnt-unix.3.0.0 --compiler=4.06 --arch=amd64 --distro=ubuntu-18.04
    ====> xen-gnt-unix.3.0.0 4.06 Ubuntu 18.04 amd64 (exit code 31) (opam-repository 8425e617):
    <snip>
    ### output ###
    # File "/home/opam/.opam/4.06/lib/io-page/META", line 1, characters 0-0:
    # Error: Library "io-page-unix" not found.
    # -> required by library "io-page.unix" in /home/opam/.opam/4.06/lib/io-page
    # Hint: try: jbuilder external-lib-deps --missing -p xen-gnt-unix @install

This then lets you hopefully see a path to fixing the issue.

### Fixing issues

The problems you find can range from a few root causes.

#### Incorrect opam package constraints

TODO
