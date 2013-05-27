In Riak all data is stored in a bucket. Buckets can have several properties, like the number of replicas for objects in that bucket and whether siblings are allowed. The example below prints and then changes these properties.

```go
bucket, err := riak.NewBucket("testbucket")
fmt.Printf("Objects in this bucket are replicated %v times\n", bucket.NVal())
if bucket.AllowMult() {
    fmt.Println("Siblings are allowed in this bucket")
} else {
    fmt.Println("Siblings are not allowed in this bucket")
}

bucket.SetNVal(2)         // Set n_val to 2, so objects get replicated two times
bucket.SetAllowMult(true) // Allow siblings


// Or if the application instantiated it's own riak.Client connection called "client":
bucket, err := client.NewBucket("testbucket")
```

All access to objects in Riak (except when using the Document Models ORM) is through the riak.RObject struct, very similar to how the riak-client for Ruby from Basho works (https://github.com/basho/riak-ruby-client). To access an object the bucket where the object will be stored or retrieved must be used. In the examples below "bucket" is an initialized riak.Bucket struct like above.

Creating a new object and storing it:
```go
obj := bucket.NewObject("key_of_new_object")
obj.ContentType = "text/plain"
obj.Data = []byte("some text data")
err := obj.Store()
```

To create an object and have Riak assign a key simply supply an empty string:
```go
obj := bucket.NewObject("")
obj.ContentType = "text/plain"
obj.Data = []byte("some text data")
err := obj.Store()
fmt.Printf("Key of newly stored object = %v\n", obj.Key())
```

Retrieving an object and deleting it:
```go
obj, err := bucket.Get("key_of_object")
err = obj.Destroy()
```

Deleting an object directly without retrieving it first:
```go
err = bucket.Delete("key_of_object")
```

Retrieving or deleting objects without creating a riak.Bucket object first:
```go
obj, err := riak.GetFrom("bucketname", "key_of_object")

err = riak.DeleteFrom("bucketname", "key_of_object")
```

## Siblings

When a bucket allows for multiple values (AllowMult=true) then writes to the database may result in an object having multiple values, called Siblings in Riak. Otherwise Riak will use a "Last Write Wins" approach. If an object is retrieved with Siblings then these will be available through the Siblings slice of the RObject. Each Sibling has it's own Data and ContentType, as well as Links, Meta-data and Indexes. Use the Conflict function to determine if an object has Siblings.

```go
obj, err := bucket.Get("key_of_object")
if obj.Conflict() {
    fmt.Println("Object has multiple values or siblings:")
    for _, sibling := range obj.Siblings {
        fmt.Printf("[%v] = %v\n", sibling.ContentType, sibling.Data)
    }
} else {
    fmt.Println("Object has a single value:")
    fmt.Printf("[%v] = %v\n", obj.ContentType, obj.Data)
}
```

It is up to the application to resolve any conflicts and populate an objects ContentType and Data before storing it back to Riak.

## Metadata

In Riak an object can have a list of metadata (http://docs.basho.com/riak/latest/references/appendices/concepts/Keys-and-Objects/), this is accessible as a map[string]string; see the example below:
```go
	// Create object
	obj := bucket.NewObject("key_of_new_object")
	obj.ContentType = "text/plain"
	obj.Data = []byte("some text")
	// Add metadata
	obj.Meta["test"] = "something"
	err := obj.Store()
```