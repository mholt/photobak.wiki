By implementing a client to a cloud service, you can enable Photobak to work with that service. Pull requests welcome!

Create a new package. Here's a template:

```go
// Package providername implements Provider Name access for photobak.
package providername

import (
	"encoding/gob"
	"flag"

	"github.com/mholt/photobak"
)

const (
	name  = "providername"
	title = "Provider Name"
)

func init() {
	// Allow accounts for this service to be configured from the command line
	var accounts photobak.StringFlagList
	flag.Var(&accounts, name, "Add a "+title+" account to the repository")

	photobak.RegisterProvider(photobak.Provider{
		Name:        name,
		Title:       title,
		Accounts:    func() []string { return accounts },
		Credentials: /* function to get credentials */,
		NewClient:   /* function to get new client */,
	})

	// Register the type(s) used to implement the photobak.Item
	// and photobak.Collection interfaces. They can actually be
	// the same concrete type if that works better with the API.
	// This is very important so your type can be stored in the DB.
	gob.Register(AlbumType{})
	gob.Register(PhotoType{})
}
```

As you can see, we've [registered the provider](https://godoc.org/github.com/mholt/photobak#Provider) type with Photobak. You'll need to write functions that return credentials for a given username and return an API client given some credentials. 

Then, you'll just have to:

- Implement the [photobak.Client](https://godoc.org/github.com/mholt/photobak#Client) interface. This is the type that will be used to interact with the cloud provider's API.
- Implement the [photobak.Collection](https://godoc.org/github.com/mholt/photobak#Collection) and [photobak.Item](https://godoc.org/github.com/mholt/photobak#Item) interfaces. These are mainly used for storage. A collection is like an album, and an item is like a photo or video.

You must ensure that all items can be accessed through a collection, even if the collection is fake. In other words, all photos/videos must belong to a collection in order for Photobak to archive them successfully.

Be sure to test thoroughly that your implementation is working. Have fun!