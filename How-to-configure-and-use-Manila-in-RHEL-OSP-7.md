-  [Install, Configure, Use Manila with RHGS backend in RHEL OSP 7](#install-configure-use-manila-with-rhgs-backend-in-rhel-osp-7)
    -  [1\. Install OpenStack](#1-install-openstack)
        -  [1.1 Enable OpenStack repositories](#11-enable-openstack-repositories)
        -  [1.2 Stop/Disable NetworkManager; Start/Enable network](#12-stopdisable-networkmanager-startenable-network)
        -  [1.3 Install and Run Packstack to deploy OpenStack](#13-install-and-run-packstack-to-deploy-openstack)
    -  [2\. Configure Networking](#2-configure-networking)
    -  [3\. Create a Nova VM with floating IP](#3-create-a-nova-vm-with-floating-ip)
        -  [3.1 Create a Nova VM](#31-create-a-nova-vm)
        -  [3.2 Associate VM with a floating IP](#32-associate-vm-with-a-floating-ip)
    -  [4\. Configure RHGS 3.1 clusters to use as Manila backend](#4-configure-rhgs-31-clusters-to-use-as-manila-backend)
        -  [4.1 Setup TLS related files and identities on the Manila backend](#41-setup-tls-related-files-and-identities-on-the-manila-backend)
        -  [4.2 Create GlusterFS volumes for Manila to use](#42-create-glusterfs-volumes-for-manila-to-use)
    -  [5\. Configure Manila to use gluster\_native driver](#5-configure-manila-to-use-gluster_native-driver)
        -  [5.1 Setting up **manila.conf**](#51-setting-up-manilaconf)
        -  [5.2 Install GlusterFS client packages in Manila host](#52-install-glusterfs-client-packages-in-manila-host)
        -  [5.3 Set up passwordless ssh login from Manila host to the storage
backend](#53-set-up-passwordless-ssh-login-from-manila-host-to-the-storage-backend)
    -  [6\. Configure Nova VM to be Manila client](#6-configure-nova-vm-to-be-manila-client)
    -  [7\. Use Manila with **gluster\_native** driver](#7-use-manila-with-gluster_native-driver)
    -  [8\. Known issues](#8-known-issues)

----------------------------------------------------------------------------------------------------------------

# Install, Configure, Use Manila with RHGS backend in RHEL OSP 7

Following are the steps required to install, configure, and use Manila with RHGS 3.1 as the storage backend for the Manila shares. The OpenStack setup is an all-in-one Packstack deployment.


### 1. Install OpenStack

The installation process includes the following steps:

  * Enable the correct software repositories using Red Hat Subscription Management.

  * Turn off NetworkManager.

  * Run PackStack.



#### 1.1 Enable OpenStack repositories

If you have not done so already, register for Red Hat Subscription  Management (requires your subscription user name and password):

        #  subscription-manager register    
        #  subscription-manager subscribe --auto 

Clear all repositories:

        # subscription-manager repos --disable=*  

Enable the RHEL repositories:

        # subscription-manager repos --enable=rhel-7-server-rpms 

Dreate a repository for RHELOSP - create a file named RH7-RHOS-7.0.repo under /etc/yum.repos.d/ and add the links to latest repository

      [RH7-RHOS-7.0]
      name=RH7-RHOS-7.0
      baseurl=http://download.lab.bos.redhat.com/rel-eng/OpenStack/7.0-RHEL-7-Beta/2015-06-26.1/RH7-RHOS-7.0/$basearch/os
      gpgcheck=0
      enabled=1

      [RH7-RHOS-7.0-debug]
      name=RH7-RHOS-7.0 Debuginfo
      baseurl=http://download.lab.bos.redhat.com/rel-eng/OpenStack/7.0-RHEL-7-Beta/2015-06-26.1/RH7-RHOS-7.0/$basearch/debuginfo
      gpgcheck=0
      enabled=0

      [RH7-RHOS-7.0-sources]
      name=RH7-RHOS-7.0 Sources
      baseurl=http://download.lab.bos.redhat.com/rel-eng/OpenStack/7.0-RHEL-7-Beta/2015-06-26.1/RH7-RHOS-7.0/source
      gpgcheck=0
      enabled=0

Install utility packages

      # yum install -y yum-utils

Update

      #  yum update -y  


#### 1.2 Stop/Disable NetworkManager; Start/Enable network 

OpenStack networking currently does not work with **NetworkManager** service. So stop and disable it. 

    #  systemctl disable NetworkManager 
    #  systemctl stop NetworkManager

Start and enable **network** service.
     
    # systemctl start network
    # systemctl enable network


#### 1.3 Install and Run Packstack to deploy OpenStack

Install the Packstack package:

    #  yum install -y openstack-packstack

Generate answer.txt file.

    # packstack --gen-answer-file=answer.txt

Modify the 'answer.txt' file to install and partially configure Manila. Look for 'CONFIG_MANILA_INSTALL' configuration option and change it to 'y'. Save and exit.

  >  # Specify 'y' to install OpenStack Shared File System (manila). ['y',
  >  # 'n']
  > CONFIG_MANILA_INSTALL=y


Run the packstack installation with the modified answer file

      # packstack --answer-file=answer.txt

The 'Kilo' version of OpenStack services including Manila are installed.

### 2. Configure Networking

Configure networking of the OpenStack host to allow Nova VMs, Manila clients, residing in it, to connect to the storage backend in the external network.

Follow the steps in sections "Clear Packstack's Default Network configuration", "Map the NIC to the bridge", "Create the New OpenStack Network topology"  in this [link](https://access.redhat.com/articles/1146173) to configure networking. This is a fairly standard procedure to setup networking for an OpenStack deployment.The steps mentioned are for a physical machine, but should apply to a VM too. 

Note: The steps in the link were verified on only a physical machine.

### 3. Create a Nova VM with floating IP

Create a Nova VM that would serve as the Manila client, and assign a floating IP to it. Assigning a floating IP to the VM is not a requirement but it makes it simpler for the OpenStack host to access the VM.

#### 3.1 Create a Nova VM

Login as 'admin' user and tenant. Check the list of images available. Packstack would have installed two images , cirros and manila-service-images. The Operating Systems of the two images are light-weight. It might not be trivial to install additional software in them.
                                 
      [root@host~(keystone_admin)]#  glance image-list
  
Instead use a CentOS image, download the image and make it available to glance as follows,
   
      [root@host~(keystone_admin)]# wget cloud.centos.org/centos/7/images/CentOS-7-x86_64-GenericCloud-1503.qcow2

      [root@host~(keystone_admin)]# glance image-create --name "centos" --is-public true --disk-format qcow2 --container-format bare --file ~/CentOS-7-x86_64-GenericCloud-1503.qcow2
    
      [root@host~(keystone_admin)]# glance image-list

Create a key to be injected into the nova VM for access. 
	
      [root@host~(keystone_admin)]# nova keypair-add --pub_key ~/.ssh/id_rsa.pub admin_key

Get the list of networks.

      [root@host~(keystone_admin)]# neutron net-list
     +--------------------------------------+------------------+----------------------------------------------------+
     | id                                   | name             | subnets                                            |
          +--------------------------------------+------------------+----------------------------------------------------+
     | 78eaafe5-9255-4ddc-9ddc-ff02271502a6 | private_vmsubnet   | cde02214-6211-4dcb-bffb-318d057b2235 10.0.0.0/24   |
     | 9e3cae30-e292-4f62-89f9-8e8090b1edf8 | external_network | 490b535e-ca74-4812-a544-1dfd4a7fcb1b 10.70.36.0/23 |
     +--------------------------------------+------------------+----------------------------------------------------+

Check the list of OS flavours available and spawn a VM selecting the appropriate flavor. For the "centos" image, the flavor 'small' needs to be used. And the key generated previously should be added to enable login access to VMs. The net-id should be the id of private network, private_vmsubnet. 

      [root@host~(keystone_admin)]# nova flavor-list
      [root@host~(keystone_admin)]# nova boot --image centos --key admin_key --flavor m1.small --nic net-id=78eaafe5-9255-4ddc-9ddc-ff02271502a6 --poll centos-vm

  Check the status and ip address of the centos-vm by,

      [root@host~(keystone_admin)]# nova list

The VMs spawned will not be accessible unless neutron security groups are updated to allow ssh. 

Figure out the security group belonging to the tenant. To do that begin by finding the id of the current tenant, admin.
	
	[root@host~(keystone_admin)]# keystone tenant-list
  
List the security groups, and see the details of each of the security-groups to figure out the one that belongs to tenant 'admin'.

        [root@host~(keystone_admin)]# neutron security-group-list
	[root@host~(keystone_admin)]# neutron security-group-show <security-group-id>
	
Add rules to the security group to allow ssh and ping to the VM.

	[root@host~(keystone_admin)]# neutron security-group-rule-create --protocol tcp --port-range-min 22 --port-range-max 22 --direction ingress b236ea6f-13ee-4ec7-aa80-1dbfb6d75943
	[root@host~(keystone_admin)]# neutron security-group-rule-create --protocol icmp --direction ingress b236ea6f-13ee-4ec7-aa80-1dbfb6d75943

Check whether the above rules have been added.

	[root@host~(keystone_admin)]# neutron security-group-show b236ea6f-13ee-4ec7-aa80-1dbfb6d75943


Access the spawned VM by executing commands in the network namespace prefixed with 'qrouter',

	[root@host~(keystone_admin)]# sudo ip netns
	[root@host~(keystone_admin)]# sudo ip netns exec qrouter-98f16bc7-b43e-4389-9c92-a701a7cc8dac ping 10.0.0.4
	[root@host~(keystone_admin)]# sudo ip netns exec qrouter-98f16bc7-b43e-4389-9c92-a701a7cc8dac ssh -i ~/.ssh/id_rsa centos@10.0.0.4


#### 3.2 Associate VM with a floating IP

Generate a floating IP

	[root@host~(keystone_admin)]# neutron floatingip-create <name or ID of floating-ip pool>

Get the list of floating IPs to see unmapped IPs and select the 'id' of floating-ip to be mapped

	[root@host~(keystone_admin)]# neutron floatingip-list

Get the private IP of VM and its corresponding port-id
	
	[root@host~(keystone_admin)]# nova show centos-vm
	[root@host~(keystone_admin)]# neutron port-list

Associate the id of floating-ip to port-id of the VM.

        [root@host~(keystone_admin)]# neutron floatingip-associate <floatingip_id> <port-id>

Ping and ssh to the VM using floating IP.
	
	[root@host~(keystone_admin)]# ping <floating ip>
	[root@host~(keystone_admin)]# ssh centos@<floating ip>

### 4. Configure RHGS 3.1 clusters to use as Manila backend

Manila specific configuration of the OpenStack host node, Manila client (Nova VM) and the storage backend follows now. To back Manila with RHGS storage backend, Manila can use one of the two GlusterFS based drivers, **glusterfs (NFS)** and **glusterfs_native**. Of the two drivers only **glusterfs_native**  driver that is showcased in this doc supports multi-tenancy.  

With **glusterfs_native** as the share driver, Manila clients access the storage backend, GlusterFS clusters, by mounting shares, GlusterFS volumes, using GlusterFS's native FUSE based protocol. The driver uses GLusterFS's support for TLS based authentication and network encryption to provide secure, encrypted access between the client and the storage backend. Once the Manila client is authenticated using certificates, and authorized by the backend, it can mount a Manila share and have encrypted access to the storage backend.

To use **gluster_native** driver, the storage backend, GlusterFS clusters, and the Manila clients, Nova VMs, need to have TLS related information and certificates signed by a common certificate authority (CA). The steps are documented here [RHGS 3.1 admin guide](http://documentation-devel.engineering.redhat.com/site/documentation/en-US/Red_Hat_Gluster_Storage/3.1/html/Administration_Guide/chap-Network_Encryption.html) and are summarized below.

#### 4.1 Setup TLS related files and identities on the Manila backend

Following files need to be created in each of the nodes of the Gluster cluster.

Create a private key file /etc/ssl/glusterfs.key,
       
         # openssl genrsa -out /etc/ssl/glusterfs.key 2048

Generate a signed certificate signed by a CA. Start by creating a glusterfs.csr file with a common name, a TLS identity.

         # openssl req -new -sha256 -key /etc/ssl/glusterfs.key -subj '/CN=<COMMONNAME>' -out glusterfs.csr

Give this glusterfs.csr file to the CA that would return a signed certificate, a .pem file. Save this .pem file as /etc/ssl/glusterfs.pem

 And store the CA's certificate as /etc/ssl/glusterfs.ca

_To test this for now, use the common CA setup in rhs-client20.lab.eng.blr.redhat.com with root/redhat as username/passwd to generate the .pem file_

_From the GlusterFS server node, 10.64.15.135, copy the .csr file to the CA._

    # scp /etc/ssl/glusterfs.csr root@rhs-client20.lab.eng.blr.redhat.com:~/

_Login to the CA_

     # ssh root@rhs-client20.lab.eng.blr.redhat.com
     # cd /etc/ssl

_Generate the .pem file_

     # OPENSSL_CONF=ca.cnf openssl ca -batch -notext -in ~/glusterfs.csr -out glusterfs.pem
     
_Copy the glusterfs.pem file to the GlusterFS server node as /etc/ssl/glusterfs.pem and logout back to the GlusterFS server node._

     # scp glusterfs.pem root@10.64.15.135:/etc/ssl/
     # exit
 
_Copy the CA's certificate file as /etc/ssl/glusterfs.ca_

    scp root@rhs-client20.lab.eng.blr.redhat.com:/etc/ssl/mypersonalca/certs/ca.pem /etc/ssl/glusterfs.ca


#### 4.2 Create GlusterFS volumes for Manila to use

For the **gluster_native** driver, a GlusterFS volume is a Manila share. GlusterFS volumes are not created on demand by Manila. A pre-existing set of GlusterFS volumes should be supplied by the GlusterFS cluster(s), conforming to the naming convention dictated by the Manila config option, *glusterfs_volume_pattern*. However, the storage backend is allowed to extend the set of GlusterFS volumes any time (so Manila and GlusterFS endpoints are expected to communicate volume supply/demand out-of-band). *glusterfs_volume_pattern* option can include a size hint (with #{size} syntax), which, if present, requires the GlusterFS end to indicate the size of the shares in GB in the name. On share creation, Manila picks a volume at least as big as the requested one to serve as a share.

In the storage cluster, create GlusterFS volumes made of thinly provisioned logical volume (LV) bricks. As mentioned here,
http://documentation-devel.engineering.redhat.com/site/documentation/en-US/Red_Hat_Gluster_Storage/3.1/html/Administration_Guide/Formatting_and_Mounting_Bricks.html#idp22913040
Only then can the GlusterFS volumes can be snapshotted.

_For testing you can use the following steps to create a GlusterFS volume out of thin LV bricks in the GlusterFS server._

      # systemctl start lvm2-lvmetad.service
      # systemctl start lvm2-lvmetad.socket
      # fallocate -l 2G /srv/gluster-disk.img
      # losetup --find --show /srv/gluster-disk.img
      # pvcreate <path of loop back device returned by the above command , e.g. /dev/loop0>
      # vgcreate vg00 <path of loop back device>
      # lvcreate -l 500 -T vg00/thinpool00
      # lvcreate -V 1G -T vg00/thinpool00 -n thinlv00
      # yum -y install xfsprogs
      # mkfs.xfs -i size=512 /dev/vg00/thinlv00
      # mkdir -p /export/brick
      # cat << EOF >> /etc/fstab
      > /dev/vg00/thinlv00 /export/brick xfs inode64,noatime,nodiratime 0 0
      > EOF
      # mount -a
      # mkdir /export/brick/bricksrv00
      # gluster volume create manila-share-volume-1G-01 <ip of GlusterFS server>:/export/brick/bricksrv00
     

Before starting the volume, set the auth.ssl-allow option to be the list of common names (see Section 4.1
) of the servers comprising the gluster cluster.

    # gluster vol set <vol name> auth.ssl-allow <comma seperated list of common names of the servers of the cluster>

Now start the volumes.

    # gluster vol start <vol name>



### 5. Configure Manila to use gluster_native driver

#### 5.1 Setting up **manila.conf** 

The following are the steps to configure Manila to use **gluster_native** driver in a multi-storage backend setup. Each backend has a name, **share_backend_name**. The **share_backend_name** is declared as an extra-specification of a share type. The scheduler, **filter_scheduler** setup by default, chooses an appropriate backend according to the share type specified by the user.
 
You need OpenStack administrator privileges to do the following the two actions. So login as an admin user

Create a manila share type.

       $ manila type-create glusterfs_native false

Set the **share_backend_name** for the share type.

       $ manila type-key glusterfs_native set share_backend_name='GLUSTERNATIVE'


Make these changes to /etc/manila/manila.conf

     enabled_share_backends=glusternative1
     enabled_share_protocols=GLUSTERFS

     [glusternative1]
     share_backend_name = GLUSTERNATIVE
     share_driver = manila.share.drivers.glusterfs_native.GlusterfsNativeShareDriver
     glusterfs_servers = root@<ip of the remote gluster node>
     glusterfs_volume_pattern = manila-share-volume-#{size}G-\d+$
     driver_handles_share_servers=False

The above configuration setting sets the,

  - share protocol to be native GlusterFS protocol, the only protocol supported by glusterfs_native drive.

  - the configuration group to be **glusternative1**, which is defined later.

  - share driver to be 'manila.share.drivers.glusterfs_native.GlusterfsNativeShareDriver'.

And within the configuration group **glusternative1** sets the

  - **glusterfs_servers** to the list of GlusterFS servers, each belonging to a distinct GlusterFS cluster that provide the GlusterFS volumes. A GlusterFS server is specified as root@<ip of GlusterFS server> if the server is remote, and just <ip of GlusterFS server> if the server is local to the host.

  - **share_backend_name** to be GLUSTERNATIVE

  -  **glusterfs_volume_pattern** to a regex pattern that filters GlusterFS volumes for share creation. The regex template can contain the #{size} parameter which matches a number (sequence of digits) and the value shall be intepreted as size of the volume in GB. Examples: manila-share-volume-\d+$, manila-share-volume-#{size}G-\d+$; with matching volume names, respectively: manila-share-volume-12, manila-share-volume-3G-13. In latter example, the number that matches #{size}, that is, 3, is an indication that the size of volume is 3G.
  *'driver_handles_share_servers' option to false. The glusterfs_native driver does not bother about share servers.

#### 5.2 Install GlusterFS client packages in Manila host

Install GlusterFS client packages in the Manila host if not already installed.

         # yum -y install glusterfs glusterfs-fuse

#### 5.3 Set up passwordless ssh login from Manila host to the storage backend

Manila share service executes commands as root user in the storage backend over SSH. To facilitate this enable passwordless ssh login from the **manila** user in Manila host to the **root** users of the GlusterFS servers. Also make sure that the private key is stored in the .ssh folder in the home directory of 'manila' user.

_You can do this by_

         # sudo -u manila /bin/bash 
        
         $ ssh-keygen -t rsa 

_OpenSSH public and private key are created by default in /var/lib/manila/.ssh folder._  
    
       $ ssh root@<ip of GlusterFS server> mkdir .ssh
 
       $ cat /var/lib/manila/.ssh/id_rsa.pub | ssh root@<ip of GlusterFS server> 'cat >> .ssh/authorized_keys'

Restart all manila services

         systemctl restart openstack-manila-api
         systemctl restart openstack-manila-share
         systemctl restart openstack-manila-scheduler

Check whether the three manila services are running

         systemctl status openstack-manila-api
         systemctl status openstack-manila-share
         systemctl status openstack-manila-scheduler

### 6. Configure Nova VM to be Manila client

Install GlusterFS client packages in the Nova VM. 


Create TLS related files, i.e., glusterfs.key, glusterfs.pem and glusterfs.ca, in the Nova VM.

_ For now do this by creating the TLS related files in the Manila host following the steps mentioned in [4.1 Setup TLS related files and identities on the Manila backend](#41-setup-tls-related-files-and-identities-on-the-manila-backend). And copy those files into the /etc/ssl folder of the Nova VM._
 

### 7. Use Manila with **gluster_native** driver

The **gluster_native** driver supports the following share operations -
_create a share, delete a share, allow (only read write) access to a share, deny access to a share, create a snapshot of a share, delete a snapshot of a share_


Create a manila share of share-type glusterfs_native

        $ manila create --share-type glusterfs_native --name native-share-00 glusterfs <size>


Check the share's status and export location. If the share is successfully created, then it's status should be available. The export location of the share is displayed as [user]@<host>:/<GlusterFS vol name>, of which the '[user]@' needs to be ignored when trying to mounting the share. This is a known issue. Please see [8\. Known issues](#8-known-issues)

        $ manila list


Provide access of manila shares to nova VM. Currently only read write access can be provided to the share. 

        $ manila access-allow <manila-share-id> cert <common name of the VM>


Check whether access is provided to the VM,

        $ manila access-list <share-id>


Try mounting the share from Nova VM,

        $ mount -t glusterfs <gluster-server-ip>:/<gluster-vol> <mntpoint>


Deny access to the share,

        $ manila access-deny <share-id> <access-id>

Check whether the share mounted in the nova VM is unusable. 


Create a snapshot of the share. The snapshot of the GlusterFS volume is taken.
   
        $ manila snapshot-create [--name <name>] <share-id>

Check the details of the snapshot,

        $ manila snapshot-list --share-id <share-id>

Delete the snapshot,

         $ manila snapshot-delete <snapshot-id>


Delete the share,
            
            [root@host~(keystone_admin)]# manila delete <sahre-id>

### 8. Known issues

-   `manila list` will show values of the _Export Location_ field of the format _user@host:/vol_. The _user@_ part
    is junk, it should not be there. Cf.
    [LP Bug 1476774: glusterfs_native pollutes user view with internal data](https://bugs.launchpad.net/manila/+bug/1476774).

    -    *Workaround*: users should ignore the _user@_ prefix of the values of the _Export Location_ field of `manila list` output.

-  `manila create-snaphot <share>` will cause service breakage if the GlusterFS volume backing *<share>* does
   not support snapshots. Cf.
   [LP Bug 1476710: gluster_native create_snapshot breaks on error](https://bugs.launchpad.net/manila/+bug/1476710).

   -     *Workaround*:
         -  first of all, users are strongly advised to configure the GlusterFS backend in a way so
            that it will support snapshots (use thin provisioned lv volumes);
         -  however, if the GlusterFS backend is configured in such a way that its volumes do not
            support snapshots, be very careful to not to execute a `manila create-snapshot` command
            by accident;
         -  if Manila went down due to this issue, restart Manila with `systemctl restart openstack-manila-share`.
   
