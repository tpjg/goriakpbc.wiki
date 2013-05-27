The connection parameters for connecting to Riak are setup when a new client is initialized. A connection to Riak can be a single connection, or a pool of connections. This is to allow multiple goroutines to access Riak simultaneously, this is especially advantageous if some goroutines use longer running operations (like MapReduce) while others are constantly trying to insert new data or read existing data.

The connection is always to a single IP address. To distribute the requests among multiple Riak nodes it is recommended to use a solution like HA Proxy. For an example how to configure HA Proxy, please see this gist: https://gist.github.com/1507077

The example below initializes the default client using 5 connections to the Protocol Buffers interface of Riak:

```go
package main

import (
	"fmt"
	"github.com/tpjg/goriakpbc"
)

func main() {
	err := riak.ConnectClientPool("127.0.0.1:8087", 5)
	if err != nil {
		fmt.Println("Cannot connect, is Riak running?")
		return
	}

```

### Simultaneous connections to different clusters

If your application is communicating with different clusters it can instantiate several riak.Client instances and use those rather then the (shared) default Riak client. See the example below.

```go
package main

import (
	"fmt"
	"github.com/tpjg/goriakpbc"
)

func main() {
	client := riak.NewPool("127.0.0.1:8087", 5)
	// to use a single connection only, use:
	// client := riak.New("127.0.0.1:8087")
	err := client.Connect()
	if err != nil {
		fmt.Println("Cannot connect to local Riak, is Riak running?")
		return
	}

	otherclient := riak.NewPool("192.168.1.1:8087", 5)

```
