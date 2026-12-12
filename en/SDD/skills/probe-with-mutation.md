# Testing the check itself

If a defect might go unnoticed, use an isolated copy to demonstrate that the check can distinguish correct behavior from faulty behavior.

1. Identify the requirement, input, expected observation and specific check. Record the starting revision.
2. For a bug fix, reproduce the original failure. After the fix, verify the expected outcome with the same input.
3. In a separate copy, deliberately break exactly one condition. For example, reverse the order of two exported rows. Leave the working branch, shared data and external systems untouched.
4. Run the same test on a clean build. Verify that it detected the specific violation you introduced. A test that fails to start proves nothing about its ability to detect defects.
5. If the test still passes, refine the check or explain why the mutation does not violate the requirement. Confirm the result on the original working version.
6. Record the SHA of the working version, the check, the mutation, both results and any unresolved cases in the journal. Keep the mutation out of the release.
