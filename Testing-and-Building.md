_This page is a work in progress, you can send any comments to @maaktweluit on rocket or slack_

# Testing
Our test stack is there to help us keep the code clean and working.
Is should accelarate our development and give insight no human can.
We test different sides of the application for their own goals.

- Code Style - Checks if code is clean, readable and not complex.
- Code Compilation - Checks if the project builds into a binary
- Code Unit Tests - Checks if the components of the code work together as intended
- Binary Integration Tests - Checks if the output binary shows the intended behaviour to the user and other binaries.

Currently we run unit tests `py.test` on all agents and linters `pylint` and `mypy` on circleci.

We split out all integration tests to a less frequent schedule, to lower commit based build times.
This is done implementing the `--slow-test` [mechanism](https://docs.pytest.org/en/latest/example/simple.html#control-skipping-of-tests-according-to-command-line-option).
Before the test runs, an ENV variable is set by asking github API how many approvals it has.
If the threshold is met `--slow-test` is triggered and on success the new status is set.
When `--slow-test` is not triggered the build will fail reporting not enough approvals.

## pylint

## pytest
Pytest is running our unit tests.

To run the tests use `python3 setup.py test` or `pytest`. ( TODO: difference? )

Arguments you can use are:

|argument|function|options|sample|dependencies|
|--------|--------|-------|------|------------|
| `-x`     | stop on failure | | `pytest -x` | |
| `--maxfail=X`     | stop on X failures | | `pytest --maxfail=3` | |
| `-k <Keywords>`     | run only test containing keywords | | `pytest -k "blender and not docker"` | |
| `-n <Threads>`    | run tests multithreaded | N, auto | `pytest -n auto` | pytest-xdist |
| `--diff`    | run tests that changed in git |  | `pytest --diff=HEAD..develop` | pytest-cagoule |

# Building

A full build consists of:

- Testing code
- Building binaries
- Testing binaries
- Deploying binaries

To reduce build times some steps only trigger when previous build succeeded.
When a test ( like full regression ) starts taking very long we can split it out to a daily or weekly build.

## Build schedule

### commit
On commit the quick and easy tests run to confirm the contributing guidelines are followed.
Tests that kick of at this point are:
- compile `setup.py develop` > build source artifact
- pylint ( diff ) < build source artifact
- pytest ( fast ) < build source artifact

When the PR is approved enough times the slower tests get added:
- pytest ( slow ) < build source artifact

### nightly
The nightly build can do a more extensive check on develop
- build `setup.py pyinstaller` < build source artifact > build executable artifact
- integration test < build executable artifact
- nightly release feed < build executable artifact

### Growing the suites
When the suites grow we can move the most important integration test back to each PR
Then the nightly build can run full regression test instead

### Worker setup
Currently there are 3 workers used:
- Windows server 2012-R2
- Ubuntu server 14.04
- Mac OSX ?.?.?

When adding more worker types we have to pick what is important to run where.
To pick the proper balance we can think of:
- Speed of running
- Coverage of sibling OS-es
- User base
 - Developers
 - Testers
 - Prospects

## Buildbot ideas
For the current buildbot configuration a minimum set of builders is:
- Master + worker => Ubuntu 16.04
- Worker => MacOS 10.10
- Worker => Windows server 2016

A more optimal set of builders would be:
- Master => Ubuntu 16.04
- 2x Worker => Ubuntu 16.04
- 2x Worker => MacOS 10.10
- 2x Worker => Windows Server 2016

Ideas for the final setup / goals
- High availability masters
- More worker OS coverage ( at least all desktops )
- Elastic workers, to lower costs and waste
  - On golem ;)

