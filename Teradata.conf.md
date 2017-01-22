
Teradata.conf 
---------
tdtest1:db_test1:tdtest1:teradata::
tdtest2:db_test2:tdtest2:teradata::
tdtest3:db_test3:tdtest3:teradata::
tdtest4:db_test4:tdtest4:teradata::
---------------

-------------

 cat passfile
Nagesh:Admin@123
-------


set_env.ksh

CODE_CLASSPATH=/home/gff0276n/lib/sqoop-connector-teradata-1.2c5.jar,/home/gff0276n/lib/terajdbc4.jar,/home/gff0276n/lib/tdgssconfig.jar
export $CODE_CLASSPATH