This page documents the infrastructure requirements of the OCaml open-source tooling, in an effort to ease [allocation](https://github.com/ocaml/infrastructure/wiki/OCaml-Build-Infrastructure) of the available resources.

## Continuous Integration

- [`docker-base-images`](https://github.com/ocurrent/docker-base-images).
  - OCurrent orchestrator (`toxis`)
  - AMD64 builder (`amd64`)
  - ARM32 builder (`arm32-1`, `arm32-2`)
  - PPC64 builder (`ppc64`)
  - [Nix](https://github.com/NixOS/docker) builder (**TODO**)

- [`ocaml-ci`](https://github.com/ocurrent/ocaml-ci).
  - Production.
    - Web front-end and OCurrent scheduler. (`toxis`, but could/should be a separate, smaller machine)
    - Build fleet (`toxis`, `laodoke`, `phoebe`)
  - Staging. A similar environment to production, but with a smaller build fleet (e.g. web front-end, scheduler, debian build machine). (**TODO**)

- ocaml-cb
  - Currently one dedicated machine that runs both as ocurrent orchestrator and benchmark machine (`autumn`). In the future we have to move the scheduler/web frontend to a separate machine to not interfere with the benchmarks. This machine can be shared.