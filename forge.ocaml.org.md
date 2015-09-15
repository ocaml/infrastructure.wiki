*URL: <http://forge.ocaml.org>*  
*Maintainers: Sylvain Le Gall*

Includes a number of other subdomains, e.g. `forge-ssh` and `forge-serv1`.

Replacement for forge.ocamlcore.org.

Migration of services from the old forge to the new one is in progress.

[OCaml Forge](http://forge.ocaml.org) is a free service to OCaml developers of open-source libraries, offering easy access to source control management, mailing lists and bug tracking infrastructure.

## Machines

### Current Hosting (physical)

It is currently hosted on two physical machines hosted by Sylvain Le Gall.  They are in some danger of crashing imminently, and so are being migrated to Rackspace Cloud.

### Rackspace Cloud

#### forge-serv1.ocaml.org

*Setup:* Runs Debian 7 (Wheezy), 4096 MB RAM, 160 GB Disk, Chicago zone.

Is on the `forge-private` VLAN at 192.168.3.2.

*Access:* Sylvain Le Gall and Anil Madhavapeddy.

*Backups:* todo

*Customisation*:  Rackspace [guest agent](http://www.rackspace.com/knowledge_center/article/install-the-cloud-monitoring-agent) installed.

#### forge-ssh.ocaml.org

*Setup:* Runs Debian 7 (Wheezy), 512 MB RAM, 20 GB Disk, Chicago zone.

Is on the `forge-private` VLAN at 192.168.3.1.

*Access:* Sylvain Le Gall and Anil Madhavapeddy.

*Backups:* todo

*Customisation*:  Rackspace [guest agent](http://www.rackspace.com/knowledge_center/article/install-the-cloud-monitoring-agent) installed.