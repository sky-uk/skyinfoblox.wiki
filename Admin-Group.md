Admin Group is used to manage Infoblox Admin Groups.


## Using the library

### Import 

To use the Admin Group import relevant part of the package.

```
import (
    "github.com/sky-uk/skyinfoblox/api/admingroup"
)
```

### Get a list of all Admin Groups

```
    api := admingroup.NewGetAll()
    err := client.Do(api)
    if err != nil {
        log.Fatal(err)
    }

    adminGroups := api.ResponseObject().(*[]admingroup.IBXAdminGroupReference)
```

### Get an Admin Group

```
    returnFields := []string{"name", "comment".......}

    api := admingroup.NewGet(reference, returnFields)
    err := client.Do(api)
    if err != nil {
        log.Fatal(err)
    }

    adminGroup := *api.ResponseObject().(*admingroup.IBXAdminGroup)
```

### Create an Admin Group

```
    newAdminGroup := admingroup.IBXAdminGroup{
        ...
    }

    api := admingroup.NewCreate( newAdminGroup )
    err := client.Do(api)
    if err != nil {
        log.Fatal(err)
    }

    adminGroupReference := api.ResponseObject().(*string)
```

### Update an Admin Group

```
    returnFields := []string{"name", "comment".......}
    updateAdminGroup := admingroup.IBXAdminGroup{
        ...
    }

    api := admingroup.NewUpdate( updateAdminGroup, returnFields)
    err := client.Do(api)
    if err != nil {
        log.Fatal(err)
    }

    updatedAdminGroup := api.ResponseObject().(*admingroup.IBXAdminGroup)
```


### Delete an Admin Group

```
    api := admingroup.NewDelete( reference )
    err := client.Do(api)
    if err != nil {
        log.Fatal(err)
    }
```


## Using the CLI


### Get a list of all Admin Groups

```
$ ./skyinfoblox-cli admin-group-show-all
```

### Get an Admin Group

```
$ ./skyinfoblox-cli admin-group-show -ref admingroup/b25lLmFkbWluX2dyb3VwJC50ZXN0:example-admin-group
```

### Create an Admin Group

The following options may be used when creating an Admin Group:

- name (Required, Default: none, name of the Admin Group)
- comment (Optional, Default: none, a comment to be assigned to the Admin Group)
- super-user (Optional, Default: false, when given the Admin Group will be marked as a Super User group)
- disable (Optional, Default: false, when given the Admin Group is disabled)
- access-method (Optional, Default: "GUI,API,TAXII", a comma separated list of Access Methods. Valid methods are GUI, API, TAXII and CLOUD_API)
- email-addresses (Optional, Default: none, a comma separated list of email addresses to be assigned to the Admin Group)
- roles (Optional, Default: none, a comma separated list of roles to assign to this group)

```
$ ./skyinfoblox-cli -debug admin-group-create -name example-admin-group -access-method GUI,API,TAXII -comment 'An example comment' -roles 'DNS Admin','DHCP Admin' -email-addresses user01@example.com,user02@example.com -super-user
```

### Update an Admin Group

An update must be made against the object's reference. 

Note: If non-default options were used in the create these will be reverted to default, unless specified during the update.

```
$ ./skyinfoblox-cli admin-group-update -ref admingroup/b25lLmFkbWluX2dyb3VwJC5leGFtcGxl:example-admin-group -comment 'An updated comment'
```

### Delete an Admin Group

A delete must be made against the object's reference.

```
$ /skyinfoblox-cli admin-group-delete -ref admingroup/b25lLmFkbWluX2dyb3VwJC5leGFtcGxl:example-admin-group
```