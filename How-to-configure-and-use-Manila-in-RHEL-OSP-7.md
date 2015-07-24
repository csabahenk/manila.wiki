# Installing, Configure, Use Manila with RHGS backend in RHEL OSP 7

Following are the steps required to install, configure, and use Manila with RHGS 3.1 as the storage backend for the Manila shares on a Packstack all-in-one deployment of OpenStack.

### 1. Install OpenStack

   * #### 1.1 Enable OpenStack repositories

   * #### 1.2 Disable NetworkManager

   * #### 1.3 Install and Run Packstack to deploy OpenStack

### 2. Configure OpenStack Networking

### 3. Create Nova VM with floating IP

   * #### 3.1 Create Nova VM

   * #### 3.2 Associate VM with a floating IP

### 4. Configure RHGS 3.1 clusters to use as Manila backend

    
  * #### 4.1 Setup TLS identities on the Manila backend


  * #### 4.2 Create GlusterFS Volumes for Manila to use

### 5. Configure Manila to use gluster_native driver

### 6. Configure Nova VM to be Manila client

### 7. Use Manila with gluster_native driver

### 8. Known Issues

----------------------------------------------------------------------------------------------------------------

### 1. Install OpenStack

The installation process includes the following steps:

 1. Enable the correct software repositories using Red Hat Subscription Management.

 2. Turn off NetworkManager.

 3. Run PackStack.



#### 1.1 Enable OpenStack repositories

1) If you have not done so already, register for Red Hat Subscription  Management (requires your subscription user name and password):

        #  subscription-manager register    
        #  subscription-manager subscribe --auto 

2) Clear all repositories:

        # subscription-manager repos --disable=*  

3) Enable the RHEL repositories:

        # subscription-manager repos --enable=rhel-7-server-rpms 

4) create a repository for RHELOSP - create a file named RH7-RHOS-7.0.repo under /etc/yum.repos.d/ and add the links to latest repository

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

5) Install utility packages

      # yum install -y yum-utils

6) Update everything:

      #  yum update -y  


#### 1.2 Disable NetworkManager

1) OpenStack networking currently does not work on systems that have the Network Manager (NetworkManager) service enabled. To disable Network Manager, run:

    #  systemctl disable NetworkManager 

2) Reboot the system:

    #  reboot  


#### 1.3 Install and Run Packstack to deploy OpenStack

1) Install the Packstack package:

    #  yum install -y openstack-packstack

2) Generate answer.txt file.

    # packstack --gen-answer-file=answer.txt

3) Modify the 'answer.txt' file to install and partially configure Manila. Look for 'CONFIG_MANILA_INSTALL' configuration option and change it to 'y'. Save and exit.

  >  # Specify 'y' to install OpenStack Shared File System (manila). ['y',
  >  # 'n']
  > CONFIG_MANILA_INSTALL=y


4) Run the packstack installation with the modified answer file

      # packstack --answer-file=answer.txt

This completes the installation of 'Kilo' version of OpenStack services including Manila.

### 2. Configure Networking

Configure the networking of the OpenStack host to allow the Nova VMs, Manila clients, residing in the it to connect to the storage backends residing in an external network.

Follow the steps in sections "Clear Packstack's Default Network configuration", "Map the NIC to the bridge", "Create the New OpenStack Network topology"  in this [link](https://access.redhat.com/articles/1146173) to configure networking. This is a fairly standard procedure to setup networking for an OpenStack deployment.The steps mentioned are for a physical machine, but should apply to a VM too. 

Note: The steps in the link were verified on only a physical machine.

### 3. Create Nova VM with floating IP

Create a Nova VM that would serve as the Manila client, and assign a floating IP to it. Assigning a floating IP to the VM is not a requirement but it makes it simpler for the OpenStack host to access the VM.

#### 3.1 Create Nova VM

1) Login as 'admin' user and tenant. Check the list of images available. Packstack would have installed two images , cirros and manila-service-images. The Operating Systems of the two images are light-weight. It might not be trivial to install additional software in them.
                                 
      [root@host~(keystone_admin)]#  glance image-list
  
Instead use a CentOS image, download the image and make it available to glance as follows,
   
      [root@host~(keystone_admin)]# wget cloud.centos.org/centos/7/images/CentOS-7-x86_64-GenericCloud-1503.qcow2

      [root@host~(keystone_admin)]# glance image-create --name "centos" --is-public true --disk-format qcow2 --container-format bare --file ~/CentOS-7-x86_64-GenericCloud-1503.qcow2
    
      [root@host~(keystone_admin)]# glance image-list

2) Create a key to be injected into the nova VM for access. 
	
      [root@host~(keystone_admin)]# nova keypair-add --pub_key ~/.ssh/id_rsa.pub admin_key

