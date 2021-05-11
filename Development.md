# Development

**Table of contents**
- [Development setup](#development-setup)
  - [Building](#building)
  - [Roadmap](#roadmap)
- [Plugins](#plugins)
  - [Create new plugin](#create-new-plugin)
  - [Plugin Registration](#plugin-registration)
- [Notes](#notes)

# Development setup
1. Fork my repo
2. Clone forked repo to your `$GOPATH/src/github.com/username/repo-name`
3. Create branch and checkout to it
4. Create a new feature
5. Suggest pull request

## Building
I use simple [`Makefile`](https://github.com/LikiPiki/taskwarriorExtension/blob/master/Makefile) to build, install and testing project. To build this project, you need `Golang` installed on your local machine.

Following commands:
- `make build`
- `make install`
- `make test`

## Roadmap
- [x] Adding tasks with context
- [x] Split task to smaller ones
- [x] `tree` command
    - [x] Projects tasks tree view
    - [x] Show only 2 numbers after dot in urgency
    - [x] Sort task in tree view by urgency
- [ ] Move fething tasks to Init function (Fetch task if need!)
- [ ] Create usage GIF

# Plugins

## Create new plugin
Plugins provide support to add new functionality. The first step, create a new plugin file in `internal/plugin/` directory and declare a new plugin. This is a simple plugin code example.

```go
package plugin

import (
	"github.com/likipiki/tj/internal/task"
)

type MyPlugin struct{
        // All task from taskwarrior
        task.TaskController
}

// Initialize plugin
func (p *MyPlugin) Init(tasks []taskwarrior.Task) {
        p.InitTasks(tasks)
}

// Get plugin name
func (p *MyPlugin) GetCommandName() string {
	panic("not implemented") // TODO: Implement
}

// Get short plugin description with params
func (p *MyPlugin) GetDescription() string {
	panic("not implemented") // TODO: Implement
}

// Get short plugin usage string
func (p *MyPlugin) GetUsage() string {
	panic("not implemented") // TODO: Implement
}

// Parse plugin argumetns
func (p *MyPlugin) ParseArguments(args []string) bool {
	panic("not implemented") // TODO: Implement
}

// Main plugin logic
func (p *MyPlugin) Command() error {
	panic("not implemented") // TODO: Implement
}
```

You can manually generate plugin interface by following command:
```
impl 'p *MyPlugin' github.com/likipiki/tj/internal/plugin.Plugin
```

First install `impl` tool from [here](https://github.com/josharian/impl).

## Plugin Registration

Go to `internal/controller/main.go` file and register plugin like other plugin:

This is simple `treePlugin` registration code snippet.
```go
treePlugin := plugin.TreePlugin{}

plugins := plugin.Plugins{
	&treePlugin,
}
``` 

# Notes
- I use [`github.com/jubnzv/go-taskwarrior`](https://github.com/jubnzv/go-taskwarrior) library for extracting all tasks from taskwarrior.
- If you want write/edit documentation see this [`README`](https://github.com/LikiPiki/taskwarriorExtension/tree/master/doc) file.
