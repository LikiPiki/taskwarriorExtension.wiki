
Welcome to the taskwarriorExtension wiki! This is a simple taskwarrior extension, which provides new functionality.

**Table of contents**

- [Development](#development)
- [Installing from binary file](#installing-from-binary-file)
- [Commands](#commands)
  - [Task tree view](#task-tree-view)
  - [Adding new tasks with context](#adding-new-tasks-with-context)
  - [Split tasks to smaller ones](#split-tasks-to-smaller-ones)

# Development
If you want to create custom functionality for this plugin, please see [Development page](https://github.com/LikiPiki/taskwarriorExtension/wiki/Development)

# Installing from binary file
1. Download binary file from [Releases](https://github.com/LikiPiki/taskwarriorExtension/releases) section.
2. Make the file executable `chmod +x tj`.
3. Add binary file to your `/usr/local/bin/`.

# Commands
## Task tree view
Command `tj tree my-project`. Show all tasks in `my-project` project with subprojects like a tree.
Ignoring deleted tasks, show only pending and completed tasks with progress bar.

```
Project: my-project [############------------------] 40.00%
     1 Task one -3.18
     2 Another task 1.81
     3 Task with big urgency 10.71
     4 [DONE] This task is done 11.39

   my-project.subproject
     1 Foo task 1.81
     2 [DONE] One 1.81
     3 [DONE] Two 1.81
     4 [DONE] Three 1.82
   my-project.subproject2
     1 New task here 10.88
     2 Bla bla bla task 10.88
```

## Adding new tasks with context

For example, you need to create several tasks in one project with similar tags. In default taskwarrior u need to type something like this:
```
task add project:home.kitchen +home due:today Buy milk
task add project:home.kitchen +home due:today Wash the dishes
task add project:home.kitchen +home due:today Buy flowers
```

Tj context can solve this problem. First, create context. The context is similar worlds for all these tasks.
```
tj ctx project:home.kitchen +home due:today
```
And now we can create our tasks like this:
```
tj add Buy milk
tj add Wash the dishes
tj add Buy flowers
```

Your latest context stored in `~/.tjrc` yaml file. You can always check the current context with `ctx` command without arguments:
```
tj ctx
```
Output:
```
Current context: project:home.kitchen +home
```

## Split tasks to smaller ones

`tj sp` provides functionality to split tasks into smaller ones. 
For example, we have got this tasklist. I use `task ls` command to show this:

```
ID D Project Tags    Description
-----------------------------------------
 8                   Another cool task
 1   home    kitchen Wash dishes
```

Now, we want to split task 8 into smaller ones.
```
tj sp 8 Smaller task
```
Output:
```
Creating new task: Smaller task
Created task 9.
Updating task8 
Modifying task 8 'Another cool task'.
Modified 1 task.
```
This command similar to this commands chain:
```
task add Smaller task
task 8 modify dep:9
```