# Handling Forward zones


## Using the library

### Import

```
import (
    "github.com/sky-uk/skyinfoblox/api/admingroup"
)
```


### Get a list of all Forward Zones

```
  api := zoneforward.NewGetAll()
  err := client.Do(api)
  if err != nil {
    // handle error...
  }
  zones := *api.ResponseObject().(*[]zoneforward.ZoneForward)
```


### Get a Zone

```
  // this is the complete list of fields
  // you can query
  returnFields := []string{
	"address",
	"comment",
	"disable",
	"display_domain",
	"dns_fqdn",
	"forward_to",
	"forwarders_only",
	"forwarding_servers",
	"fqdn",
	"locked_by",
	"mask_prefix",
	"parent",
	"prefix",
	"using_srg_associations",
	"view",
	"zone_format",
}

  api := zoneforward.NewGet(ref, returnFields)
  err := client.Do(api)
  if err != nil {
    // handle error...
  }
  zone := *api.ResponseObject().(*zoneforward.ZoneForward)
```


### Create a Zone

```
  newZone := zoneforward.ZoneForward{
  }
  api := zoneforward.NewCreate(zone)
  err := client.Do(api)
  if err == nil {
    newZoneRef = api.ResponseObject().(string)
  }

```


### Update a Zone

```
  zoneToUpdate := zoneforward.ZoneForward{
  }
  returnFields := []string{"address","comment","fqdn",...}
  api := zoneforward.NewUpdate(zoneToUpdate, returnFields)
  err := client.Do(api)
  if err == nil {
    updatedZone := *api.ResponseObject().(*zoneforward.ZoneForward)
  }
```


### Delete a Zone

```
  api := zoneforward.NewDelete(zoneForwardDeleteReference)
  err := client.Do(api)
```


## Using the CLI

These are the cli commands to handle forward zones:

*    zoneforward-create
*    zoneforward-delete
*    zoneforward-show
*    zoneforward-show-all
*    zoneforward-update

Issuing skyinfoblox-cli <cmd> an helper message on specific command parameters is printed out.