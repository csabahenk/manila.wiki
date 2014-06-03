We use the term *Manila/Ganesha* to refer to the setup when Manila is
being ran with NFS-Ganesha backend. Technically it will be implemented
as a [share
driver](https://github.com/stackforge/manila/blob/3e7de888/manila/share/driver.py#L88),
although it's a more ambitious plugin with intent to facilitate [network
mediation](https://wiki.openstack.org/wiki/Manila_Networking) and
multitenancy.

Basic operation logic
=====================

NFS-Ganesha config has two parts:

-   site-wide configuration (FSAL-s to be loaded, logging, etc.)
-   list of exports, the `EXPORT {...}` clauses.

Manila/Ganesha expects the following to be specified:

-   location of the NFS-Ganesha binary;
-   a partial configuration file to be given for NFS-Ganesha that
    includes the site-wide settings.
-   (??? service user to run NFS-Ganesha -- is that possible?)

Invocation and process management of the NFS-Ganesha service will be
taken care of by Manila (it's not hard to do and thus we can be agnostic
wrt. NFS-Ganesha's system integration which is not yet mature as of
writing this). We can also perform basic sanity checks like availability
of the nfs port (2049).

Basic Manila instrumentation
----------------------------

We map Manila's share setup to NFS-Ganesha `EXPORT` stanzas, and
generate an NFS-Ganesha config file from the given site-wide NFS-Ganesha
config and the `EXPORT` stanzas and invoke NFS-Ganesha with this
configuration.

Besides the `EXPORT`-s corresponding to shares we maintain an internal
full export, accessible only to the hypervisor. We also maintain an
internal mount of it. This can be stable during operation, ie. have to
ensure that this mount exists upon Manila initialization, and later on
we can just use it as needed, as nfs mounts survive nfs server restarts
(just have to take care to call into it only when NFS-Ganesha is
running). *(XXX NFSv4 is not stateless, does that have an impact on
this?)*

The `ShareDriver` implementation
================================

-   `create_share`, `delete_share`:
    -   `mkdir`, resp. `rm -rf` on the internal mount

-   `allow_access`, `deny_access`:
    -   stop NFS-Ganesha
    -   recalculate `EXPORT` stanzas according to new share settings
    -   regenerate NFS-Ganesha config
    -   start NFS-Ganesha


