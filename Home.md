OCaml.org has a number of machine resources available to it, and quite varied infrastructure to serve the source code mirrors, web pages, package management, and other features.  This wiki exists to codify them so that we know who's in charge of security updates, backups, and other day-to-day maintenance of such things.  The governance of the domain name is described at <http://ocaml.org/governance.html>.  Read more about the [[Principles for the OCaml.org infrastructure]] to see how we select providers.

We would like to thank [Rackspace Cloud](http://rackspace.com/cloud) for generously hosting the VMs here as part of their open-source developer relations program.

If you have any questions about this, please either contact the public [infrastructure@lists.ocaml.org](http://lists.ocaml.org/listinfo/infrastructure) mailing list, or [Anil Madhavapeddy](mailto:anil@recoil.org) if your enquiry is private or is regarding a security issue.

# GitHub Organisations

The primary source of code that drives the infrastructure is the [ocaml](https://github.com/ocaml) organisation on GitHub. You can find more information about the individual code repositories in [[OCaml-Project-Repositories]].

The team tracks ongoing work via [[Infrastructure-Change-Tracking]].

# Running Projects

## [[www.ocaml.org]]

### [[v3.ocaml.org]]

## [[opam.ocaml.org]]

## [[lists.ocaml.org]]

## [[planet.ocaml.org]]

## [[forge.ocaml.org]]

## [[tools.ocaml.org]]

## [[discord.ocaml.org]]

## [[deploy.ci.ocaml.org]]

# Proposed Projects

## [[OCamlot]]

## [[Git source mirroring]]

# Deprecated Projects

A list of [[deprecated projects]] is kept until the records and resources are freed.

# How to Request Resources

If you'd like to request resources for a project, please mail the [infrastructure@lists.ocaml.org](http://lists.ocaml.org/listinfo/infrastructure) and have a chat about what you'd like.  It's generally quite easy to provision a VM for a short period of time, but longer running projects should specify who's in charge, and what the plan is to wind them down in case that person disappears.

When you email the list, try and cover the following points (but please be brief).

- The aims and purpose of the Project (inc name of the sub-domain required)
- Specific resources required and for how long (e.g VMs)
- Any impact on or relation to existing Projects (listed above)
- Information on the initial maintainers
- Details of proposed licensing arrangements for code/content
