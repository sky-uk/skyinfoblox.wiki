Name Server Group for authoritative zones is used to manage name server groups for authoritative zones in Infoblox.


## Using the library

### Import 

Import the relevant part of the package to use Name Server Groups for authoritative zones.

```
import (
    "github.com/sky-uk/skyinfoblox/api/nsgroupauth"
)
```

### Get a list of all Name Server Groups

```
    api := nsgroupauth.NewGetAll()
    err := client.Do(api)
    if err != nil {
        log.Fatal(err)
    }

    responseObject := *api.ResponseObject().(*[]nsgroupauth.NSGroupAuth)
```

### Get a Name Server Group

```
    returnFields := []string{"comment", "external_primaries", "external_secondaries", "grid_primary", "grid_secondaries", "is_grid_default", "name", "use_external_primary"}

    api := nsgroupauth.NewGet(reference, returnFields)
    err := client.Do(api)
    if err != nil {
        log.Fatal(err)
    }

    responseObject := *api.ResponseObject().(*nsgroupauth.NSGroupAuth)
```

### Create a Name Server Group

```
    nameServerGroup := nsgroupauth.NSGroupAuth{
        ...
    }

    api := nsgroupauth.NewCreate( nameServerGroup )
    err := client.Do(api)
    if err != nil {
        log.Fatal(err)
    }

    // Response from create is an Infoblox object reference
    responseObject := *api.ResponseObject().(*string)
```

### Update a Name Server Group

```
    returnFields := []string{"comment", "external_primaries", "external_secondaries", "grid_primary", "grid_secondaries", "is_grid_default", "name", "use_external_primary"}

    nameServerGroup := nsgroupauth.NSGroupAuth{
        ...
    }

    api := nsgroupauth.NewUpdate( nameServerGroup, returnFields)
    err := client.Do(api)
    if err != nil {
        log.Fatal(err)
    }

    responseObject := *api.ResponseObject().(*nsgroupauth.NSGroupAuth)
```


### Delete a Name Server Group

```
    api := nsgroupauth.NewDelete( reference )
    err := client.Do(api)
    if err != nil {
        log.Fatal(err)
    }
```


## Using the CLI


### Get a list of all Name Server Groups

```
$ ./skyinfoblox-cli nsgroup-auth-show-all
```

### Get a Name Server Group

```
$ ./skyinfoblox-cli nsgroup-auth-show -ref nsgroup/ZG5zLd5zXcdyb2VwJGukLXRlc3OtZ3JEdXQ:example-ns-group
```

### Create a Name Server Group

The following options may be used when creating a Name Server Group:

- name (Required, Default: none, name of the Name Server Group).
- comment (Optional, Default: none, a comment to be assigned to the name server group).
- grid-default (Optional, Default: false, whether this group should be the grid default name server group).
- use-external-primary (Optional, Default: false, whether to use an external primary or not. In practice this isn't useful unless an external primary is defined which isn't currently supported by the cli).

```
$ ./skyinfoblox-cli -debug nsgroup-auth-create -name example-ns-group -comment 'A Name Server Group Example' 
```

### Update a Name Server Group

An update must be made against the object's reference. It is only necessary to specify the desired options. 
```
$ ./skyinfoblox-cli -debug nsgroup-auth-update -comment 'A Name Server Group Example - Updated' -name example-ns-group-updated -ref nsgroup/ZG5zLd5zXcdyb2VwJGukLXRlc3OtZ3JEdXQ:example-ns-group
```

### Delete a Name Server Group

A delete must be made against the object's reference.

```
$ ./skyinfoblox-cli -debug nsgroup-auth-delete -ref nsgroup/ZG5zLm5zX2dyb3VwJGV4YW1wbGUtZ3JvdXAtdXBkYXRlZA:example-ns-group-updated
```