## Documentation

You can see below the API reference of this module.

### `JsonEditor(path, options)` <sup><small><kbd>function</kbd></small></sup>

#### Params
- **String** `path`: The path to the JSON file.
- **Object** `options`: An object containing the following fields:

 - `stringify_width` (Number): The JSON stringify indent width (default: `2`).
 - `stringify_fn` (Function): A function used by `JSON.stringify`.
 - `stringify_eol` (Boolean): Wheter to add the new line at the end of the file or not (default: `false`)
 - `ignore_dots` (Boolean): Wheter to use the path including dots or have an object structure (default: `false`)
 - `autosave` (Boolean): Save the file when setting some data in it.

#### Return
- **JsonEditor** The `JsonEditor` instance.

### `set(path, value, options)` <sup><small><kbd>function</kbd></small></sup>

Set a value in a specific path.

#### Params
- **String** `path`: The object path.
- **Anything** `value`: The value.
- **Object** `options`: The options for set-value (applied only when {ignore_dots} file option is false)

#### Return
- **JsonEditor** The `JsonEditor` instance.

### `get(path)` <sup><small><kbd>function</kbd></small></sup>

Get a value in a specific path.

#### Params
- **String** `path`:

#### Return
- **Value** The object path value.

### `_splitPath(path)` <sup><small><kbd>function</kbd></small></sup>

Splits an object path into keys. Dots can be escaped using `\\.`. Integer keys are returned as numbers (creating arrays when needed), unless they are escaped (e.g. `messages.\\42`) or the parent already is a (non-array) object.

#### Params
- **String** `path`: The object path.

#### Return
- **Array** The path keys.

### `unset(path)` <sup><small><kbd>function</kbd></small></sup>

Remove a path from a JSON object.

#### Params
- **String** `path`: The object path.

#### Return
- **JsonEditor** The `JsonEditor` instance.

### `append(path, value)` <sup><small><kbd>function</kbd></small></sup>

Appends a value/object to a specific path. If the path is empty it wil create a list.

#### Params
- **String** `path`: The object path.
- **Anything** `value`: The value.

#### Return
- **JsonEditor** The `JsonEditor` instance.

### `pop(path)` <sup><small><kbd>function</kbd></small></sup>

Pop an array from a specific path.

#### Params
- **String** `path`: The object path.

#### Return
- **JsonEditor** The `JsonEditor` instance.

### `insert(path, index, value)` <sup><small><kbd>function</kbd></small></sup>

Inserts a value/object in an array at a specific position. If the path is empty it will create a list.

#### Params
- **String** `path`: The object path.
- **Number** `index`: The position where the value should be inserted.
- **Anything** `value`: The value.

#### Return
- **JsonEditor** The `JsonEditor` instance.

### `remove(path, index)` <sup><small><kbd>function</kbd></small></sup>

Removes the element at a specific position from an array.

#### Params
- **String** `path`: The object path.
- **Number** `index`: The position of the element to remove.

#### Return
- **JsonEditor** The `JsonEditor` instance.

### `read(cb)` <sup><small><kbd>function</kbd></small></sup>

Read the JSON file.

#### Params
- **Function** `cb`: An optional callback function which will turn the function into an asynchronous one.

#### Return
- **Object** The object parsed as object or an empty object by default.

### `read(The, cb)` <sup><small><kbd>function</kbd></small></sup>

Write the JSON file.

#### Params
- **String** `The`: file content.
- **Function** `cb`: An optional callback function which will turn the function into an asynchronous one.

#### Return
- **JsonEditor** The `JsonEditor` instance.

### `empty(cb)` <sup><small><kbd>function</kbd></small></sup>

Empty the JSON file content.

#### Params
- **Function** `cb`: The callback function.

### `toString()` <sup><small><kbd>function</kbd></small></sup>

Get the current data as string.

#### Return
- **string** The data as string.

### `save(cb)` <sup><small><kbd>function</kbd></small></sup>

Save the file back to disk.

#### Params
- **Function** `cb`: An optional callback function which will turn the function into an asynchronous one.

#### Return
- **JsonEditor** The `JsonEditor` instance.

### `toObject()` <sup><small><kbd>function</kbd></small></sup>

#### Return
- **Object** The data object.

### `editJsonFile(path, options)` <sup><small><kbd>function</kbd></small></sup>

Edit a json file.

#### Params
- **String** `path`: The path to the JSON file.
- **Object** `options`: An object containing the following fields:

#### Return
- **JsonEditor** The `JsonEditor` instance.

