**Table of contents**
- [Plugins](#plugins)
  - [Create new plugin](#create-new-plugin)
  - [Plugin registration](#plugin-registration)

# Plugins
## Create new plugin
Plugins provide support to add new functionality. The first step, create a new plugin file in `internal/plugin` directory and declare a new Plugin type.
```go
package plugin

import (
	"github.com/likipiki/tj/internal/task"
)

type MyPlugin struct{
    task.TaskController
}

```

To implement `MyPlugin` to `Plugin` interface use following command (install [goimpl](https://github.com/josharian/impl) first):
```bash
impl 't *MyPlugin' github.com/likipiki/tj/internal/plugin.Plugin
```
Command output:
```go

// Initialize plugin
func (t *TreePlugin) Init(_ []taskwarrior.Task) {
        panic("not implemented") // TODO: Implement
}

// Get plugin name
func (t *TreePlugin) GetCommandName() string {
        panic("not implemented") // TODO: Implement
}

// Get short plugin description with params
func (t *TreePlugin) GetDescription() string {
        panic("not implemented") // TODO: Implement
}

// Parse plugin argumetns
func (t *TreePlugin) ParseArguments(args []string) bool {
        panic("not implemented") // TODO: Implement
}

// Main plugin logic
func (t *TreePlugin) Command() error {
        panic("not implemented") // TODO: Implement
}
```

## Plugin Registration

Go to `internal/controller/main.go` file and register plugin like other plugin:

This is simple `treePlugin` registration code snippet.
```go
treePlugin := plugin.TreePlugin{}

plugins := []plugin.Plugin{
	&treePlugin,
}
``` 