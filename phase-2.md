## Introduction ##

This document describes the requirements for the second phase of the Software Laboratory project.

## Requirements ##

### Command request structure ###

On phase 1, the command request structure was composed by three components: method, path and parameters.

~~~
{method} {path} {parameters}
~~~

For phase 2, this structure is added with a new _optional_ component, called _headers_, placed after the path and before the parameters.

~~~
{method} {path} {headers} {parameters}
~~~

The headers component is composed by a sequence of name-value pairs, where each pair is separated by the '|' character. 
The name is separated from the value by the ':' character.
An example is

~~~
accept:text/plain|file-name:projects.html
~~~

### Multiple visualisation formats ###

All the `GET` method commands must support the `accept` header, defining the format for the outputted representation:

* `text/plain`- plain text, similar to what was used in the first phase.
* `text/html` - Hypertext Markup Language (HTML).

An usage example is `GET /projects accept:text/html`

If the `accept` header is absent, then the `text/plain` format should be used.

The `GET` methods must also support the `file-name` header, defining the file system location for the outputted representation.
If this header is absent, then the representation is written into the standard output.

###  Command changes ###

* New command `OPTION /` - presents a list of available commands and their description.

* New command `GET /time` - presents the current time.

* The command `POST /projects` is added with the following parameters:
  * `initial-state` - defines the name for the _initial_ state.
  * `state-transition` - defines a possible state transition and the value should be in the form `{previous-state-name}~{next-state-name}`.
  * This command must check that all defined states are reachable via one or more transitions starting ant the initial state.
For instance, the following command creates a project with three states (line brakes for readability only):

```
POST /projects name=LS
  &description=LS+project
  &label=feature&label=defect
  &initial-state=open
  &state-transition=open~closed
  &state-transition=closed~open
  &state-transition=closed~archived
```  
* New command `PUT /projects/{pid}` that _fully_ changes project `pid`, receiving the same parameters as `POST /projects`.

* The command `GET /projects` has the following changes

  * The `sort` values `open-task-count` and `closed-task-count` are removed.
  * The new `sort` value template must be supported `{state}-task-count`, which sorts the output by the number of tasks in the `state` state.

* New command `PUT /projects/{pid}/tasks/{tid}` that _fully_ changes task `tid`, receiving the same parameters as `POST /projects/{pid}/tasks`.

* New command `PUT /projects/{pid}/tasks/{tid}/commends/{cid}` that _fully_ changes comment `cid`.

## Delivery date ##

The phase 2 must be delivered until the end of week 8 (2 November), via the creation of a 0.2.0 tag on the GitHub repository.