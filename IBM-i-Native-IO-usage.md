There is an option to control whether a table is created using SQL or Native methods. By default Native is used unless a BLOB or CLOB column is in the table. It can be forced to always use SQL using the System Definition `Always Build Using SQL (IBM i)`.

How it is created does not effect how it is executed.

Generally speaking the regression test needs to be using SQL on IBM i so that the RDMLX DB layer is used to access the table. And this is forced by using the Session Value `IO_INTERFACE=*SQL`. There are macros in `x_glodef.h` which may effect this, but they were not used in the code as of 11th September 2023 (`X_DBM_USE_SQL` and `X_DBM_USE_NATIVE`). The default is to use Native IO on IBM i, and there are times when SQL is forced in the OAM as shown below.

If a BLOB or CLOB is in the list of requested fields, then that specific column is obtained using SQL, but the rest of the columns in the `SELECT` will be obtained as per the `IO_INTERFACE` setting and the logic described below.

A BLOB is used to ensure that the File is an RDMLX file and thus an OAM will be used. But whether or not Native IO is used is separate to that. Firstly setting the default to SQL (`IO_INTERFACE=*SQL`) will force ALL IO to be SQL. Secondly, if Native IO is the default, then most transactions will still use SQL as per this `if` statement:

```
      if ( ( pG->sFileNo == 0 )
          || ( pX_DBM->sDBMRequest == X_DBM_DELETE )
          || ( pX_DBM->sDBMRequest == X_DBM_DELETE_NEXT )
          || ( pX_DBM->sDBMRequest == X_DBM_INSERT )
          || ( pX_DBM->sDBMRequest == X_DBM_UPDATE )
          || ( pX_DBM->sDBMRequest == X_DBM_UPDATE_NEXT )
          || ( ( pX_DBM->sDBMRequest == X_DBM_FETCH )
              && ( pX_DBM->chWithRRNO == YES ) )
          || ( ( ( pX_DBM->sDBMRequest == X_DBM_FETCH )
                || ( pX_DBM->sDBMRequest == X_DBM_SELECT ) )
               && ( X_DBM_V7_OR_LATER )
               && ( pX_DBM->chLock == YES ) ) )
      {
         pX_DBM->fUseNativeIO = FALSE;
      }
```
The `FETCH` and `SELECT` tests above may be interpreted as use SQL if `FETCH` with RRNO, or its a `FETCH` or `SELECT` which is requesting a `LOCK`. Thus most `SELECT` statements will use Native IO by default.