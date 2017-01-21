#!/bin/bash


TDUSER=GNS_DERV_NA_DEP_QA
TDPASS=XXXXXX
TDHOST=EDWDEV.NAM.NSROOT.NET
TDDB=Q_AP_GNS_V72_V_I
TDTABLE=NC_PLN_AU_BAL_FACT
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