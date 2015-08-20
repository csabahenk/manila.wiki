# Manual Installation of Manila
Manila consists of three main services,

   - manila-api
   -  manila-scheduler
   -  manila-share

Installation of first two - manila-api and manila-scheduler is common for almost all deployments. But configuration of manila-share is backend-specific and can differ from deployment to deployment. This doc will cover configuration of manila for a single use case i.e., configuring glusterFS native driver that uses redhat gluster storage as backend.

manila-share service can run in two modes, with and without handling of share servers. GlusterFS native driver runs without handling share servers.

##### Steps to perform:

 * Install Manila packages
 * Registration in Keystone
 * Configuration of manila for glusterFS driver
 * Database setup
 * Running manila services
 * creation of manila-glusterFS file share


#### Install manila packages

Install the following manila packages from the repository

>     yum install -y openstack-manila
>     yum install -y openstack-manila-share
>     yum install -y python-manilaclient

#### Registration in keystone

Like all other OpenStack projects, Manila should be registered with Keystone. Here are the registration steps,

1) create manila service user

>     # source keystonerc_admin
>     # keystone user-create --name manila --pass manila_password --enabled true --email manila@localhost

2) Add the admin role to the Manila user

>     # keystone user-role-add --user manila --tenant services --role admin

3) Create the Manila service entities:

>     # keystone service-create --name manila --type share --description "OpenStack Shared Filesystems"

Result:

>     +-------------+----------------------------------+
>     |   Property  |              Value               |
>     +-------------+----------------------------------+
>     | description |   OpenStack Shared Filesystems   |
>     |   enabled   |               True               |
>     |      id     | bcb369808e4e4d40aa522e60a97e945f |
>     |     name    |              manila              |
>     |     type    |              share               |
>     +-------------+----------------------------------+


4) Create the Share Filesystems service API endpoints:

>     # keystone endpoint-create \
    --service-id $(keystone service-list | awk '/ share / {print $2}') \
    --publicurl http://controller:8786/v1/%\(tenant_id\)s \
    --internalurl http://controller:8786/v1/%\(tenant_id\)s \
    --adminurl http://controller:8786/v1/%\(tenant_id\)s \
    --region RegionOne

Result:

>       +-------------+------------------------------------------+
>       |   Property  |                  Value                   |
>       +-------------+------------------------------------------+
>       |   adminurl  | http://10.70.36.44:8786/v1/%(tenant_id)s |
>       |      id     |     33de92906c9e43b7920c088f0ac6dd96     |
>       | internalurl | http://10.70.36.44:8786/v1/%(tenant_id)s |
>       |  publicurl  | http://10.70.36.44:8786/v1/%(tenant_id)s |
>       |    region   |                RegionOne                 |
>       |  service_id |     bcb369808e4e4d40aa522e60a97e945f     |
>       +-------------+------------------------------------------+


#### Configuration of manila for glusterFS driver

We will setup backend for glusterFS native driver. Following code snippet will have to be updated in manila.conf in order to setup manila for glusterFS native driver.

    

      osapi_share_listen=0.0.0.0
      sql_connection=mysql://manila:[set_password_for_manila_db]@[controller_ip]/manila # to be edited
      api_paste_config=/etc/manila/api-paste.ini
      state_path=/var/lib/manila
      sql_idle_timeout=3600
      storage_availability_zone=nova
      rootwrap_config=/etc/manila/rootwrap.conf
      auth_strategy=keystone
      nova_catalog_info=compute:nova:publicURL
      nova_catalog_admin_info=compute:nova:adminURL
      nova_api_insecure=False
      nova_admin_username=nova
      nova_admin_password=[nova_admin_password] # to be edited
      nova_admin_tenant_name=services
      nova_admin_auth_url=http://localhost:5000/v2.0
      network_api_class=manila.network.neutron.neutron_network_plugin.NeutronNetworkPlugin
      debug=False
      verbose=True
      log_dir=/var/log/manila
      use_syslog=False
      rpc_backend=manila.openstack.common.rpc.impl_kombu
      control_exchange=openstack
      amqp_durable_queues=False
      cinder_catalog_info=volume:cinder:publicURL
      neutron_api_insecure=False
      cinder_admin_username=cinder
      neutron_auth_strategy=keystone
      cinder_admin_password=[cinder_admin_password] # to be edited
      notification_driver=messaging
      neutron_admin_tenant_name=services
      cinder_cross_az_attach=True
      neutron_url=http://127.0.0.1:9696
      cinder_api_insecure=False
      cinder_admin_auth_url=http://localhost:5000/v2.0
      cinder_http_retries=3
      cinder_admin_tenant_name=services
      neutron_admin_password=[neutron_admin_password] # to be edited
      neutron_admin_username=neutron
      neutron_admin_auth_url=http://localhost:5000/v2.0
      neutron_url_timeout=30

