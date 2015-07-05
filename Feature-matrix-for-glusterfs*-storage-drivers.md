# Kilo

Explanation to the table below.

-    The *driver method* column lists the methods a storage driver can implement, according to [driver.py docs](http://docs.openstack.org/developer/manila/devref/share.html#the-manila-share-driver-module) (alas, it always documents the master branch so it's subject to change and we might get out of sync with it; I'd prefer to use, but don't know of Manila version specific versions of this document).
-    The *cli command* column gives the respective subcommand of *manila* command line client (ie. which triggers the given method). Note that the correspondence is partial -- some driver methods are invoked internally instead of having triggered by a command (or REST API call), some commands (REST API calls)(eg. quota related ones) are handled without calling into the driver.
    -   The special value *Liberty* means that the driver method of that row has appeared in Liberty cycle thus it's not relevant for a Kilo feature matrix.
-    The two latter colums represent the *glusterfs* and *glusterfs-native* storage drivers and the values specify the action taken in the backend.

How to interpret the table:

- In terms of testing: entries in the driver columns can be mapped to a testing task.
- In terms of development: driver methods which have respective cli command but the value is missing from a driver column can be interpreted as a case of incompleteness of the driver. (For those driver methods which don't have cli commands the situation is more complex and this table is not suitable for presenting driver status with respect to them.)


<table>
  <tr>
    <th>driver method</th>
    <th>cli command</th>
    <th>glusterfs</th>
    <th>glusterfs-native</th>
  </tr>
  <tr>
    <td>allocate_network</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>allow_access</td>
    <td>access-allow</td>
    <td>adding export (gluster-nfs or ganesha)</td>
    <td> adding CN to <code>auth.ssl-allow</code>
    </td>
  </tr>
  <tr>
    <td>check_for_setup_error</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>choose_share_server_ compatible_with_share</td>
    <td><em>Liberty</em>
    </td>
    <td><em>N/A</em></td>
    <td><em>N/A</em></td>
  </tr>
  <tr>
    <td>create_share</td>
    <td>create</td>
    <td><code>mkdir</code>
    </td>
    <td>grab a volume from pool</td>
  </tr>
  <tr>
    <td>create_share_from_snapshot</td>
    <td>create <code>--snapshot-id</code></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>create_snapshot</td>
    <td>snapshot-create</td>
    <td></td>
    <td>snapshot</td>
  </tr>
  <tr>
    <td>deallocate_network</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>delete_share</td>
    <td>delete</td>
    <td><code>rm -rf</code>
    </td>
    <td> volume delete &amp; <code>rm -rf</code>
    </td>
  </tr>
  <tr>
    <td>delete_snapshot</td>
    <td>snapshot-delete</td>
    <td></td>
    <td>snapshot delete</td>
  </tr>
  <tr>
    <td>deny_access</td>
    <td>access-deny</td>
    <td>removing export (gluster-nfs or ganesha)</td>
    <td> removing a CN from <code>auth.ssl-allow</code>
    </td>
  </tr>
  <tr>
    <td>do_setup</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>driver_handles_share_servers</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>ensure_share</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>extend_share</td>
    <td><em>Liberty</em>
    </td>
    <td><em>N/A</em></td>
    <td><em>N/A</em></td>
  </tr>
  <tr>
    <td>get_network_allocations_number</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>get_pool</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>get_share_server_pools</td>
    <td><em>Liberty</em>
    </td>
    <td><em>N/A</em></td>
    <td><em>N/A</em></td>
  </tr>
  <tr>
    <td>get_share_stats</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>manage_existing</td>
    <td>manage</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>setup_server</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>shrink_share</td>
    <td><em>Liberty</em>
    </td>
    <td><em>N/A</em></td>
    <td><em>N/A</em></td>
  </tr>
  <tr>
    <td>teardown_server</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>unmanage</td>
    <td>unmanage</td>
    <td></td>
    <td></td>
  </tr>
</table>
