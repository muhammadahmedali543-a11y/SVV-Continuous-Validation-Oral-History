# Task 1: Define Software Quality Validation Criteria

Software quality criteria are used to check whether a software system is working properly and meeting its requirements.

The Digital Oral History Archive stores recorded interviews and makes approved interviews available to the public. It is important to make sure that private interviews remain protected and that the system works correctly.

The following table contains the quality criteria for this system.

## Software Quality Validation Criteria

| Quality Attribute | Validation Criterion | Expected Result |
|---|---|---|
| Functional Correctness | Try to publish an interview without the interviewee's permission. | The system should not allow the interview to be published. |
| Functional Correctness | Submit an interview without a title, interviewee name, or recording date. | The system should show an error and ask the user to complete the missing information. |
| Security | Search for a private interview using the public search option. | Private interviews should not appear in public search results. |
| Security | Try to open a private interview without permission. | The system should not allow unauthorized users to access the interview. |
| Reliability | Save interviews, update permissions, and retrieve approved interviews several times. | All operations should work correctly without errors or data loss. |
| Performance | Search through a collection of 10,000 interviews. | At least 95% of searches should finish within 2 seconds. |
| Maintainability | Check the source code using an automated code-quality tool. | The code should follow the selected coding rules and have no critical issues. |
| Usability | Submit an interview form with some required fields empty. | The system should show clear messages telling the user which information is missing. |


