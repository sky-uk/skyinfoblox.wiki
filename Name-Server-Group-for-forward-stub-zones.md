Name Server Group for forward/stub zones is used to manage Name Server Groups for forward/stub zones in Infoblox.


## Using the library

### Import 

Import the relevant part of the package to use Name Server Groups for forward/stub zones.

```
import (
    "github.com/sky-uk/skyinfoblox/api/nsgroupfwdstub"
)
```

### Get a list of all Name Server Groups

```
    api := nsgroupfwdstub.NewGetAll()
    err := client.Do(api)
    if err != nil {
        log.Fatal(err)
    }

    responseObject := *api.ResponseObject().(*[]nsgroupfwdstub.NSGroupFwdStub)
```

### Get a Name Server Group

```
    api := nsgroupfwdstub.NewGet( reference, nsgroupfwdstub.RequestReturnFields )
    err := client.Do(api)
    if err != nil {
        log.Fatal(err)
    }

    responseObject := *api.ResponseObject().(*nsgroupfwdstub.NSGroupFwdStub)
```

### Create a Name Server Group

```
    nameServerGroup := nsgroupfwdstub.NSGroupFwdStub{
        ...
    }

    api := nsgroupfwdstub.NewCreate( nameServerGroup )
    err := client.Do(api)
    if err != nil {
        log.Fatal(err)
    }

    // Response from create is an Infoblox object reference
    responseObject := *api.ResponseObject().(*string)
```

### Update a Name Server Group

```
    nameServerGroup := nsgroupfwdstub.NSGroupFwdStub{
        ...
    }

    api := nsgroupfwdstub.NewUpdate( nameServerGroup, nsgroupfwdstub.RequestReturnFields)
    err := client.Do(api)
    if err != nil {
        log.Fatal(err)
    }

    responseObject := *api.ResponseObject().(*nsgroupfwdstub.NSGroupFwdStub)
```


### Delete a Name Server Group

```
    api := nsgroupfwdstub.NewDelete( reference )
    err := client.Do(api)
    if err != nil {
        log.Fatal(err)
    }
```


## Using the CLI


### Get a list of all Name Server Groups

```
$ ./skyinfoblox-cli nsgroup-fwd-stub-show-all
```

### Get a Name Server Group

```
$ ./skyinfoblox-cli nsgroup-fwd-stub-show -ref nsgroup:forwardstubserver/oc5zLm5zX2dyb3VwJGV4SW1wbGUtbnxtZ3JvdX3:example-ns-group
```

### Create a Name Server Group

The following options may be used when creating a Name Server Group:

- name (Required, Default: none, name of the Name Server Group).
- comment (Optional, Default: none, a comment to be assigned to the name server group).
- ext-server-name (Required, Default: none, the FQDN of the external server).
- ext-server-ip (Required, Default: none, the IP of the external server). 

The `ext-server-name` and `ext-server-ip` should refer to the same DNS server. The cli only supports one external server.

```
$ ./skyinfoblox-cli nsgroup-fwd-stub-create -name example-ns-group -comment 'An example of a forward/stub name server group' -ext-server-name ns1.example.com -ext-server-ip 192.168.0.4
```

### Update a Name Server Group

An update must be made against the object's reference. Both the `ext-server-name` and `ext-server-ip` must both be specified if changing the external server details.  

```
$  ./skyinfoblox-cli nsgroup-fwd-stub-update -ref nsgroup:forwardstubserver/oc5zLm5zX2dyb3VwJGV4SW1wbGUtbnxtZ3JvdX3:example-ns-group -name example-ns-group-updated -comment 'An example of a forward/stub name server group - updated' -ext-server-name ns2.example.com -ext-server-ip 192.168.0.3
```

### Delete a Name Server Group

A delete must be made against the object's reference.

```
$ ./skyinfoblox-cli nsgroup-fwd-stub-update -ref nsgroup:forwardstubserver/oc5zLm5zX2dyb3VwJGV4SW1wbGUtbnxtZ3JvdX3:example-ns-group-updated 
```