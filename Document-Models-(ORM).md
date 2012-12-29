Document Models, commonly referred to as ORM (Object-Relational Mapping) in other database drivers, maps Go structs to an object in Riak and supports links between objects. This is done by parsing the JSON data from an object in Riak and mapping it to a struct's fields. 

The library allows for easy integration of a Go application into a project that also uses Ruby (on Rails) with the "ripple" gem (https://github.com/basho/ripple). To enable easy integration with Ruby/ripple projects the struct "tag" feature of Go is used to get around the naming convention differences between Go and Ruby (Uppercase starting letter required for export versus Uppercase being constants and typically CamelCase versus snake_case). Also it stores the model/struct name as _type in Riak just like ripple does.

For example the following Ruby/Ripple class:
```ruby
    class Device
      include Ripple::Document
      property :ip, String
      property :description, String
      property :download_enabled, Boolean
    end
```
can be mapped to the following Go struct:
```go
    type Device struct {
        DownloadEnabled  bool    "download_enabled"
        Ip               string  "ip"
        Description      string  "description"
        riak.Model
    }
```
Note that it is required to have an (anonymous) riak.Model field. If the riak.Model field is an anonymous field this has the benefit that the functions like "Save" or "SaveAs" can be called directly as in the example below.

This example initializes a document model, sets the fields and saves it to Riak:
```go
client := riak.New("127.0.0.1:8087")
err := client.Connect()
var dev Device 
err = client.New("devices", "", &dev)
dev.DownloadEnabled = true
dev.Ip = "192.168.1.10"
dev.Description = "Some device"
err = dev.Save
fmt.Printf("Device saves as: %v\n", dev.Key())
```

This example loads an existing model, changes a field and saves it under a different key:
```go
var dev Device 
err = client.Load("devices", "key", &dev)
dev.Description = "Some other device"
err = dev.SaveAs("other_key")
```

