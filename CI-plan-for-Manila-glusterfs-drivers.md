## common requirements

-   test tempest deployment
-   basic customization for [devstack-plugin-glusterfs](https://github.com/stackforge/devstack-plugin-glusterfs)
-   tempest rules

## glusterfs requirements

-   devstack ganesha plugin

## glusterfs-native requirements

-   ssl specific customization for devstack-plugin-glusterfs
-   tempest test cases for cert based access type; on guest:
    -   inject certificate
    -   install gluster client
-   scenario test: implement certificate injection for test image