3) Get the list of networks,

      [root@host~(keystone_admin)]# neutron net-list
     +--------------------------------------+------------------+----------------------------------------------------+
     | id                                   | name             | subnets                                            |
          +--------------------------------------+------------------+----------------------------------------------------+
     | 78eaafe5-9255-4ddc-9ddc-ff02271502a6 | private_vmsubnet   | cde02214-6211-4dcb-bffb-318d057b2235 10.0.0.0/24   |
     | 9e3cae30-e292-4f62-89f9-8e8090b1edf8 | external_network | 490b535e-ca74-4812-a544-1dfd4a7fcb1b 10.70.36.0/23 |
     +--------------------------------------+------------------+----------------------------------------------------+

4) Check the list of OS flavours available and spawn a VM selecting the appropriate flavor. For the "centos" image, the flavor 'small' needs to be used. And the key generated previously should be added to enable login access to VMs. The net-id should be the id of private network, private_vmsubnet. 

      [root@host~(keystone_admin)]# nova flavor-list
      [root@host~(keystone_admin)]# nova boot --image centos --key admin_key --flavor m1.small --nic net-id=78eaafe5-9255-4ddc-9ddc-ff02271502a6 --poll centos-vm

  Check the status and ip address of the centos-vm by,
      [root@host~(keystone_admin)]# nova list

The VMs spawned will not be accessible unless neutron security groups are updated to allow ssh. 

5) Figure out the security group belonging to the tenant. To do that begin by finding the id of the current tenant, admin.
	
	[root@host~(keystone_admin)]# keystone tenant-list
  
 List the security groups, and see the details of each of the security-groups to figure out the one that belongs to tenant 'admin'.
        [root@host~(keystone_admin)]# neutron security-group-list
	[root@host~(keystone_admin)]# neutron security-group-show <security-group-id>
	
6) Add rules to the security group to allow ssh and ping to the VM.

	[root@host~(keystone_admin)]# neutron security-group-rule-create --protocol tcp --port-range-min 22 --port-range-max 22 --direction ingress b236ea6f-13ee-4ec7-aa80-1dbfb6d75943
	[root@host~(keystone_admin)]# neutron security-group-rule-create --protocol icmp --direction ingress b236ea6f-13ee-4ec7-aa80-1dbfb6d75943
   Check whether the above rules have been added.
	[root@host~(keystone_admin)]# neutron security-group-show b236ea6f-13ee-4ec7-aa80-1dbfb6d75943


7) Access the spawned VM by executing commands in the network namespace prefixed with 'qrouter',

	[root@host~(keystone_admin)]# sudo ip netns
	[root@host~(keystone_admin)]# sudo ip netns exec qrouter-98f16bc7-b43e-4389-9c92-a701a7cc8dac ping 10.0.0.4
	[root@host~(keystone_admin)]# sudo ip netns exec qrouter-98f16bc7-b43e-4389-9c92-a701a7cc8dac ssh -i ~/.ssh/id_rsa centos@10.0.0.4


#### 3.2 Associate VM with a floating IP

1) Generate a floating IP

	[root@host~(keystone_admin)]# neutron floatingip-create <name or ID of floating-ip pool>

2) Get the list of floating IPs to see unmapped IPs and select the 'id' of floating-ip to be mapped

	[root@host~(keystone_admin)]# neutron floatingip-list

3) Get the private IP of VM and its corresponding port-id
	
	[root@host~(keystone_admin)]# nova show centos-vm
	[root@host~(keystone_admin)]# neutron port-list

4) Associate the id of floating-ip to port-id of the VM.

        [root@host~(keystone_admin)]# neutron floatingip-associate <floatingip_id> <port-id>

5) Ping and ssh to the VM using floating IP.
	
	[root@host~(keystone_admin)]# ping <floating ip>
	[root@host~(keystone_admin)]# ssh centos@<floating ip>

### 4. Configure RHGS 3.1 clusters to use as Manila backend

Manila specific configuration of the OpenStack host node, Manila client (Nova VM) and the storage backend follows now. To back Manila with RHGS storage backend, Manila can use one of the two GlusterFS based drivers, "glusterfs" (NFS) and "glusterfs_native". Of the two drivers, only the glusterfs_native driver that is showcased in this doc supports multi-tenancy.  

"gluster_native" driver makes use of GlusterFS's support for TLS based network encryption to provide secure access between a Manila client and the storage backend. The storage backend, RHGS clusters serve GlusterFS volumes as Manila shares. The Manila client can mount the share once the client is authenticated and authorized by the GlusterFS backend using TLS. This requires that the Manila clients and the backend clusters have a set of TLS identities. The clients and the backend clusterfs need to have a common certificate authority(CA) to sign their certificates. The how-to for setting up these identities are documented in the [RHGS 3.1 admin guide](http://documentation-devel.engineering.redhat.com/site/documentation/en-US/Red_Hat_Gluster_Storage/3.1/html/Administration_Guide/chap-Network_Encryption.html). The necessary steps are summarized below.


