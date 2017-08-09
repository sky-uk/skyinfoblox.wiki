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

### Create a Zone

### Update a Zone

### Delete a Zone

## Using the CLI

### Get a list of all Zones

### Get a Zone

### Create a Zone

### Update a Zone

### Delete a Zone