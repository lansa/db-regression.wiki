The Total Errors is incremented by 1 for each:
1. x_err.log that is not empty (x_err.log is deleted before each test is run)
2. non-zero return from running the test
3. "Completed with <ER>" message in Verifier_Test_Report.txt
4. exception thrown
Trapping these error type separately is necessary to cover all the circumstances and ensure the Total Errors is non-zero when ever any one of these occurs.

e.g. if a test is run for which the OAM is missing there will:

1 for x_err.log not empty

1 for non-zero return

1 for "Completed with <ER>" message

Making 3 in total for the one test.

If a test is run with a defect which crashes the VL runtime there will be:

1 for x_err.log not empty

Making 1 in total for the one test.