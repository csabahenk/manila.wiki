INSTALLING AND TESTING MANILA USING DEVSTACK ON A VM
====================================================

Recommended VM requirements
---------------------------

-   4G RAM
-   20G of free disk space

The instructions were tested on a Fedora 19 (f19) VM. However, the
following notes should work with Ubuntu VM as well, but some of the
instructions might not be required by Ubuntu users. So whenever the
notes are suspected to be Fedora specific they'd be stated as being so.

Installing DevStack
-------------------

DevStack repo with Manila integrated. Besides installing other OpenStack
services, pulls and installs Manila from,
[https://github.com/stackforge/manila](https://github.com/stackforge/manila), the current upto-date Manila repo:

    $ git clone git@github.com:bswartz/devstack.git
    $ cd devstack

You might need to make the following changes. The change in
*./lib/manila* is needed if you use F19. Otherwise, the *stack.sh*
script, which installs the OpenStackservices, would install the manila
scripts in */usr/bin*, but later try to execute the manila scripts from
*/usr/local/bin*.

~~~~ {.diff}
diff --git a/lib/manila b/lib/manila
index abd0158..7f75ebc 100644
--- a/lib/manila
+++ b/lib/manila
@@ -48,7 +48,7 @@ MANILA_SERVICE_PROTOCOL=${MANILA_SERVICE_PROTOCOLS
 if [[ -d $MANILA_DIR/bin ]]; then
     MANILA_BIN_DIR=$MANILA_DIR/bin
 else
-    MANILA_BIN_DIR=/usr/local/bin
+    MANILA_BIN_DIR=/usr/bin
 fi
 
 SHARE_GROUP=${SHARE_GROUPtack-shares}
@@ -456,4 +456,4 @@ function stop_manila() {
 }
~~~~

The changes in localrc:

-   The change in password of Rabbit service to 'guest' is needed if you
    use F19.
-   Extra variables can be set for logging the screens of the OpenStack
    services running. This is useful especially because the default
    screens have a very limited scrollback buffer.
-   The size of the backing file for a Manila-LVM share can be reduced
    from 8G to 2G.

~~~~ {.diff}
diff --git a/localrc b/localrc
index 05ea5cd..0391370 100644
--- a/localrc
+++ b/localrc
@@ -1,8 +1,21 @@
-DATABASE_PASSWORD=rengen
-RABBIT_PASSWORD=rengen
-SERVICE_TOKEN=rengen
-SERVICE_PASSWORD=rengen
-ADMIN_PASSWORD=rengen
+# Misc
+ADMIN_PASSWORD=password
+MYSQL_PASSWORD=password
+RABBIT_PASSWORD=guest
+SERVICE_PASSWORD=password
+SERVICE_TOKEN=tokentoken
+
+# Enable Logging
+LOGFILE=/opt/stack/logs/stack.sh.log
+VERBOSE=True
+LOG_COLOR=True
+SCREEN_LOGDIR=/opt/stack/logs
 
 # WARNING! This localrc file can be used with the customized version o
 # DevStack https://github.com/MirantisNetApp/devstack/tree/re-nas
@@ -66,7 +79,7 @@ MANILA_SERVICE_PORT_INT=18776
 
 VOLUME_BACKING_FILE_SIZE=${VOLUME_BACKING_FILE_SIZE:-1048M}
 
-SHARE_BACKING_FILE_SIZE=${SHARE_BACKING_FILE_SIZE:-8400M}
+SHARE_BACKING_FILE_SIZE=${SHARE_BACKING_FILE_SIZE:-2048M}
 MANILA_SECURE_DELETE=$CINDER_SECURE_DELETE
~~~~

Run *stack.sh*. Note that this script disables SELINUX.

    $ ./stack.sh

Launching a Guest instance using Nova
-------------------------------------

You'd need Nova guests to test if the Manila shares are accessible. And
it makes sense that you use a light weight image (CirrOS) to launch an
instance. One such lightweight image with nfs kernel support, nfs-utils,
rpcbind and strace was put together by [Csaba Henk](https://launchpad.net/~chenk):
[https://mega.co.nz/\#!B91VUA6Z!eNB2BSW4p1o8lRqaPeaIek4g\_J1LJL\_SY2OymVnurlc](https://mega.co.nz/\#!B91VUA6Z!eNB2BSW4p1o8lRqaPeaIek4g\_J1LJL\_SY2OymVnurlc)

Create a glance-image using the image downloaded from the above link:

    $ glance image-create --name="Cirros 0.3.1" --disk-format=qcow2 \
     --container-format bare < cirros-git-disk.qcow2

List the glance images, and check if available:

    $ glance image-list

Add a keypair list:

    $ nova keypair-add --pub_key ~/.ssh/id_rsa.pub mykey

Set network rules to allow ssh and ping access to the guest VM:

    $ nova secgroup-add-rule default tcp 22 22 0.0.0.0/0
    $ nova secgroup-add-rule default icmp -1 -1 0.0.0.0/0

Boot a nova instance. Please use the image-id of the downloaded image
from glance image-list:

    $ nova boot --flavor m1.tiny --image 00aa37a3-0bec-4140-bbf1-617fc3b3da63 \
      --key_name mykey --security_group default myvm0

Check the status of the guest instance:

    $ nova list

Check by ssh-ing to the VM. Password of the guest VM's cirros is
`cubswin:)`:

    $ ssh cirros@<the ip of the vm, usually a private IP, unless setup>

Inside the guest vm. If you need to be root:

    $ sudo -s
    $ id

Creating a Manila LVM NFS share
-------------------------------

Currently Manila doesn't support multi-tenancy (the code to do so is
under review as of today), and the networking model is the simple
FlatNetwork model. For more info, see

-   [https://wiki.openstack.org/wiki/Shares\_Service](https://wiki.openstack.org/wiki/Shares\_Service)
-   [https://wiki.openstack.org/wiki/Manila\_Networking](https://wiki.openstack.org/wiki/Manila\_Networking)

Check if the Manila share driver and it's helpers are as follows, else
set them:

    $ cat /etc/manila/manila.conf | grep share_driver
    share_driver = manila.share.drivers.lvm.LVMShareDriver
    $ cat /etc/manila/manila.conf | grep share_lvm_helpers
    share_lvm_helpers = CIFS=manila.share.drivers.lvm.CIFSHelper,NFS=manila.share.drivers.lvm.NFSHelper

Creating a 1G LVM Manila NFS share by carving 1G logical volume from a
volume group, which is by default stack-shares:

    $ manila create --name myshare0 NFS 1

Check if the share is available:

    $ manila list

Allow the share to be accessed by the running instance:

    $ manila allow-access <share-id> ip <instance-id>

You should now be able to ssh into your guest VM, and check for the NFS
share:

    $ showmount -e

If all's well, you can mount the NFS share on your guest.