#### 4.1 Setup TLS identities on the Manila backend

Following files need to be created in each of the nodes of the Gluster cluster to be able to

Create a private key file /etc/ssl/glusterfs.key,
       
         # openssl genrsa -out /etc/ssl/glusterfs.key 2048

Generate a signed certificate signed by a common CA. Start by creating a glusterfs.csr file with a common name, a TLS identity.

         # openssl req -new -sha256 -key /etc/ssl/glusterfs.key -subj '/CN=<COMMONNAME>' -out glusterfs.csr

Give this glusterfs.csr file to the CA that would return a signed certificate as a .pem. Save this .pem file as /etc/ssl/glusterfs.pem

[ To test this for now, use the common CA setup in rhs-client20.lab.eng.blr.redhat.com with root/redhat as username/passwd to generate the .pem file

    From the GlusterFS server node, 10.64.15.135, copy the .csr file to the CA.
    # scp /etc/ssl/glusterfs.csr root@rhs-client20.lab.eng.blr.redhat.com:~/

    Login to the CA,

     # ssh root@rhs-client20.lab.eng.blr.redhat.com
     # cd /etc/ssl

    Generate the .pem file
     # OPENSSL_CONF=ca.cnf openssl ca -batch -notext -in ~/glusterfs.csr -out glusterfs.pem
     
    Copy the glusterfs.pem file to the GlusterFS server node as /etc/ssl/glusterfs.pem and logout back to the GlusterFS server node.

     # scp glusterfs.pem root@10.64.15.135:/etc/ssl/
     # exit
 
 ]

 And store the CA's certificate as /etc/ssl/glusterfs.ca

[
   Do this for now using the CA setup in in rhs-client20.lab.eng.blr.redhat.com,

    scp root@rhs-client20.lab.eng.blr.redhat.com:/etc/ssl/mypersonalca/certs/ca.pem /etc/ssl/glusterfs.ca
]



#### 4.2 Create GlusterFS Volumes for Manila to use

For the "gluster_native" driver, a GlusterFS volume is a Manila share. GlusterFS volumes are created by the storage admin. And when Manila is asked to create a share, the driver picks a volume from among many in different Gluster clusters and serves it as a share. If Manila runs out of GlusterFS volumes to use as shares, then the storage admin needs to create more GlusterFS volumes in the storage backend.

In the storage cluster, create snapshottable GlusterFS volumes, i.e., volumes made of thin lv bricks. As mentioned here,
http://documentation-devel.engineering.redhat.com/site/documentation/en-US/Red_Hat_Gluster_Storage/3.1/html/Administration_Guide/Formatting_and_Mounting_Bricks.html#idp22913040

There's a Manila configuration option, glusterfs_volume_pattern, a regex pattern. GlusterFS volumes whose names matches this regex pattern are considered usable by Manila to be used as shares. So create GlusterFS volumes with names matching the regex pattern.

Before starting the volume, set the auth.ssl-allow option to be the list of common names of the servers comprising the gluster cluster.

    # gluster vol set <vol name> auth.ssl-allow <comma seperated list of common names of the servers of the cluster>

Now start the volumes.

   # gluster vol start <vol name>



### 5. Configure Manila to use gluster_native driver

1) Make these changes to /etc/manila/manila.conf

     enabled_share_backends=glusternative1
     enabled_share_protocols=GLUSTERFS

     [glusternative1]
     share_backend_name = GLUSTERNATIVE
     share_driver = manila.share.drivers.glusterfs_native.GlusterfsNativeShareDriver
     glusterfs_server = root@<ip of the remote gluster node>
     glusterfs_volume_pattern = manila-share-volume-#{size}G-\d+$
     driver_handles_share_servers=False

The above configuration setting sets the 

  * share protocol to be native GlusterFS protocol. It's the only protocol supported by glusterfs_native driver
  * share driver to be 'manila.share.drivers.glusterfs_native.GlusterfsNativeShareDriver'
  * glusterfs_targets' to the list of GlusterFS servers, each belonging to a distinct GlusterFS cluster, that provide the GlusterFS volumes.
  * the 'glusterfs_volume_pattern' to a regex pattern that filters GlusterFS volumes for share creation. The regex template can contain the #{size} parameter which matches a number (sequence of digits) and the value shall be intepreted as size of the volume in GB. Examples: manila-share-volume-\d+$, manila-share-volume-#{size}G-\d+$; with matching volume names, respectively: manila-share-volume-12, manila-share-volume-3G-13”. In latter example, the number that matches #{size}, that is, 3, is an indication that the size of volume is 3G.
  *  'driver_handles_share_servers' options to false. The glusterfs_native driver does not bother about share servers.

