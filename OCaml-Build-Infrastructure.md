*This page is work in progress, by @avsm*

There is a hosted machine cluster operated by OCaml Labs that runs regular health checks against the opam package repository, and also runs 'cron' jobs to keep the operational side of things running.

Users can access this information through a variety of mechanisms:

- the [opam-ci](#opam-ci) tool

## Opam CI

Have you submitted a new opam package after testing it on your desktop, and then wondered if it builds on OpenSUSE or CentOS, or on an ARM or PowerPC architecture, or against a different version of the OCaml compiler, or if older version continue to work?  But you don't have the resources to check all these interactions manually, especially as the opam package database now contains thousands of revisions of OCaml source code.  The `opam ci` plugin comes to the rescue!

`opam-ci` provides an interface to the opam2 continuous integration cluster, which regularly rebuilds the full package repository across a variety of OCaml compiler versions, operating system distributions and CPU architectures. These builds are done regularly in remote infrastructure and the results are pushed to a [metadata repository](https://github.com/ocaml/obi-logs) where they are fetched by a CLI client to let you query the status of your packages.

- `opam ci status` shows a dashboard of the build results across this matrix. Packages can be filtered by maintainer substrings or tag names in the opam package description, so you see only those relevant to you.

- `opam ci logs` will show you the build errors so you can fix them. It also generates a Dockerfile of the precise build to reproduce the environment locally for you.

To get started, try these commands with the maintainer argument replaced with your own information or tags:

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
See the `--help` pages for the subcommands below for more detailed information.

## Available Machines

- Rackspace:
 - TODO amd64
- Packet.net:
 - TODO arm64
 - TODO amd64
- Cambridge Computer Laboratory:
 - TODO ppc64
 - TODO amd64