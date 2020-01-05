# Final Evaluation Demonstration Guide #

1. Clone the group repo to a new folder.
1. Checkout the final tag (`1.0.*` tag).
1. Use gradle to clean and build the project.
1. Use gradle to clean and build the project again.
1. Show HTML file with the test report.
1. Start the application without any parameters.
1. Load the local database with test data (multiple projects, tasks, and comments).
1. Open the browser at `http://localhost:8080` and show that it is possible to navigate through all the resource graph.
1. Phase 4 - resource creation via HTML forms
    1. Create the `pg` project with two labels `feature` and `bug`, the `todo` initial state and the following state transitions:
        * `todo~doing`
        * `doing~done`
        * `doing~todo`
        * `todo~refinement`
        * `refinement~doing`
    1. Create the task `phase-3` with the label `feature`. Show task details.
    1. Move this task into the `doing` state. Show task details.
    1. Move this task into the `todo` state. Show task details.
    1. Try to move this task into the `done` state and show that the command is not allowed. Show response status code.
    1. Move this task into the `doing` state again.
    1. Create the task `phase-4` with the label `feature`. Show the task details.
    1. Addd a comment into this task.
1. Phase 4 - heroku
    1. Load the Heroku database with test data (multiple projects, tasks, and comments).
    1. Open the browser at the Heroku URI and show that it is possible to navigate through all the resource graph.
    1. Change title or label in the project detail HTML representation.
    1. Deploy the change to Heroku.
    1. Confirm the change bu using the new deployed version.