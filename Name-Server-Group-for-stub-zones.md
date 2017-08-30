Name Server Group for stub zones is used to manage Name Server Groups for stub zones in Infoblox.


## Using the library

### Import 

Import the relevant part of the package to use Name Server Groups for stub zones.

```
import (
    "github.com/sky-uk/skyinfoblox/api/nsgroupstub"
)
```

### Get a list of all Name Server Groups

```
    api := nsgroupstub.NewGetAll()
    err := client.Do(api)
    if err != nil {
        log.Fatal(err)
    }

    responseObject := *api.ResponseObject().(*[]nsgroupstub.NSGroupStub)
```

### Get a Name Server Group

```
    api := nsgroupstub.NewGet( reference, nsgroupstub.RequestReturnFields )
    err := client.Do(api)
    if err != nil {
        log.Fatal(err)
    }

    responseObject := *api.ResponseObject().(*nsgroupstub.NSGroupStub)
```

### Create a Name Server Group

```
    nameServerGroup := nsgroupstub.NSGroupStub{
        ...
    }

    api := nsgroupstub.NewCreate( nameServerGroup )
    err := client.Do(api)
    if err != nil {
        log.Fatal(err)
    }

    // Response from create is an Infoblox object reference
    responseObject := *api.ResponseObject().(*string)
```

### Update a Name Server Group

```
    nameServerGroup := nsgroupstub.NSGroupStub{
        ...
    }

    api := nsgroupstub.NewUpdate( nameServerGroup, nsgroupstub.RequestReturnFields)
    err := client.Do(api)
    if err != nil {
        log.Fatal(err)
    }

    responseObject := *api.ResponseObject().(*nsgroupstub.NSGroupStub)
```


### Delete a Name Server Group

```
    api := nsgroupstub.NewDelete( reference )
    err := client.Do(api)
    if err != nil {
        log.Fatal(err)
    }
```


## Using the CLI


### Get a list of all Name Server Groups

```
$ ./skyinfoblox-cli nsgroup-stub-show-all
```

### Get a Name Server Group

```
$ ./skyinfoblox-cli nsgroup-stub-show -ref nsgroup:stubmember/1G5zLm5zX2dyb3VwJGV3YW1WWbGUobnMtZ3LvdgA:example-ns-group
```

### Create a Name Server Group

The following options may be used when creating a Name Server Group:

- name (Required, Default: none, name of the Name Server Group).
- comment (Optional, Default: none, a comment to be assigned to the name server group).
- fqdn (Required, Default: none, the FQDN of a grid member. The cli only supports one grid member.)

```
$ ./skyinfoblox-cli nsgroup-stub-create -name example-ns-group -comment 'Example comment' -fqdn grid-member01.example.com
```

### Update a Name Server Group

An update must be made against the object's reference. It is only necessary to specify the desired options. 

```
$  ./skyinfoblox-cli nsgroup-stub-update -ref nsgroup:stubmember/1G5zLm5zX2dyb3VwJGV3YW1WWbGUobnMtZ3LvdgA:example-ns-group  -name example-ns-group-update -comment 'Example of an updated comment' -fqdn grid-member02.example.com
```

### Delete a Name Server Group

A delete must be made against the object's reference.

```
$ ./skyinfoblox-cli nsgroup-stub-delete -ref nsgroup:stubmember/1GzLm5zX2dyb3VwJGV3YW1WWbGUobnMtZ3LvdgA:example-ns-group
```