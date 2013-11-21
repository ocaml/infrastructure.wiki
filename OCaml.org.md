OCaml.org website

## Machines

### Rackspace Cloud

#### preview.ocaml.org

This machine hosts the future ocaml.org website.

*Setup:* Runs Debian 7 (Wheezy), 2GB RAM, 80 GB Disk, UTC.
  + `aptitude install lighttpd` (serving static files from `/var/www/`)
  + `aptitude install screen`
  + `aptitude install ocaml` (it's version 3.12.0)
  + `adduser buildpreview` user builds the website from the [master](https://github.com/ocaml/ocaml.org/tree/master)  (it used to build from the `redesign` branch)
  + <s>opam using `add-apt-repository ppa:avsm/ppa; apt-get update; apt-get install opam`</s>
  + [opam 1.1.0-RC2](https://github.com/ocaml/opam/archive/1.1.0-RC2.tar.gz) installed with `--prefix /alien` (`/alien` is owned by `buildpreview`)
  + `opam install mpp omd ocamlnet xmlm ocamlrss` (as `buildpreview` on the system switch)
  + `aptitude install git`
  + `chown -R www-data:www-data /var/www`
  + `chmod -R g+ws /var/www`
  + `addgroup buildpreview www-data` (so that `buildpreview` can write in `/var/www`)
  + `aptitude install ntpdate` (+ cronjob to sync the clock every hour)
  + `aptitude install emacs` (for convenience)
  + `aptitude install curl` (required)
  + `cd /bin && ln -sf bash sh` (it's currently required by mpp that the shell is not too old-fashioned, more precisely, `dash` doesn't work with MPP)
  + `/home/buildpreview/build_ocaml.org.bash` builds the preview website from https://github.com/ocaml/ocaml.org.git and puts it into `/var/www`: a cron-entry launches this job every hour, in case there's already a process that does the job, it exits. This makes the job robust to reboots and to taking-almost-forever-jobs.
  + `aptitude install libssl-dev` (required)
  +  opam packages: ocamlfind ocamlrss ssl mpp ocamlnet omd xmlm

*Access:* Ashish Agarwal and Anil Madhavapeddy and Philippe Wang and Amir Chaudhry and Christophe Troestler.

*Backups:* todo