>     [oslo_messaging_rabbit]
>     rabbit_ha_queues=False
>     rabbit_userid=guest
>     rabbit_password=guest
>     rabbit_port=5672
>     rabbit_use_ssl=False
>     rabbit_virtual_host=/
>     rabbit_host=[controller_ip] # to be edited
>     rabbit_hosts=[controller_ip]:5672 # to be edited

>     [oslo_concurrency]
>     lock_path=/tmp/manila/manila_locks

    Note: Lines marked with '#to be edited' in the above code will vary for each deployment. These details will have to be updated accordingly.
          - nova_admin_password can be found from /etc/neutron/neutron.conf
          - cinder_admin_password can be found from /etc/cinder/api-paste.ini
          - neutron_admin_password can be found from /etc/neutron/neutron.conf


### Define the File Share Service Back End

The File Share Service’s settings are configured in /etc/manila/manila.conf. Each back end is defined in its own section; 
 You can add the following code snippet to define a new back end named glusternative to the File Share Service: 

>     [glusternative1]
>     share_backend_name = GLUSTERNATIVE
>     share_driver = manila.share.drivers.glusterfs_native.GlusterfsNativeShareDriver
>     glusterfs_servers = root@[gluster_cluster_node_ip]
>     driver_handles_share_servers=False
>     glusterfs_volume_pattern = manila-share-volume-#{size}G-\d+$

a) The header ([glusternative1]) specifies the back end definition. The File Share Service uses this definition when enabling back ends (through the enabled_share_backends option). 

b) share_backend_name: the name of the back end. When multiple back ends are enabled, use this value (GLUSTERNATIVE) as an extra specification when creating a share type for the back end

c) share_driver: the share driver that the File Share Service should use for the defined back end. In this case, manila.share.drivers.glusterfs_native.GlusterfsNativeShareDriver sets the glusterfs_native driver

d) glusterfs_servers: specifies the server/s that provide the pool of Red Hat Gluster Storage volumes. Each IP/host name in the comma-separated list (RHGSNODE1, RHGSNODE2, and so on) is the node from a distinct Red Hat Gluster Storage cluster (specifically, this must be the node where the shared volumes are available). 

e) driver_handles_share_servers: defines whether the driver should handle share servers. The glusterfs_native driver does not use share servers, so this is set to False for now. 

f)      glusterfs_volume_pattern: defines the naming convention used by the pre-created volumes available as back ends for the File Share Service. 

The string manila-share-volume-#{size}G-\d+$ is a REGEX pattern that helps filter available volumes on the back end based on name. This pattern will match volume names that:

  *   start with manila-share-volume-,
  *  are followed by the size (in gigabytes) + G, and
  *  end in a number (which can serve as a unique identifier). 


> Note:
When configured to filter size using volume names, the File Share Service will also match larger-sized volumes, and will choose the closest size. For example, if you provision a 3GB share and no manila-share-volume-3G-* volumes exist, the File Share Service will match both manila-share-volume-4G-* and manila-share-volume-5G-*, but will pick manila-share-volume-4G-*. 

Next, enable the back end definition [glusternative1] by configuring the following options in the [DEFAULT] section of /etc/manila/manila.conf: 

>     enabled_share_backends=glusternative1
>     enabled_share_protocols=GLUSTERFS

a) enabled_share_backends: defines which back ends are enabled. Each specified value here must have a corresponding section defining a back end’s settings. By default, this is set to enabled_share_backends=generic. You can enable multiple back ends here by listing them all as a comma-separated list (for example, enabled_share_backends=glusternative1,generic). 

