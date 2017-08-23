NSGroup Delegation is used to manage Name Server Groups for delegated zones.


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