2) Copy the private key of root to /var/lib/manila/.ssh/

           cp /root/.ssh/id_rsa /var/lib/manila/.ssh/id_rsa

3) Restart all manila services

         systemctl restart openstack-manila-api
         systemctl restart openstack-manila-share
         systemctl restart openstack-manila-scheduler

4) Check if all three manila services are running

         systemctl status openstack-manila-api
         systemctl status openstack-manila-share
         systemctl status openstack-manila-scheduler

### 6. Configure Nova VM to be Manila client


### 7. Use Manila with gluster_native driver

Remember to configure gluster volumes made of thin logical volume bricks with names that would match the regex pattern defined in manila.conf

1) Define the type of manila share that will be used.

       [root@host~(keystone_admin)]#  manila type-create glusterfs_native false

2) Define the backend name that the above created share type will use.

      [root@host~(keystone_admin)]#  manila type-key glusterfs_native set share_backend_name='GLUSTERNATIVE'

3) Verify if the manila type is created

      [root@host~(keystone_admin)]#  manila type-list

4) Verify if the backend name is defined to the type

      [root@host~(keystone_admin)]#  manila extra-specs-list

5) create a manila share

        [root@host~(keystone_admin)]# manila create --share-type glusterfs_native --name native-share-00 glusterfs <size>


Prerequisites:
  * Gluster client packages have to be installed on RHELOSP7 server and all the nova VMs that is going to mount the share.
  * SSL configuration have to be done on nova VMs to mount manila glusterfs native shares. Please follow the [Redhat Gluster Storage administration guide for 3.1](http://jenkinscat.gsslab.pnq.redhat.com:8080/job/doc-Red_Hat_Gluster_Storage-3.1-Administration_Guide%20%28html-single%29/lastStableBuild/artifact/tmp/en-US/html-single/index.html#chap-Network_Encryption)to configure SSL on nova VMs.

1) Check the available manila share

       [root@host~(keystone_admin)]# manila list



2) Provide 'cert' based access of manila shares to nova VM. 

       [root@host~(keystone_admin)]# manila access-allow <manila-share-id> cert <common name of the VM>

Note: The certificate name of the VM would be the common name that was used to generate private keys

3) check if access is provided to the VM 

       [root@host~(keystone_admin)]# manila access-list <share-id>

4) Now mount the share from Nova VM

       [centos@centos7~]$ mount -t glusterfs <gluster-server-ip>:/<gluster-vol> <mntpoint>

### 8. Supported Operations using native driver


 * Create GlusterFS Share

            [root@host~(keystone_admin)]# manila create --share-type glusterfs_native --name native-share-00 glusterfs 10

 * Delete GlusterFS Share

            [root@host~(keystone_admin)]# manila delete <share-id>

 * Allow GlusterFS Share access (rw)

            [root@host~(keystone_admin)]# manila access-allow 88637175-60c9-4f91-96b8-e7227d41fada cert os_centos7_02

 * Deny GlusterFS Share access
            
            [root@host~(keystone_admin)]# manila access-deny 88637175-60c9-4f91-96b8-e7227d41fada os_centos7_02

 * Create GlusterFS Snapshot

            [root@host~(keystone_admin)]# manila snapshot-create 88637175-60c9-4f91-96b8-e7227d41fada --name manila-share-volume-100G-01-snapshot-01

 * Delete GlusterFS Snapshot
            
            [root@host~(keystone_admin)]# manila snapshot-delete manila-share-volume-100G-01-snapshot-01

### 8. Known Issues:

1) <b> Launchpad Bug# 1447692 ** glusterfs_native breaks multibackend </b>

creating a multibackend setup so that one of the backends is glusterfs_native and if there is another backend B, restarting openstack-manila-share service will deterministically crash

Patch for the above bug is available in current stable kilo release.

2) <b>Launchpad Bug#1473044 gluster_native: 'manila snapshot delete' fails with gluster 3.7.x as backend. </b>

With gluster version 3.7.x, The name of snapshot taken on gluster volume has time stamp appended to it. The glusterfs_native driver looks for snapshots with just the name and this mismatch prevents 'manila snapshot delete'.

We are hoping that the patch for this bug will be merged in stable kilo release by end of this week.

3) <b>Launchpad Bug#1473324 gluster_native: 'manila delete <share>' fails with gluster 3.7.x as backend </b>

With gluster native driver, 'Manila delete share' on a gluster volume fails to delete the share and puts the share in 'error_deleting' state. This issue will be seen with gluster 3.7.

We are hoping that the patch for this bug will be merged in stable kilo release by end of this week.