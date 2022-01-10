A golauncher plugin is a standalone binary. In the [plugin](https://github.com/mudler/golauncher/tree/master/plugins) folder you can find the default golauncher plugins that are part of the golauncher releases. 

golauncher doesn't require plugins in order to run, but without them it does provide no functionalities at all (besides the GUI).

## Writing a plugin

A plugin may be written in any language. `golauncher` scans binaries in the binary paths (`$PATH` on linux systems) for binaries starting with `golauncher-` as prefix. These binaries will be invoked during golauncher execution in order to populate the golauncher menu.

Optionally, it can be provided a directory where to load plugins from with `--plugin-dir` as argument. If provided `golauncher` will look into plugins also from that folder.

### Events

A plugin receives two kinda of events:

- search (when the user types something)
- submit (when the user hits enter on a selection)

#### `search`

When a user types a string into golauncher, a `search` event is fired and propagated to plugins, along with it also a JSON payload with the string that the user typed in the box. 

That allows to bind to the search event, and return part of the plugin capabilities to do actions.

For example, if the user typed `foo` in the golauncher bar, the plugin binary would be invoked with `search` as first argument and as second the JSON payload `{ "data": "{ "Term": "foo" }" }`.

The plugin must return a JSON payload in the standard output with the menu entries to populate in the menu. 

For example:
```json
{
  "data": "{ \"response\": [ \"Do something\" ] }",
}
```

The `data` field should return a JSON object of this form:

```json
{
 "response": [ ... ]
}
```

response is an array of strings that will get displayed in the drop down menu. When the user will hit enter, the string will be sent back as a `submit` event.

#### `submit`

The `submit` event is fired when the user hits enter on a selection. The text of the selection is sent as a payload, for example, if a plugin returns `foo` in their responses in a `search` event, the plugin binary would be invoked with `submit` as first argument and as second the JSON payload `{ "data": "{ "Term": "foo" }" }`.

At this point the plugin can take any action and return an associated status.

The plugin must return always a JSON payload in the standard output, even if empty. 

The payload have 2 fields that can be optionally used: `state` and `error`.

- `state`, if not empty, a INFO notification is displayed to the user with the content of `state`
- `error`, if not empty, a ERROR notification is displayed to the user with the content of `state`

