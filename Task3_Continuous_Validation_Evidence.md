# Task 3: Generate Continuous Validation Evidence

Continuous validation evidence is the information saved whenever a CI pipeline runs.

It helps developers check test results, find errors, and understand whether the software is working correctly.

## Evidence Required

| Evidence Required | Information to Be Recorded |
|---|---|
| Validation Test Results | Total number of tests, passed tests, failed tests, and skipped tests. |
| Quality Check Outcomes | Which quality requirements passed and which ones failed. |
| Failed Validation Conditions | Details of failed tests, error messages, and reasons for failure. |
| Software Version | Git commit ID and branch name of the submitted code. |
| Pipeline Execution Status | Whether the pipeline was successful or failed, along with its start time and finish time. |
| Validation Report | A summary of all tests, results, errors, and overall software quality. |



## Importance of Validation Evidence

1. **Finding Errors:** Helps developers find problems in the software.
2. **Checking Quality:** Shows whether the software meets its requirements.
3. **Tracking Changes:** Helps identify which code changes were tested.
4. **Saving Records:** Keeps a record of every pipeline execution.
5. **Improving Software:** Helps developers fix repeated problems and improve the system.

## Example Validation Report

| Report Field | Information |
|---|---|
| Project Name | Digital Oral History Archive |
| Git Commit | Commit ID from GitHub |
| Branch Name | Name of the branch |
| Pipeline Run | Pipeline execution ID |
| Total Tests | Actual number of tests performed |
| Tests Passed | Actual number of passed tests |
| Tests Failed | Actual number of failed tests |
| Security Checks | Results of security tests |
| Performance Result | Actual search response time |
| Code Quality | Results of code-quality checks |
| Pipeline Status | Successful or Failed |
| Report Date | Date and time of report generation |

The information in this report should be collected from the actual CI pipeline.
