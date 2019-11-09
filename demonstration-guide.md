# Demonstration Guide #

## Steps to reproduce in the phase 2 demonstration

Each group will have a maximum of 15 minutes for their demonstration.

1. Clone the group repo to a new folder.
1. Checkout the phase 2 tag (`0.2.*` tag).
1. Use gradle to clean and build the project.
1. Use gradle to clean and build the project again.
1. Run `OPTION /` command directly from the console (not from inside the application nor from the IDE). Ensure the application ends after showing the available commands.
1. List projects directly from the console. Ensure the application ends after showing an empty list.
1. Start the application without any parameters and execute the following commands from inside the application.
1. Create the `ls` project with two labels `feature` and `defect`, the `todo` initial state and the following state transitions:
    * `todo~doing`
    * `doing~done`
    * `doing~todo`
    * `todo~refinement`
    * `refinement~doing`
1. Create the task `phase-3` with the label `feature`. Show task details.
1. Move this task into the `doing` state. Show task details.
1. Move this task into the `todo` state. Show task details.
1. Try to move this task into the `done` state and show that the command is not allowed.
1. Move this task into the `doing` state again.
1. Create the task `phase-4` with the label `feature`. Show the task details.
1. List tasks on state `todo`.
1. List tasks on state `doing`.
1. List tasks on state `done`.
1. Create the `ave` project with the same labels and state transitions as `ls`.
1. Create the task `learn` under the `ave` project.
1. List projects sorted by number of tasks in the `todo` phase.
1. List projects sorted by number of tasks in the `doing` phase.
1. List projects by number of tasks.
1. Show that the following project creation fails: `daw` project with two labels `feature` and `defect`, the `todo` initial state and the following state transitions:
    * `done`~`doing`
    * `todo`~`doing`
1. Show that the following 
1. Exit the application.