# Task 2: Develop Automated Validation Checks

Automated validation checks are tests that run automatically to check whether the software is working correctly.

In a CI pipeline, these tests run whenever developers submit new changes to the software. They help find errors early so developers can fix them.

## Automated Validation Checks

| Quality Attribute | Automated Validation Check | Expected Result | Actual Result | Pass/Fail |
|---|---|---|---|---|
| Functional Correctness | Run a test to publish an interview without the interviewee's permission. | The system should reject the publication request. | Test not executed yet. | Not Run |
| Functional Correctness | Submit an interview with missing required information. | The system should reject the incomplete information and show an error message. | Test not executed yet. | Not Run |
| Security | Search for a private interview using the public search option. | The private interview should not appear in the search results. | Test not executed yet. | Not Run |
| Security | Try to open a private interview without logging in or having permission. | The system should block access to the private interview. | Test not executed yet. | Not Run |
| Reliability | Save an interview, update its permission, and retrieve it several times. | All operations should work correctly without losing information. | Test not executed yet. | Not Run |
| Performance | Run a search test using 10,000 interview records and check the response time. | At least 95% of searches should finish within 2 seconds. | Test not executed yet. | Not Run |
| Maintainability | Run an automated code-quality check on the source code. | The code should pass the configured checks without critical issues. | Test not executed yet. | Not Run |
| Usability | Submit the interview form with empty required fields and check the error messages. | The system should clearly identify the missing fields. | Test not executed yet. | Not Run |

## CI Pipeline Steps

The following steps should be performed in the CI pipeline:

1. **Code Checkout:** Get the latest submitted code from GitHub.
2. **Install Dependencies:** Install the required libraries and tools.
3. **Code Checking:** Check the code for errors and coding problems.
4. **Unit Testing:** Test individual functions of the software.
5. **Integration Testing:** Check whether different parts of the system work together.
6. **Security Testing:** Check whether private interviews are protected.
7. **Performance Testing:** Check the time taken to search interviews.
8. **UI Testing:** Check whether forms and error messages work correctly.
9. **Generate Reports:** Create reports containing test results.
10. **Save Evidence:** Store test results and error logs for future use.

## Pass/Fail Conditions

- **Pass:** The test works according to the expected result.
- **Fail:** The test does not produce the expected result.
- **Not Run:** The test has not been performed yet.

The CI pipeline should be successful only when all required tests pass.

