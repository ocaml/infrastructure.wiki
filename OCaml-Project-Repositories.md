This is a list of significant repositories held under the [ocaml/](https://github/ocaml/) organisation.  _Maintainers:_ please keep this list up-to-date if you create a new repository or deprecate an existing one.

## Compiler and Tools

These are the core OCaml compiler and tools. Some components formerly in the mainline compiler distribution have been broken out into separate repositories in recent releases.

* [/ocaml](https://github.com/ocaml/ocaml): The core OCaml system: Compilers, runtime system and base libraries
* [/ocamlbuild](https://github.com/ocaml/ocamlbuild): Generic build tool
* [/ocaml-manual](https://github.com/ocaml/ocaml-manual): Mirror of the OCaml manual 
* [/camlp4](https://github.com/ocaml/camlp4): Camlp4: Extensible parsers
* [/tuareg](https://github.com/ocaml/tuareg): Emacs OCaml mode
* [/zarith](https://github.com/ocaml/zarith): implements arithmetic and logical operations over arbitrary-precision integers and rational numbers
* [/num](https://github.com/ocaml/num): legacy Num library for arbitrary-precision integer and rational arithmetic
* [/dbm](https://github.com/ocaml/dbm): legacy CamlDBM library for accessing NDBM/GDBM database files
* [/merlin](https://github.com/ocaml/merlin): IDE services for OCaml code

## OPAM Package Manager

[OPAM](https://opam.ocaml.org) is a source-based package manager for OCaml. It supports multiple simultaneous compiler installations, flexible package constraints, and a Git-friendly development workflow.

* [/opam](https://github.com/ocaml/opam): OPAM: Source-based package manager for OCaml
* [/opam-depext](https://github.com/ocaml/opam-depext): OPAM depext plugin
* [/opam-publish](https://github.com/ocaml/opam-publish): OPAM package publishing plugin
* [/opam-file-format](https://github.com/ocaml/opam-file-format): Parser and printer for OPAM file syntax
* [/opam-rt](https://github.com/ocaml/opam-rt): Regression testing framework for OPAM
* [/opam2web](https://github.com/ocaml/opam2web): A tool to generate websites from OPAM repositories

## OCaml.org website and Infrastructure  
* [/ocaml.org](https://github.com/ocaml/ocaml.org): Implementation of the [ocaml.org](http://ocaml.org/) website   
* [/ocaml.org-media](https://github.com/ocaml/ocaml.org-media): Media files not included in [ocaml.org](https://github.com/ocaml/ocaml.org)  
* [/ocaml.org-infratest](https://github.com/ocaml/ocaml.org-infratest): Tests for [ocaml.org](http://ocaml.org/) websites and services
* [/ocaml-logo](https://github.com/ocaml/ocaml-logo): Official logo for OCaml
* [/ocaml.org-scripts](https://github.com/ocaml/ocaml.org-scripts): Scripts for the ocaml.org infrastructure machines
* [/platform-blog](https://github.com/ocaml/platform-blog): OPAM blog
* [/precheck](https://github.com/ocaml/precheck): Send large patches to CI before they are pushed to the main repository

# Containers and Continuous Integration

These are a combination of [Docker](http://docker.com) containers (published and built regularly on the [Docker Hub](https://github.com/r/ocaml/opam)), as well as Continuous Integration for services such as [Travis](http://travis.com) or [Appveyor](http://appveyor.com).

* [/opam-dockerfiles](https://github.com/ocaml/opam-dockerfiles): Docker-based builds of OPAM
* [/ocaml-dockerfiles](https://github.com/ocaml/ocaml-dockerfiles): Docker-based builds of OCaml
* [/opam-bulk-logs](https://github.com/ocaml/opam-bulk-logs): Logs of daily OPAM bulk package builds
* [/ocaml-ci-scripts](https://github.com/ocaml/ocaml-ci-scripts): Skeletons for CI scripts
* [/opam-archive-dockerfiles](https://github.com/ocaml/opam-archive-dockerfiles): Docker files for the OPAM package mirror archive
* [/opam-dev-dockerfiles](https://github.com/ocaml/opam-dev-dockerfiles): Docker files for the development version of OPAM

## Community Libraries
* [/oasis](https://github.com/ocaml/oasis): Tooling for building OCaml libraries and applications
* [/oasis2opam](https://github.com/ocaml/oasis2opam): Convert OASIS metadata into OPAM package descriptions
* [/oasis2debian](https://github.com/ocaml/oasis2debian): Translate _oasis file into a debian/ directory
* [/oasis-db](https://github.com/ocaml/oasis-db): Database of OCaml packages using OASIS
* [/oasis-website](https://github.com/ocaml/oasis-website): Website for [OASIS](http://oasis.forge.ocamlcore.org)
* [/omd](https://github.com/ocaml/omd): Pure OCaml extensible markdown library
* [/ocaml-re](https://github.com/ocaml/ocaml-re): Pure OCaml regular expressions

## Uncategorised
* [/uchar](https://github.com/ocaml/uchar): Uchar compatibility library
* [/ocamlunix](https://github.com/ocaml/ocamlunix): Unix system programming in OCaml
* [/platform-dev](https://github.com/ocaml/platform-dev): Development versions of Platform tools
* [/0install-tools](https://github.com/ocaml/0install-tools): Tools for distributing OCaml via 0install
* [/oloop](https://github.com/ocaml/oloop): Library to interact with toploops for educational material
* [/MPP-language-blender](https://github.com/ocaml/MPP-language-blender): Metaprocessor that blends programming languages
