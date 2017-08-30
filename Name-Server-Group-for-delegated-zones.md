Name Server Group Delegation is used to manage Name Server Groups for delegated zones in Infoblox.


## Using the library

### Import 

Import the relevant part of the package to use Name Server Groups for delegated zones.

```
import (
    "github.com/sky-uk/skyinfoblox/api/nsgroupdelegation"
)
```

### Get a list of all Name Server Groups

```
    api := nsgroupdelegation.NewGetAll()
    err := client.Do(api)
    if err != nil {
        log.Fatal(err)
    }

    responseObject := *api.ResponseObject().(*[]nsgroupdelegation.NSGroupDelegation)
```

### Get a Name Server Group

```
    returnFields := []string{"comment", "name", "delegate_to"}

    api := nsgroupdelegation.NewGet(reference, returnFields)
    err := client.Do(api)
    if err != nil {
        log.Fatal(err)
    }

    responseObject := *api.ResponseObject().(*nsgroupdelegation.NSGroupDelegation)
```

### Create a Name Server Group

```
    nameServerGroup := nsgroupdelegation.NSGroupDelegation{
        ...
    }

    api := nsgroupdelegation.NewCreate( nameServerGroup )
    err := client.Do(api)
    if err != nil {
        log.Fatal(err)
    }

    // Response from create is an Infoblox object reference
    responseObject := *api.ResponseObject().(*string)
```

### Update a Name Server Group

```
    returnFields := []string{"comment", "name", "delegate_to"}

    nameServerGroup := nsgroupdelegation.NSGroupDelegation{
        ...
    }

    api := nsgroupdelegation.NewUpdate( nameServerGroup, returnFields)
    err := client.Do(api)
    if err != nil {
        log.Fatal(err)
    }

    responseObject := *api.ResponseObject().(*nsgroupdelegation.NSGroupDelegation)
```


### Delete a Name Server Group

```
    api := nsgroupdelegation.NewDelete( reference )
    err := client.Do(api)
    if err != nil {
        log.Fatal(err)
    }
```


## Using the CLI


### Get a list of all Name Server Groups

```
$ ./skyinfoblox-cli nsgroup-delegation-show-all
```

### Get a Name Server Group

```
$ ./skyinfoblox-cli nsgroup-delegation-show -ref nsgroup:delegation/ZG5zLm5zX2dyb3VwJGV4YW1wbGUtbmFtZS1zZXJ2ZXItZ3JvdXA:example-name-server-group
```

### Create a Name Server Group

The following options may be used when creating a Name Server Group:

- name (Required, Default: none, name of the Name Server Group).
- comment (Optional, Default: none, a comment to be assigned to the name server group).
- delegate-to-name (Required, Default: none, the name of the name server to delegate to).
- delegate-to-ip (Required, Default: none, the IP address of the name server to delegate to).

NOTE: CLI only supports one server to delegate to.

```
$ ./skyinfoblox-cli nsgroup-delegation-create -name example-name-server-group -comment 'An example of a name server group for delegations' -delegate-to-name ns1.example.com -delegate-to-ip 192.168.100.3
```

### Update a Name Server Group

An update must be made against the object's reference. When specifying delegate-to-name the delegate-to-ip must also be specified and vice versa. It is only necessary to specify the desired options. 

```
$ ./skyinfoblox-cli nsgroup-delegation-update -ref nsgroup:delegation/ZG5zLm5zX2dyb3VwJGV4YW1wbGUtbmFtZS1zZXJ2ZXItZ3JvdXA:example-name-server-group  -name example-name-server-group-update -comment 'An example of a name server group for delegations - updated' -delegate-to-name ns2.example.com -delegate-to-ip 192.168.101.3
```

### Delete a Name Server Group

A delete must be made against the object's reference.

```
$ ./skyinfoblox-cli nsgroup-delegation-delete -ref nsgroup:delegation/ZG5zLm5zX2dyb3VwJGV4YW1wbGUtbmFtZS1zZXJ2ZXItZ3JvdXA:example-name-server-group
```