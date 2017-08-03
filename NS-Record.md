NS Record is used to mange Name Server records.

## Using the library

### Import 

To use the Admin Group import relevant part of the package.
```
import (
    "github.com/sky-uk/skyinfoblox/api/records/nameserver"
)
```

### Get a list of all Records
```
    api := nameserver.NewGetAll()
    err := client.Do(api)
    if err != nil {
        log.Fatal(err)
    }

    nameServerRecords := api.ResponseObject().(*[]nameserver.NSRecord))
```

### Get a Record
```
   returnFields := []string{"name", "nameserver", "view", "addresses"}

    api := nameserver.NewGet(reference, returnFields)
    err := client.Do(api)
    if err != nil {
        log.Fatal(err)
    }

    nameServerRecord := *api.ResponseObject().(*nameserver.NSRecord)
```

### Create a Record
```
    newNSRecord := nameserver.NSRecord{
        ...
    }

    api := nameserver.NewCreate( newNSRecord )
    err := client.Do(api)
    if err != nil {
        log.Fatal(err)
    }

    nameServerReference := api.ResponseObject().(*string)
```

### Update a Record
```
    returnFields := []string{"name", "nameserver", "view", "addresses"}
    updateNSRecord := {
        ...
    }

    api := nameserver.NewUpdate(updateNSRecord, returnFields)
    err := client.Do(api)
    if err != nil {
        log.Fatal(err)
    }

    updatedNSRecord := api.ResponseObject().(*nameserver.NSRecord)
```
### Delete a Record
```
    api := nameserver.NewDelete( reference )
    err := client.Do(api)
    if err != nil {
        log.Fatal(err)
    }
```
## Using the CLI

### Get a list of all Records

### Get a Record

### Create a Record

### Update a Record

### Delete a Record