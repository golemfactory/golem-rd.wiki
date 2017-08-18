# Testing
Our test stack is there to help us keep the code clean and working.
Is should accelarate our development and give insight no human can.
We test different sides of the application for their own goals.

- Code Style - Checks if code is clean, readable and not complex.
- Code Compilation - Checks if the project builds into a binary
- Code Unit Tests - Checks if the components of the code work together as intended
- Binary Integration Tests - Checks if the output binary shows the intended behaviour to the user and other binaries.

Currently we run all types one after the other on each build agent.

I propose to split out all intergration tests to a less frequent schedule, to lower commit based build times.
This can be done implementing the `--slow-test` mechanism.
The build can remain the same at first, but a new status (thus merge condition) is added to github.
Before the test runs, an ENV variable is set by asking githb API how many aprovals it has.
If the threshold is met `--slow-test` is triggered and on success the new status is set.

# Building

A full build consists of:

- Testing code
- Building binaries
- Testing binaries
- Deploying binaries

To reduce build times some steps only trigger when previous build succeeded.
When a test ( like full regression ) starts taking very long we can split it out to a daily or weekly build.