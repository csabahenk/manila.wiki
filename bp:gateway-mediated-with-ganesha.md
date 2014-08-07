# [Gateway mediated networking model with NFS-Ganesha](https://blueprints.launchpad.net/manila/+spec/gateway-mediated-with-ganesha)

```
NFS-Ganesha[1] is a userspace NFSv4 server, with a pluggable architecture with
respect to storage backends. Ganesha would act as a mediator between Manila
tenants and the storage pool, to achieve multitenancy, implementing the gateway
mediated networking model[2].

The work will be piggyback on generic driver infrastructure. We will utilize
the networking model of the generic driver and use service VM-s to host Ganesha
instances.

Therefore the easiest to describe the target in terms of differences from the
generic driver. The basic difference is that instead of kernel nfsd or CIFS we'll
have Ganesha; the others are just the ones implied by this.

Feature-wise it means different backends; any storage backend can be used
that's available for Ganesha in the form of a FSAL[3]. The effort will
prioritize the Gluster FSAL, both as a matter of subjective preference and
for technical reasons, detailed below.

Ganesha uses a textual configuration format. It defines (apart from internal
parameters) the FSALs to be loaded and the resources that are used as backends
and their access policy.

Some part of the config files are static and changable by the administrator;
some parts will be managed by Manila. On getting a "create", "delete",
"access-{allow,deny}" event, we will forward it to a management script running
on the service VM which regenerates the Ganesha config from the static parts
and the given parameters. Ganesha will be able to pick up the changes on the
fly.

The config file syntax is very generic, semantically similar to JSON.
This implies that FSAL-specific config blocks have a great degree of liberty
in terms of the keys they utilize, and they are not shy to use this liberty. So the config
parametrization will be specific to the particular FSALs, and the config manager
script have to provide explicit support for managing the certain FSALs. We will
put in effort to implement Gluster FSAL management properly, and ask interested
parties to provide their own for other FSALs.

[1]: https://github.com/nfs-ganesha/nfs-ganesha/wiki

[2]: Gateway mediated approach, general description:
     https://wiki.openstack.org/wiki/Manila_Networking#Gateway_Mediated

[3]: FSAL is Ganesha's term for a modular driver component, stands for
     "File System Abstraction Layer". Here is the list of current ones:
     https://github.com/nfs-ganesha/nfs-ganesha/wiki/Fsalsupport

[4]: Ganesha config spec: https://github.com/nfs-ganesha/nfs-ganesha/wiki/Configurationfile

Further read:

- Gateway mediated approach with NFS-Ganesha: https://wiki.openstack.org/wiki/Manila_Networking/Gateway_mediated
```
