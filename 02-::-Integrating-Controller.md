# Integrating Controller

## Add `controller` to `go.mod` ([426d5cf](https://github.com/vroomy-ext/hello-world/commit/426d5cffdb7f34ea88cb5ee1ed3a712983f9a036))

The `controller` we will be using is `github.com/gdbu/hello-world`, so we can start by adding the `controller` to our `go mod`.

```
% go get github.com/gdbu/hello-world
# OUTPUT: go: downloading github.com/gdbu/hello-world v0.1.0
# OUTPUT: go: github.com/gdbu/hello-world upgrade => v0.1.0
```

## Initialize `controller` ([02d7322](https://github.com/vroomy-ext/hello-world/commit/02d7322d69b6ad33c0beb13ca55ceb2d3e97a66b))
Now that our `controller` has been added to `go mod`, we can initialize the controller on start-up.

```go
package main

import (
	"fmt"

	helloworld "github.com/gdbu/hello-world"
	"github.com/vroomy/common"
)

var hw *helloworld.Controller

// Init will be called by vroomy on initialization
func Init(env map[string]string) (err error) {
	// Get the data directory from the enviroment
	dataDir := env["dataDir"]

	// Initialize hello world controller
	if hw, err = helloworld.New(dataDir); err != nil {
		err = fmt.Errorf("error initializing hello world controller: %v", err)
		return
	}

	return
}
```

## Add `controller` to `Backend` call ([4da852d](https://github.com/vroomy-ext/hello-world/commit/4da852d5f1bcc2f535ce013917cf7ae8c7e872fc))
The controller reference then should be applied to the `Backend` func

```go
// Backend returns the underlying backend to the plugin
func Backend() interface{} {
	// Return hello world controller
	return hw
}
```

## Close `controller` when `Close` is called ([cc51201](https://github.com/vroomy-ext/hello-world/commit/cc51201789e73a4f7bfb47ee606c2d3e765908e5))
Additionally, we should ensure the `controller` is properly closed when the `plugin` is closed.

```go
// Close will close the plugin
func Close() (err error) {
	// Currently our plugin does not yet have a controller to close, return nil
	return hw.Close()
}
```