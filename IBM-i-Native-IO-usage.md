There is an option to control whether a table is created using SQL or Native methods. By default Native is used unless a BLOB or CLOB column is in the table. It can be forced to always use SQL using the System Definition `Always Build Using SQL (IBM i)`.

How it is created does not effect how it is executed.

If a BLOB or CLOB is in the list of requested fields, then that specific column is obtained using SQL, but the rest of the columns in the `SELECT` will be obtained as per the pX_DBM->fUseNativeIO setting and the logic described below.

A BLOB is used to ensure that the File is an RDMLX file and thus an OAM will be used, but you could actually add ANY RDMLX column type to force that. 

But whether or not Native IO is used is separate to that. If Native IO is the default, then most transactions will still use SQL as per this `if` statement:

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
The logic above may be interpreted as use SQL for all Physical File IO. For Logical Views all `DELETE`, `INSERT` and `UPDATE` requests use SQL. And further, for LVs, SQL will be used if `FETCH` with RRNO, or its a `FETCH` or `SELECT` which is requesting a `LOCK`. Thus most `SELECT` statements that use Logical Views will use Native IO by default.