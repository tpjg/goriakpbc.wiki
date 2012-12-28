In Riak all data is stored in a bucket. Buckets can have several properties, like the number of replicas for objects in that bucket and whether siblings are allowed. The example below prints and then changes these properties.

```go
// client is an initialized and connected riak.Client
bucket, err := client.Bucket("testbucket")
fmt.Printf("Objects in this bucket are replicated %v times\n", bucket.NVal())
if bucket.AllowMult() {
    fmt.Println("Siblings are allowed in this bucket")
} else {
    fmt.Println("Siblings are not allowed in this bucket")
}

bucket.SetNVal(2)         // Set n_val to 2, so objects get replicated two times
bucket.SetAllowMult(true) // Allow siblings
```

All access to objects in Riak (except when using the Document Models ORM) is through the riak.RObject struct, very similar to how the riak-client for Ruby from Basho works (https://github.com/basho/riak-ruby-client). To access an object the bucket where the object will be stored or retrieved must be created.

In the examples below "bucket" is an initialized riak.Bucket struct like above.

Creating a new object and storing it:
```go
obj := bucket.New("key_of_new_object")
obj.ContentType = "text/plain"
obj.Data = []byte("some text data")
err := obj.Store()
```

To create an object and have Riak assign a key simply supply an empty string:
```go
obj := bucket.New("key_of_new_object")
obj.ContentType = "text/plain"
obj.Data = []byte("some text data")
err := obj.Store()
fmt.Printf("Key of newly stored object = %v\n", obj.Key)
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
