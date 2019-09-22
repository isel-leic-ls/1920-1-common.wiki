# Project #

## Goal ##

The Software Laboratory project is comprised by the analysis, design and implementation of an information system to manage project tasks and associated information. Its development is divided into 4 phases, with incremental requirements published before the beginning of each phase.

## Domain and functionality ##

* A _project_ is a long-running development activity, such as "LS Project" or "PS Project".
It is characterized by:
  * An unique name.
  * A short description.
  * Other project settings, such as the set of possible labels.

* A _task_ is something that needs to be done in the context of a project, such as adding a new functionality, solving an error, adding a test, or creating a final release.
A _task_ always exists in the context of a project.
It is characterized by:
  * An unique identifier.
  * A name.
  * A short description.
  * A creation date and an optional close date.
  * A set of labels, such as `defect`, `new-functionality`, or `exploration`.
 
* A _task_ has a _state_. The set of available states and the set of possible transitions between states is configurable per project.
  * The set of available states must include the `closed` and `archived` states. It should always be possible to transition from the `closed` to the `archived` state.
  * The set of available states must also define a single start state.
  * For the first phase, the set of possible states will be defined as `open`, `closed`, and `archived`.

* A task has a sequence of _task comments_, ordered in chronological order. 
A comment is characterized by a short text.

* Tasks can have zero or more _labels_. The set of allowed labels is defined per project.

See [Mastering Issues](https://guides.github.com/features/issues/) for a more detailed introduction to the concept of a project management system.

## Management application

On the first phase, the interaction with the information system is done via the execution of commands on a console application.

If the application is executed with empty arguments, then it should enter into an interactive mode. In this mode, the application repeatedly reads a line from the standard input and executes the corresponding command. This repetition is stopped by the execution of the EXIT command.

If the application is called with arguments, then these are interpreted as a command. After the execution of the command defined by those arguments, the application must terminate.

Each command is defined using the following generic structure

```
{method} {path} {parameters}
```

where

* the `method` defines the type of action to perform (e.g. `GET` or `POST`).
* the `path` defines the resource on which the command is executed (e.g. `/projects` or `/projects/456`).
* the `parameters` is a sequence of `name=value` pairs, separated by `&` (e.g. `name=add+logging&description=add+proper+logging+to+phase2`). The same name can appear multiple times.

Example: `POST /projects/123/tasks name=add+logging&description=add+proper+logging+to+phase2` 

## Phase 1 requirements

For phase 1, the management application must support the following commands.

### Project management

* `POST /projects` - creates a new project, given the following parameters
  * `name` - the project's name.     
  * `description` - the project's description.
  * `label` - the set of possible labels for the project's tasks.

  This command returns the project identifier.
  
  Example: `POST /project name=LS&description=LS&label=feature&label=error`

* `GET /projects` - returns a list with all projects.
This list can be sorted using the following parameters:
  * `sort` - `creation-date`, `task-count`, `open-task-count`, `closed-task-count`
  * `direction` - `asc`, or `desc`.

  Example: `GET /projects sort=creation-date&direction=desc`    

* `GET /projects/{pid}` - returns the detailed information for the project identified by `pid` (e.g. `GET /projects/123`).

### Task management

* `POST /projects/{pid}/tasks` - creates a new task, given the following parameters
  * `name` - the tasks's name.     
  * `description` - the tasks's description.
  * `label` - the label set for the created task.

	This command returns the task unique identifier.

* `GET /projects/{pid}/tasks` - returns a list with all tasks for project `pid`.
This list can be filtered and sorted using the following optional parameters:
  * `state` - `open`, `closed`, or `all`.
  * `sort` - `created`, `updated`, or `comments`
  * `direction` - `asc`, or `desc`.  

* `GET /projects/{pid}/tasks/{tid}` - returns the detailed information for task `tid` in project `pid`, including its comments.

* `POST /projects/{pid}/tasks/{tid}/comments` - creates a new comment, given the following parameters
  * `text` - the comments's text.

* `POST /projects/{pid}/tasks/{tid}/to-state` - moves the task `tid` into the state defined by the parameter `state`.

### Other

* `EXIT /` - terminates the application.

## Path templates ##

In the previous command definitions, the command's path is defined by a _path template_, which is a string such as `/projects/{acr}`, that simultaneously defines:
* A predicate over strings.
  * E.g. the string `/projects/ls` satisfies the template `/projects/{acr}`.
  * E.g. the string `/tasks/ls` does not satisfy the template `/projects/{acr}`.
  * E.g. the string `/projects/ls/tasks` does not satisfy the template `/projects/{acr}`.
* A way to extract parameter values from a path that satisfies the predicate.
  * E.g. given the string `/projects/ls` and the template `/projects/{pid}`, then the parameter `pid` has the value `ls`.

## Non-functional requirements ##

The following non-functional requirements will be highly valued. 
* Readability.
* Testability, including on machines not belonging to the development team.

## Additional information ##

See [docs](https://github.com/isel-leic-ls/1920-1-common/tree/master/docs) for additional information about designing and implementing this application.

## Report

The phase 1 delivery must include a technical report, present in the repository's wiki, with the following minimum content:
* Data conceptual model, using an entity-relationship diagram and additional information.
* Data SQL schema.
* High-level software architecture, describing how a command is processed, including:
  * How methods and paths are mapped into commands handlers.
  * How are commands validated (e.g. the value for a search command belongs to its domain).
  * How are errors handled and communicated to the application user.
  * How are resources, such as JDBC connections, guaranteed to be closed after usage.

## Delivery date ##

The project must be delivery until October 12 (end of week 5), via the creation of a `0.1.0` tag on the GitHub repository.