b) enabled_share_protocols: defines what protocols are used for all enabled back ends. The GLUSTERFS protocol is the only protocol supported by the glusterfs_native driver. The enabled_share_protocols option is not set by default. 

#### update /etc/manila/api-paste.ini

>     [filter:keystonecontext]
>     paste.filter_factory = manila.api.middleware.auth:ManilaKeystoneContext.factory

>     [filter:authtoken]
>     paste.filter_factory = keystoneclient.middleware.auth_token:filter_factory
>     service_protocol = http
>     service_host = localhost
>     service_port = 5000
>     auth_host = localhost
>     auth_port = 35357
>     auth_protocol = http
>     admin_tenant_name = services
>     admin_user = manila
>     admin_password = [manila_service_password]
>     signing_dir = /var/lib/manila
>     auth_uri=http://[controller_ip]:5000/v2.0


#### D****atabase setup

Create the database for Manila:

>      mysql -e 'GRANT ALL PRIVILEGES ON *.* TO '\''manila'\''@'\''%'\'' identified by '\''<password_of_manila_db>'\'';'

Note: The password given here should be the same one entered in /etc/manila/manila.conf

Then create Manila’s tables and apply all migrations:

>      manila-manage db sync


Here is the list of tables for the Kilo release of Manila:

>      +--------------------------------------------+
>      | Tables_in_manila                           |
>      +--------------------------------------------+
>      | alembic_version                            |
>      | network_allocations                        |
>      | project_user_quotas                        |
>      | quota_classes                              |
>      | quota_usages                               |
>      | quotas                                     |
>      | reservations                               |
>      | security_services                          |
>      | services                                   |
>      | share_access_map                           |
>      | share_export_locations                     |
>      | share_metadata                             |
>      | share_network_security_service_association |
>      | share_networks                             |
>      | share_server_backend_details               |
>      | share_servers                              |
>      | share_snapshots                            |
>      | share_type_extra_specs                     |
>      | share_type_projects                        |
>      | share_types                                |
>      | shares                                     |
>      +--------------------------------------------+

#### Running manila services

1) Start the following three services

>      # systemctl start openstack-manila-api
>      # systemctl start openstack-manila-scheduler
>      # systemctl start openstack-manila-share

2) Ensure all three services are up


>     # systemctl status openstack-manila-api
>     # systemctl status openstack-manila-scheduler
>     # systemctl status openstack-manila-share

#### Install the Red Hat Gluster Storage client packages

Install RHGS client packages on the controller node

>      # yum -y install glusterfs glusterfs-fuse

#### Create a Share Type for the Defined Back End

 The File Share Service allows you to define share types that you can use to create shares with specific settings. Share types work exactly like Block Storage volume types: each type has associated settings (namely, extra specifications), and invoking the type during share creation applies those settings.

When creating a share on a non-default back end, you need to explicitly specify which back end to use. To make the process seamless for users, create a share type and associate it with the GLUSTERNATIVE back end setting.

To create a share type named TYPENAME, run the following as an OpenStack admin: 

>    # manila type-create TYPENAME SHAREHANDLING


SHAREHANDLING specifies whether or not the share type will use a driver to handle shares. Since the back end configuration you intend to use specifies driver_handles_share_servers=False, then SHAREHANDLING should also be false. So, to create a share type called glusterfs_native: 

>      # manila type-create glusterfs_native false

Next, associate the glusterfs_native type to the share_backend_name = GLUSTERNATIVE setting: 

>      # manila type-key glusterfs_native set share_backend_name='GLUSTERNATIVE'

When creating a share, users can now invoke the glusterfs_native type to create the share from the GLUSTERNATIVE back end. 

#### Enable Passwordless SSH Access to Back End Clusters

 The File Share Service user (namely, manila) requires passwordless root SSH access to each Red Hat Gluster Storage node that provides shared volumes.

For this, you need to create the required keys. On the OpenStack/File Share Service host, log in as the manila user and run: 

>     # sudo -u manila /bin/bash
>     $ ssh-keygen -t rsa 

 The public and private keys will be generated in the manila user’s home directory; specifically, /var/lib/manila/.ssh/.

