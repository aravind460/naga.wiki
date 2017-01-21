#!/bin/bash


TDUSER=xxxxxxxxxxxx
TDPASS=XXXXXX
TDHOST=xxxxxxxxxxx
TDDB=xxxxxxxx
TDTABLE=xxxxxxxxxxxx
HIVEDB=test_ccar_100
HIVETABLE=$TDTABLE
JDBCURL=jdbc:teradata://$TDHOST/DATABASE=$TDDB
TARGET_DIR=/user/sp60465/cloudera/test_gns/$TDTABLE

## delete target hdfs dir if exist
hdfs dfs -rm -R -skipTrash /user/jk56807/cloudera/test_gns/$TDTABLE

CODE_CLASSPATH="/home/jk56807/naga/teradata/terajdbc4.jar,/home/jk56807/naga/teradata/tdgssconfig.jar,/home/jk56807/naga/teradata/sqoop-connector-teradata-1.2c5.jar"
run_dir="/home/jk56807/naga/teradata"
CODE_CLASSPATH1=""
for i in `ls $run_dir/*.jar`
do
CODE_CLASSPATH1=$CODE_CLASSPATH1:${i}
done


export CLASSPATH=$CLASSPATH:${CODE_CLASSPATH1}
echo $ "libjars are -- ${CODE_CLASSPATH}\n\n"
echo "Calling Sqoop"
sqoop import \
-libjars ${CODE_CLASSPATH} \
--driver com.teradata.jdbc.TeraDriver \
--connect $JDBCURL \
--table $TDTABLE \
--hive-table ${HIVEDB}.${HIVETABLE} \
--username $TDUSER \
--password $TDPASS \
--num-mappers 5 \
--target-dir $TARGET_DIR \
--as-avrodatafile \
--create-hive-table \
--hive-overwrite \
--split-by MEAS_PRD_COB_DT \
---------------------------------------------------------------------------------------------------------------------------------------
sqoop import \
-libjars /home/gff0276n/lib/sqoop-connector-teradata-1.2c5.jar,/home/gff0276n/lib/terajdbc4.jar,/home/gff0276n/lib/tdgssconfig.jar \
--driver com.teradata.jdbc.TeraDriver \
--connect jdbcurl \
--table xxxxxxx \
--hive-table xxxxx \
--username xxxxxx \
--password xxxxx \
--num-mappers 5 \
--target-dir /user/gff0276n/NC_PLN_AU_BAL_FACT_3 \
--as-avrodatafile \
--create-hive-table \
--hive-overwrite \
--split-by MEAS_PRD_COB_DT \
-- --input-method split.by.amp \