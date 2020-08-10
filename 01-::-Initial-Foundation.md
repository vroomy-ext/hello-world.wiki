# Initial Foundation

## Init func ([1cebbff](https://github.com/vroomy-ext/hello-world/commit/1cebbffe60240b0972e0063371b637fddb9b230d))
The first function we need for our `plugin` is `Init`. This will be called by `vroomy` during the `plugin` initialization process. `Init` is where we will initialize any dependencies we may have for this `plugin`. Because we have no yet introduced a controller, our `Init` func can be empty for the time being.

```go
package main

// Init will be called by vroomy on initialization
func Init(env map[string]string) (err error) {
	// Plugin initialization occurs here
	return
}
```

## Load func ([c7288d7](https://github.com/vroomy-ext/hello-world/commit/c7288d783a0595abc919884f31ead3b9611d6ca9))
Once all `plugins` have been initialized, `Load` is called for all plugins. This process allows other plugins running on the `vroomy` instance to be referenced. 

Before implementing `Load`, import for `vroomy common` must be added
*Note: Your IDE utilities should auto-populate these changes*
```go
package main
import "github.com/vroomy/common"
```

Since our plugin does not depend on any other plugins, we can implement an empty func
```go
// Load will be called by vroomy after plugin initialization
func Load(p common.Plugins) (err error) {
	// Referencing other plugins occurs here
	return
}
```

## Backend func ([ffd9091](https://github.com/vroomy-ext/hello-world/commit/ffd9091d6ee99a6d3cca7d12dddd80a5dfdd9dca))
Exposing a `Backend` func will allow other plugins to reference underlying controller for the plugin.

```go
// Backend returns the underlying backend to the plugin
func Backend() interface{} {
	// Currently our plugin does not yet have a controller to reference, return nil
	return nil
}
```

## Close func ([d7a3055](https://github.com/vroomy-ext/hello-world/commit/d7a30554c778ff4bdda59148fad35c94fc90012c))
`Close` is called for every plugin when `vroomy` shuts down. This allows the plugin to safely close any of it's dependencies before the server process ends.

```go
// Close will close the plugin
func Close() (err error) {
	// Currently our plugin does not yet have a controller to close, return nil
	return nil
}
```

## Go mod ([95a1acf](https://github.com/vroomy-ext/hello-world/commit/95a1acfdf9766591bc4083468b809e774f992ac8))
Now that we've gotten our initial foundation setup. It's a good idea to setup `go mod` for this plugin.

```bash
go mod init
# OUTPUT: go: creating new go.mod: module github.com/vroomy-ext/hello-world
```

```bash
go get github.com/vroomy/common
# OUTPUT: go: github.com/vroomy/common upgrade => v0.1.2
```