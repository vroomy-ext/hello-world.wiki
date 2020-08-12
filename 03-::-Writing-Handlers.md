# Writing Handlers

## Add `httpserve` to `go.mod` ([080c4b2](https://github.com/vroomy-ext/hello-world/commit/080c4b2c272dedb418a18ccd990ab56f26837f70))
Our HTTP handlers will be using the `httpserve` library to handle the inbound requests. First things first is to add `httpserve` to `go mod`.
```
% go get github.com/Hatch1fy/httpserve
# OUTPUT: go: github.com/Hatch1fy/httpserve upgrade => v0.4.86
```

## Implement `New` handler ([726458e](https://github.com/vroomy-ext/hello-world/commit/726458e427cdae32ab0890db97bab240ad11bbca))
In order to create new Entries, we must create a handler for insertion. To maintain best practice, we should try to match the `handler` name with the `controller` method it's calling.

```go
// New is the handler for creating a new Entry
func New(ctx *httpserve.Context) (res httpserve.Response) {
	var (
		e   helloworld.Entry
		err error
	)

	// Parse request body as JSON
	if err = ctx.BindJSON(&e); err != nil {
		// Error parsing request body, return error
		err = fmt.Errorf("error parsing request body: %v", err)
		return httpserve.NewJSONResponse(400, err)
	}

	var createdID string
	// Attempt to insert parsed Entry into the helloworld.Controller
	if createdID, err = hw.New(e); err != nil {
		// Error inserting new Entry, return error
		err = fmt.Errorf("error creating new entry: %v", err)
		return httpserve.NewJSONResponse(400, err)
	}

	// Entry was successfully inserted, return newly created ID
	return httpserve.NewJSONResponse(200, createdID)
}
```

## Implement `Get` handler ([24f06eb](https://github.com/vroomy-ext/hello-world/commit/24f06eb90f313d7f40fc810baf72e2b89c3e57f9))
Now that we can insert new Entries. It's a good idea to add a Handler to retrieve those Entries.

```go
// Get is the handler for getting an Entry by ID
func Get(ctx *httpserve.Context) (res httpserve.Response) {
	var (
		e   *helloworld.Entry
		err error
	)

	entryID := ctx.Param("entryID")

	// Attempt to get Entry by ID provided in the URL params
	if e, err = hw.Get(entryID); err != nil {
		// Error getting Entry by ID, return error
		err = fmt.Errorf("error getting entry: %v", err)
		return httpserve.NewJSONResponse(400, err)
	}

	// Entry was successfully retrieved, return Entry
	return httpserve.NewJSONResponse(200, e)
}
```

## Implement `GetByUser` handler ([d6fef76](https://github.com/vroomy-ext/hello-world/commit/d6fef766c41a1d9b0894900ab0da83d45aac5831))
In addition to getting Entries by ID, we may also need to retrieve Entries which are associated with a given User ID.

```go
// GetByUser is the handler for getting an Entry by user ID
func GetByUser(ctx *httpserve.Context) (res httpserve.Response) {
	var (
		es  []*helloworld.Entry
		err error
	)

	userID := ctx.Param("userID")

	// Attempt to get Entries by User ID provided in the URL params
	if es, err = hw.GetByUser(userID); err != nil {
		// Error getting Entries by User ID, return error
		err = fmt.Errorf("error getting entry: %v", err)
		return httpserve.NewJSONResponse(400, err)
	}

	// Entries were successfully retrieved, return Entries
	return httpserve.NewJSONResponse(200, es)
}
```

## Implement `Update` handler ([5c276b6](https://github.com/vroomy-ext/hello-world/commit/5c276b6d3e0b7be56260a7bdc8411324e996ca2c)) ([23e8d5e](https://github.com/vroomy-ext/hello-world/commit/23e8d5e390b5eddd88611be12a9b8a69da4835bd))
In order to update our Entries, we will have to implement an `Update` `handler`.

```go
// Update is the handler for editing an existing Entry
func Update(ctx *httpserve.Context) (res httpserve.Response) {
	var (
		e   helloworld.Entry
		err error
	)

	// Parse request body as JSON
	if err = ctx.BindJSON(&e); err != nil {
		// Error parsing request body, return error
		err = fmt.Errorf("error parsing request body: %v", err)
		return httpserve.NewJSONResponse(400, err)
	}

	entryID := ctx.Param("entryID")

	// Attempt to update Entry by ID using parsed Entry
	if err = hw.Update(entryID, e); err != nil {
		// Error updating Entry, return error
		err = fmt.Errorf("error updating entry: %v", err)
		return httpserve.NewJSONResponse(400, err)
	}

	// Entry was successfully updated, no content response
	return httpserve.NewNoContentResponse()
}
```

## Implement `Delete` handler ([41752ff](https://github.com/vroomy-ext/hello-world/commit/41752ffaeb77b84bfed68f2517b5d09050fbccde))
To finish our `CRUD` functionality, we need to implement `Delete`!

```go
// Delete is the handler for removing an existing Entry
func Delete(ctx *httpserve.Context) (res httpserve.Response) {
	var err error
	entryID := ctx.Param("entryID")

	// Attempt to remove Entry by ID
	if err = hw.Delete(entryID); err != nil {
		// Error removing Entry, return error
		err = fmt.Errorf("error updating entry: %v", err)
		return httpserve.NewJSONResponse(400, err)
	}

	// Entry was successfully removed
	return httpserve.NewNoContentResponse()
}
```

## Clean-up ([1ca2c28](https://github.com/vroomy-ext/hello-world/commit/1ca2c28fb3124855147be85d1c3ad13fedd6da27))
Now that our handlers have been implemented, we can run `go mod tidy` to ensure our `go.mod` and `go.sum` files are nice and clean.

```
% go mod tidy
# OUTPUT:
```