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
$ 
```

### Get a Name Server Group

```
$ 
```

### Create a Name Server Group

The following options may be used when creating a Name Server Group:

- name (Required, Default: none, name of the Name Server Group).
- comment (Optional, Default: none, a comment to be assigned to the name server group).


NOTE: CLI only supports one item in each list.

```
$ 
```

### Update a Name Server Group

An update must be made against the object's reference. 

```
$ 
```

### Delete a Name Server Group

A delete must be made against the object's reference.

```
$ 
```