To grant the manila user with the required passwordless root access, perform the following steps for each node in the Red Hat Gluster Storage cluster (RHGSNODE): 


1) As the manila user and also from the same host, create an .ssh directory on RHGSNODE. This directory will store your authentication details later on: 
 
        $ ssh root@RHGSNODE mkdir .ssh

2)  Copy the manila user’s public key to RHGSNODE's list of authorized keys for that user: 

       $ cat /var/lib/manila/.ssh/id_rsa.pub | ssh root@RHGSNODE 'cat >> .ssh/authorized_keys'

To test whether the procedure was successful, try logging into RHGSNODE as root. When you do, you should not be prompted with a password: 

       $ ssh root@RHGSNODE


#### Restart the File Share Services

 At this point, the File Share Service should be fully configured. To apply the required settings, restart all the File Share Services:

       # systemctl restart openstack-manila-api
       # systemctl restart openstack-manila-share
       # systemctl restart openstack-manila-scheduler


To check whether each service launched successfully, run: 

       # systemctl status openstack-manila-api
       # systemctl status openstack-manila-share
       # systemctl status openstack-manila-scheduler


#### Configure SSL on nova VMs

 Red Hat Gluster Storage supports TLS-based authentication and network encryption to secure back end access. The File Share Service’s gluster_native driver, in turn, is TLS-compatible; instances can then authenticate through TLS and use shares securely.

Each Nova VM that requires access to glusterFS-manila file share should have the necessary certificates.

For instructions on how to properly set up secure, encrypted communication between the Red Hat Gluster Storage host and its clients, see Configuring [Network Encryption in Red Hat Gluster Storage](https://access.redhat.com/documentation/en-US/Red_Hat_Storage/3.1/html/Administration_Guide/chap-Network_Encryption.html) and [Authorizing a New Client] (https://access.redhat.com/documentation/en-US/Red_Hat_Storage/3.1/html/Administration_Guide/ch08s05.html). 


#### Perform OpenStack File Share Operations

 At this point, you should now be able to fully test the File Share Service. With the configured gluster_native driver, you should be able to perform the following operations:

   * Create and delete a share.
   * Allow (read/write) or deny access to a share.
   * Create and delete snapshots. 

To create a share, log into the OpenStack/File Share Service host and run: 

       # manila create --share-type SHAREYPE --name SHARENAME glusterfs GB


 Where:

    SHARETYPE applies settings associated with the specified share type.
    SHARENAME is the name of the share.
    GB is the size of the share, in GB. 

To verify that the shares were created successfully: 

        # manila list

> The manila list command will also display the export location of the share as USER@RHGSNODE:_VOLNAME_. For example: 

>     +----------------------------------------------+
      | Export location                              |
     +----------------------------------------------+
     | root@10.64.15.135:/manila-share-volume-1G-02 |
     +----------------------------------------------+

> In order to mount the share successfully, do not include the USER in the mount statement. This is a known issue.


 Before you can mount a share on an instance, grant the instance access to the share first: 

      # manila access-allow SHAREID IDENT IDENTKEY

Where SHAREID is the ID of the share created earlier and IDENT is the method that the File Share Service should use to authenticate a share user or instance. The IDENTKEY varies depending on what identifying method you choose as IDENT: 

  -  cert - use this to authenticate an instance through TLS certificates. With this, use the TLS identity as the IDENTKEY. 

 > Note: The gluster_native driver only supports cert. 

  -  ip - use this to authenticate an instance through its IP address.
  -  user - use this to authenticate by user or group name. 

For example, to provide share access to all instances using the TLS identity COMMONNAME, run: 

       # manila access-allow 3579639b-cf31-4c95-883b-35b83e96a111 cert COMMONNAME

To deny access to the share, you need to delete the setting granting a specific user or instance with access to the share: 

       # manila access-deny SHAREID ACCESSID

Replace ACCESSID with the ID of the access setting you want to remove. For example, to remove the share access you configured earlier:

 To create a snapshot with the name SNAPNAME: 

      # manila snapshot-create --name SNAPNAME SHAREID

 
 To delete a snapshot, use its snapshot ID (SNAPID): 

      # manila snapshot-delete  SNAPID
















