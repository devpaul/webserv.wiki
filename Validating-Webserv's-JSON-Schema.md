webserv uses JSON Schema to help ensure that the configuration files you write are syntactically correct. By adding a JSON Schema to your IDE or project's configuration your IDE will provide hints and automatic completion when working with a webserv configuration file.

## VSCode

VSCode has native support for [JSON Schema](https://code.visualstudio.com/docs/languages/json). The best way to add support for webserv JSON Schema is to add it globally to your VSCode configuration.

1. Open `Settings`
1. Search for JSON Schema or open the JSON view
1. Add the following to the `json.schemas` section of your configuration

```json
{
  "json.schemas": [
      {
        "fileMatch": ["webserv*.json"],
        "url": "https://raw.githubusercontent.com/devpaul/webserv/master/webserv.schema.json"
      }
    ]
}
```

The `fileMatch` will make sure that every file that starts with "webserv" and ends in ".json" will be parsed (e.g. `webserv.json` and `webserv.specialcase.json` will both be parsed).

The `url` will always point to the latest webserv configuration spec. If you want to make sure you are using the same webserv schema used by your package, you may instead configure your workspace to use `./node_modules/webserv/webserv.schema.json`.