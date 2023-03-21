# Q1 2022

**Retired** any new work requests to be raised as [issues](https://github.com/ocaml/infrastructure/issues).

## deploy v3.ocaml.org:

- [x] github ocaml/ocaml.org repo renamed to ocaml/v2.ocaml.org/. (@avsm) 
- [x] github ocaml/v3.ocaml.org-server repo renamed to ocaml/ocaml.org (@avsm) 
- [x] github archive ocaml/v3.ocaml.org is archived and renamed to ocaml/v3.ocaml.org-rescript (@avsm) 
- [x] create deploy.ci.ocaml.org and deploy itself (@mtelvers, @tmcgilchrist)
- [x] deploy v2.ocaml.org using deploy.ci.ocaml.org to https://v2.ocaml.org/ (@mtelvers, @tmcgilchrist)
- [x] docs-data.ocaml.org deployed with https://deploy.ci.ocaml.org (@mtelvers, @tmcgilchrist)
- [x] Add all hosts to ansible configuration (including opam-3, v2.ocaml.org, deploy.ci.ocaml.org) (@mtelvers, @tmcgilchrist)
- [X] Check v2.ocaml.org links and redirects work (@tmattio)
- [X] check redirects work and deployment succeeds (@tmattio)
- [x] ocaml.org points to v3.ocaml.org. New site is live! (@avsm)
- [X] Document the how and where of the new infrastructure. (@tmcgilchrist)

## Migrate opam.ocaml.org:
- [X] opam-3.ocaml.org rebuilds via deploy.ci.ocaml.org (@tmcgilchrist)
- [x] trigger rebuilds via ocurrent watching ocaml/opam-repository (@tmcgilchrist) https://github.com/ocurrent/ocurrent-deployer/pull/107
- [x] test generated images via opam init pointing to opam-3.ocaml.org
- [x] cut over opam.ocaml.org DNS to point to opam-3.ocaml.org and test that live site serves package archives.
- [X] move images.ci.ocaml.org deployment from ci3.ocamllabs.io to deploy.ci.ocaml.org
- [X] provide deploy.ci.ocaml.org notifications to slack / matrix 
- [ ] Migrate ocaml.org images into official ocaml ops account.
- [X] Setup new deployer pipeline for ocaml-opam/opam2web deployments
- [X] Setup staging version of opam.ocaml.org. (@mtelvers)
- [X] trigger rebuilds via ocurrent watching ocaml/platform-blog (@tmcgilchrist) https://github.com/ocurrent/ocurrent-deployer/pull/107

## Docs bulk building:
Moved to issues on https://github.com/ocurrent/ocaml-docs-ci/issues
- [X] remove docs-dream.ocaml.org from DNS.
- [X] docs-staging: move away from caelum.
- [X] docs-ci: plan for moving from eumache.cl.cam.ac.uk to building on ocurrent cluster
- [X] move status.ci3.ocamllabs.io to status.ci.ocaml.org

## Future ocaml.org infrastructure maintenance:
- [X] Migrate docker base images to deploy.ci.ocaml.org server (@tmcgilchrist)
- [X] watch.ocaml.org needs some deployment help
- [X] ~~add status.ocaml.org for monitoring~~ Moved to https://github.com/ocaml/infrastructure/issues/31
- [ ] remove forge.ocaml dns entries (@avsm)
- [ ] decommission oauth.ocaml.org (@avsm)
- [ ] decommission opam-0.ocaml.org (@avsm)
- [X] ~~inbox.ocaml.org needs to be migrated from rackspace~~ Moved to https://github.com/ocaml/infrastructure/issues/15
- [ ] ~~move staging.ocaml.org to work with v3.ocaml.org~~ (@tmgilchrist)
- [ ] discord bot on discord.ocaml.org
- [ ] figure out what www2.ocaml.org is pointing to (@avsm)
- [ ] remove planet.ocaml.org dns (@avsm)
- [ ] remove tools.ocaml.org DNS (@avsm)
- [ ] remove preview.ocaml.org VM from rackspace and remove DNS (@avsm)
- [ ] Provide publicly available contact details for infrastructure e.g Is infrastructure@lists.ocaml.org still relevant?
