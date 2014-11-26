This page documents the current test and release regime used for the development of OpenWIS.

(this document is currently a work in progress)

# Releasing OpenWIS

There are four key decisions that need to be made:

- A release criteria (what do we want?)
- A release date (when do we want it?)
- A testing regime (where are we now?)
- A bug-fixing regime (how do we get to where we want to be?)

## The Release Criteria

This is the condition that the codebase needs to be in in order for it to be deemed acceptable for release.  This can be either be as simple or as complex as deemed necessary, but probably should be documented and agreed upon by all TMC members.

Example criteria’s may include:

- The number of critical, major, minor or trivial bugs deemed acceptable for a release (e.g. no major bugs, X minor bugs, Y trivial bugs).
- The scope of bugs that are chosen to be fixed for this release (e.g. only bugs raised from regressions and new features will be fixed for this release: existing bugs will be out of scope).
- The properties of the bug.  Large bugs which may destabilise the feature might be resolved by turning off the feature instead of delaying the release indefinitely.

## The Release Date

A target release date should be specified.  By this date, the code must match the release criteria and the release cut and publicised.  If the code does not match the release criteria, either the date can be pushed back, or the criteria adjusted to allow the release to go ahead (depending on the requirements of various stakeholders).

## Testing and Bug-Fixing Regime

This will depend on the decisions on the release criteria, release date and the number of testers/bug-fixers are available.

# Testing and Bug-Fixing Regime

1. Members either volunteer to test or fix bugs of their choosing.

2. Members that choose to test will deploy current "development" and will run through test script 
    1. Test script will consist of test procedures for new features and regression test cases

3. Any new bugs will be raised in Github:
    1. Something will need to be done in Github to separate the already existing tasks from the tasks that have been raised as part of testing.  Maybe by using a separate version number for tasks in Github.

4. At the conclusion of testing, all the raised bugs will be handed out to bug-fixers.

5. Bug-fixers will fix the bug and check changes into the develop branch.  They will indicate the bug as RESOLVED in Github.

6. At the conclusion of the week, someone will identify the bugs that have been fixed and schedule them for retesting by the testers.  They will also identify the other bugs, prioritise the bugs that are to be fixed according to the criteria (e.g. determine if the bug came from the new feature or if the bug is small enough to ignore for this release) and either schedule it for fixing or defer it to the next release.

7. Another build will be made and the cycle will start again from step 2.