# How to make Custom Options

I don't have a lot of information on this, so I'll try my best to explain.

## Basic Explanation
Your custom options have to be stored in a `.json` file.

This is an example:
```json
{
	"name": "Modifier",
	"description": "This amplifies stuff.",
	"saveKey": "modifierCool",
	"type": "bool",
	"defaultValue": false,
        "options": "",
        "minValue": null,
	"maxValue": null,
	"changeValue": null,
        "scrollSpeed": null,
        "displayFormat": ""
}
```

## JSON Variables

* `name` - Obviously the name of the option.
* `description` - The description of the option.
* `saveKey` - The option's save tag.
* `type` - The variable type (e.g. `bool`, `int`).
* `defaultValue` - The default value of your option (e.g. `true`, `false`).
* `options` - Not sure what this does, but it's a variable.
* `minValue` - Minimum value.
* `maxValue` - Maximum value.
* `changeValue` - How much the value should change.
* `scrollSpeed` - The scroll speed for your option.
* `displayFormat` - How the data is displayed.

## Quick Note
If your custom option exists, it will be displayed in "Mod Options". 