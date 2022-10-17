### Compile Log files
* [Root]\x_win95\x_lansa\X_WBP\Compile\DBTEST\CompiledObjects.txt (All successfully compiled objects)
* [Root]\x_win95\x_lansa\X_WBP\Compile\DBTEST\FailedObjects.txt (All objects which failed to compile)
* [Root]\x_win95\x_lansa\X_WBP\Compile\DBTEST\Result.txt (Summary of compile)
* [Root]\lansa\lansa\\[database]\xxx_build.txt (Detailed build results)
* [Root]\lansa\lansa\\[database]\xxx_compile.txt (Detailed compile results)

Where [database] is the same as the last segment of the [Root] path. E.g. when [Root] = C:\Program Files (x86)\SQLANYWHERE then [database] = SQLANYWHERE.
Note that the [Root]\lansa\lansa\[database] directory needs to have all the files in it deleted before the compile starts.

### Test Log Files
* [Root]\tmp\x_err.log
* [Root]\Verifier_Test_Report.txt (Detailed report of all the tests)
* [Root]\Verifier_Test_Summary.txt
* [Primary Root]\Verifier_Total_Summary.txt (Concatenation of all [Root]\Verifier_Test_Summary.txt files)