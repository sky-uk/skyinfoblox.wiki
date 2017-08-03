NS Record is used to mange Name Server records.

## Using the library

### Import 

To use the Admin Group import relevant part of the package.
```
import (
    "github.com/sky-uk/skyinfoblox/api/records/nameserver"
)
```

### Get a list of all NS Records
```
    api := nameserver.NewGetAll()
    err := client.Do(api)
    if err != nil {
        log.Fatal(err)
    }

    nameServerRecords := api.ResponseObject().(*[]nameserver.NSRecord))
```

### Get a NS Record
```
   returnFields := []string{"name", "nameserver", "view", "addresses"}

    api := nameserver.NewGet(reference, returnFields)
    err := client.Do(api)
    if err != nil {
        log.Fatal(err)
    }

    nameServerRecord := *api.ResponseObject().(*nameserver.NSRecord)
```

### Create a NS Record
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

### Update a NS Record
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
### Delete a NS Record
```
    api := nameserver.NewDelete( reference )
    err := client.Do(api)
    if err != nil {
        log.Fatal(err)
    }
```
## Using the CLI

### Get a list of all NS Records
```
$ ./skyinfoblox-cli records-show-all -ns
```

The following option must be used when listing all NS records:
* ns (Required, Default: none, flag used to specify that we want NS records)



### Get a NS Record

```
$ ./skyinfoblox-cli record -ref record:ns/ZG5zLmJpbmRfbnMkLl9kZWZhdWx0LmNvbS5wYWFzMy10ZXN0aW5nLi5ub25wcmRpYnhkbnMwMS5ic2t5Yi5jb20:ns1.example.com/example.com/default -type ns

The following options must be used when showing a NS record:
* ref (Required, Default: none, unique reference to the Infoblox NS object we want to show)
* type (Required, Default: none, type of record we want to show. In all cases `ns`)
```

### Create a NS Record

```
$ ./skyinfoblox-cli record-ns-create -name example.com -nameserver ns1.example.com -view default -addresses 192.168.0.1,192.168.0.2
```

The following options are available when creating a NS record:
* name (Required: Default: none, name of the zone where the NS record should reside)
* nameserver (Required: Default: none, the FQDN of the name server record)
* view (Optional: Default: default, the name of the DNS view where the record resides)
* addresses (Required: Default: none, a comma separated list of IP addresses the for the nameserver) 

Note: PTR records are automatically created for addresses. The option is hard coded in the cli.

### Update a NS Record

```
./skyinfoblox-cli record-ns-update -ref record:ns/ZG5zLmJpbmRfbnMkLl9kZWZhdWx0LmNvbS5wYWFzLXRlc3RpbmcuLm5zMS5wYWFzLXRlc3RpbmcuY29t:ns1.example.com/example.com/default -nameserver ns2.example.com -addresses 192.168.1.1,192.168.1.2
```

Options as per create. The `name` option may not be updated.
Note: PTR records are automatically created for addresses. The option is hard coded in the cli.

### Delete a NS Record

```
./skyinfoblox-cli record-ns-delete -ref record:ns/ZG5zLmJpbmRfbnMkLl9kZWZhdWx0LmNvbS5wYWFzLXRlc3RpbmcuLm5zMi5leGFtcGxlLmNvbQ:ns2.example.com/example.com/default
```