Name Server Group for forwarding is used to manage Name Server Groups for forwarding zones.


## Using the library

### Import 

Import the relevant part of the package to use Name Server Groups for forwarding zones.

```
import (
    "github.com/sky-uk/skyinfoblox/api/nsgroupfwd"
)
```

### Get a list of all Name Server Groups

```
    api := nsgroupfwd.NewGetAll()
    err := client.Do(api)
    if err != nil {
        log.Fatal(err)
    }

    responseObject := *api.ResponseObject().(*[]nsgroupfwd.NSGroupFwd)
```

### Get a Name Server Group

```
    api := nsgroupfwd.NewGet( reference, nsgroupfwd.RequestReturnFields )
    err := client.Do(api)
    if err != nil {
        log.Fatal(err)
    }

    responseObject := *api.ResponseObject().(*nsgroupfwd.NSGroupFwd)
```

### Create a Name Server Group

```
    nameServerGroup := nsgroupfwd.NSGroupFwd{
        ...
    }

    api := nsgroupfwd.NewCreate( nameServerGroup )
    err := client.Do(api)
    if err != nil {
        log.Fatal(err)
    }

    // Response from create is an Infoblox object reference
    responseObject := *api.ResponseObject().(*string)
```

### Update a Name Server Group

```
    nameServerGroup := nsgroupfwd.NSGroupFwd{
        ...
    }

    api := nsgroupfwd.NewUpdate( nameServerGroup, nsgroupfwd.RequestReturnFields)
    err := client.Do(api)
    if err != nil {
        log.Fatal(err)
    }

    responseObject := *api.ResponseObject().(*nsgroupfwd.NSGroupFwd)
```


### Delete a Name Server Group

```
    api := nsgroupfwd.NewDelete( reference )
    err := client.Do(api)
    if err != nil {
        log.Fatal(err)
    }
```


## Using the CLI


### Get a list of all Name Server Groups

```
$ ./skyinfoblox-cli nsgroup-fwd-show-all
```

### Get a Name Server Group

```
$ ./skyinfoblox-cli nsgroup-fwd-show -ref nsgroup:forwardingmember/kG5zLs5za2dyb2VwJGc4YW1wbGUtbnMtZ3JvdXAtZndk:example-ns-group-fwd
```

### Create a Name Server Group

The following options may be used when creating a Name Server Group:

- name (Required, Default: none, name of the Name Server Group).
- comment (Optional, Default: none, a comment to be assigned to the name server group).


NOTE: CLI only supports one item in each list.

```
$ ./skyinfoblox-cli nsgroup-fwd-create -name example-ns-group-fwd -comment 'An example of a name server group for forward zones' -fwd-server-name grid-master.example.com -forwarders-only true -use-override-fwders true -ext-fwd-to-name ns1.example.com -ext-fwd-to-ip 192.168.0.4
```

### Update a Name Server Group

An update must be made against the object's reference. 

```
$  ./skyinfoblox-cli nsgroup-fwd-update -name example-ns-group-fwd-updated -comment 'An example of a name server group for forward zones -updated' -fwd-server-name grid-master.example.com -forwarders-only true -use-override-fwders true -ext-fwd-to-name ns2.example.com -ext-fwd-to-ip 192.168.10.4 -ref nsgroup:forwardingmember/kG5zLs5za2dyb2VwJGc4YW1wbGUtbnMtZ3JvdXAtZndk:example-ns-group-fwd
```

### Delete a Name Server Group

A delete must be made against the object's reference.

```
$ ./skyinfoblox-cli nsgroup-fwd-delete -ref nsgroup:forwardingmember/kG5zLs5za2dyb2VwJGc4YW1wbGUtbnMtZ3JvdXAtZndk:example-ns-group-fwd-updated
```