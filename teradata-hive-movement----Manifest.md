#!/bin/bash
################################################################################
#
# Name:  RunScript
#
# Usage:

declare Version="1.0.0"
ProgramName="$(basename $0)"
#
################################################################################
#  ./maintest_v2.sh -u Nagesh -s tdtest4 -o Naguserid  -O /usr/outfile.out -S Source_table -D Dest_table -a tdhvload -b HIVEDB -m 5 -f avro -j MEAS_PRD_COB_DT
#  ./maintest.sh -u Nagesh -s Source_table -o Naguserid -p /usr/passwd -O /usr/outfile.out -k Source_table -D Dest_table
#  Script options
#~dwdba/Production_Jobs/common/RunScript \
#    -O ${datafile} \
#    -o dwdba \
#    -f /u/users/greenplum/Production_Jobs/AutomatedGreenplumNOXTableCleanup/AutomatedGreenplumNOXTableCleanup-extract.psql \
#    -s ~dwdba/Production_Jobs/common/greenplum/cfg/${GreenplumSystem} \
#    -p /u/users/greenplum/.pass/passfile \
#    -u wm_dba_reports
################################################################################
#
# Parse the command line parameters.
#

while getopts j:f:m:b:a:D:S:h:o:O:p:s:u:D:S:k opt; do
  case $opt in
# "a" is short for Application
    a  ) PasswordFileApplication=$OPTARG ;;
# "b" is short for Hive database name
    b  ) HDDBName=$OPTARG ;;
# "m" is short for number of mappers
    m  ) MapperNumber=$OPTARG ;;
# "f" is short for File format
    f  ) FileFormat=$OPTARG ;;
# "j" is short for split by column name
    j  ) SplitCol=$OPTARG ;;
# "h" is short for help
    h  ) echo -e "usage: ${usage}" ;
         exit 0 ;;
# "o" is short for operating system user
    o  ) PasswordFileOSuser=$OPTARG ;;
# "O" is short for Output file name
    O  ) OutputFileName=$OPTARG ;;
# "p" is short for password file
    p  ) PasswordFile=$OPTARG ;;
# "s" is short for (Teradata) system
    s  ) TeradataSystem=$OPTARG ;;
# "u" is short for (Teradata) user
    u  ) TeradataUser=$OPTARG ;;
# "S" is short for Teradata Source table name
    S  ) TDSourceTbl=$OPTARG ;;
# "D" is short for (Teradata) user
    D  ) HV_Dest_Tbl=$OPTARG ;;

  esac
done
#


#export ENGINE_PID=`ps -ef| grep ${PasswordFileApplication} | grep -v grep  |cut -d" " -f2`
#echo " Application Process id :  ${ENGINE_PID}"


APP_HOME=/Users/choppv/Desktop/unix
LOG_FILE=$APP_HOME/log/mailtest.log
PASS_FILE=$APP_HOME/passfile
TARGET_DIR=/user/gff0276n/${TDSourceTbl}_`date +"%Y-%m-%d_%H%M%S"`

echo " Target Directory in Hive  : ${TARGET_DIR} "

echo " OPT arguments : = \"${*}\""
# Diplay the parameters to be used at runtime.
#
#cd /Users/choppv/PycharmProjects/NagScripts
#/Users/choppv/Desktop/unix
echo "==============================================================" >> ${LOG_FILE}
echo "${ProgramName}:INFO:  ${ProgramName} is starting at $(date)."  >> ${LOG_FILE}
echo "${ProgramName}:INFO:  Parameters in Effect:"  >> ${LOG_FILE}

echo "${ProgramName}:INFO:              Operating System User Name = \"${PasswordFileOSuser}\"" >> ${LOG_FILE}
echo "${ProgramName}:INFO:                      Password File Name = \"${PasswordFile}\"" >> ${LOG_FILE}
echo "${ProgramName}:INFO:              Teradata System File Name = \"${TeradataSystem}\"" >> ${LOG_FILE}
echo "${ProgramName}:INFO:                     Teradata User Name = \"${TeradataUser}\"" >> ${LOG_FILE}
echo "${ProgramName}:INFO:                     Teradata User Name = \"${TeradataUser}\"" >> ${LOG_FILE}
echo "${ProgramName}:INFO:              Teradata Source Table Name = \"${TDSourceTbl}\"" >> ${LOG_FILE}
echo "${ProgramName}:INFO:                 Hive Destination Table Name = \"${HV_Dest_Tbl}\"" >> ${LOG_FILE}
echo "${ProgramName}:INFO:                 Hive Database Name = \"${HDDBName}\"" >> ${LOG_FILE}
echo "${ProgramName}:INFO:                 Total num-mappers = \"${MapperNumber}\"" >> ${LOG_FILE}
echo "${ProgramName}:INFO:                 File Format = \"${FileFormat}\"" >> ${LOG_FILE}
echo "${ProgramName}:INFO:                 Split by Column  = \"${SplitCol}\"" >> ${LOG_FILE}
echo "${ProgramName}:INFO:                 Password File Application Name = \"${PasswordFileApplication}\"" >> ${LOG_FILE}
echo "=============================================================="


eval TeradataSystemFile="$APP_HOME/Teradata.conf"

echo ${TeradataSystemFile}
echo ${TeradataSystem}
i=`cat ${TeradataSystemFile} | grep ${TeradataSystem}`
echo " Teradata config file $i "
 export TDUSER=${TeradataUser}
     export TDHOST=`echo $i | cut -f1 -d:`
     export TDDATABASE=`echo $i | cut -f2 -d:`
     export TDEHOST=`echo $i | cut -f3 -d:`
    export TDPASSWORD=`cat ${PASS_FILE} | grep ${TeradataUser} | cut -f2 -d:`
#    Check for success in decrypting the password.  Abort if not available.
     if [ ! -z "${TDPASSWORD}" ]; then
          echo "${ProgramName}:INFO:                     Teradata User Name = \"${TDUSER}\"" >> ${LOG_FILE}
          echo "${ProgramName}:INFO:                     Teradata Host Name = \"${TDHOST}\"" >> ${LOG_FILE}
          echo "${ProgramName}:INFO:                 Teradata Database Name = \"${TDDATABASE}\"" >> ${LOG_FILE}
          echo "${ProgramName}:INFO:             Teradata \"Short Host Name\" = \"${TDEHOST}\"" >> ${LOG_FILE}
          echo "${ProgramName}:INFO:             Teradata \"Short password\" = \"${TDPASSWORD}\"" >> ${LOG_FILE}
    #      echo "${ProgramName}:ERROR: Unable to retrieve encrypted password.  Aborting..."  >> ${LOG_FILE}
   #       exit 99
     fi

JDBCURL=jdbc:teradata://$TDHOST/DATABASE=${TDDATABASE}


source ${APP_HOME}/set_env.ksh

sqoop_connect="sqoop import \
-libjars ${CODE_CLASSPATH} \
--driver com.teradata.jdbc.TeraDriver \
--connect $JDBCURL \
--table $TDSourceTbl \
--hive-table ${HDDBName}.${HV_Dest_Tbl} \
--username $TDUSER \
--password $TDPASSWORD \
--target-dir $TARGET_DIR \
--create-hive-table \
--hive-overwrite \
-- --input-method split.by.amp \
 "

if [  -z ${MapperNumber} ]; then
echo "${ProgramName}:INFO:                 Total num-mappers is not specified " >> ${LOG_FILE}
sqoop_connect1=${sqoop_connect}
else
sqoop_connect1="${sqoop_connect}  --num-mappers  ${MapperNumber} "
fi

echo " sqoop connect is :   ${sqoop_connect1} "

if [  -z ${FileFormat} ]; then
    echo -e "${ProgramName}: File format variable is not passed -f option : " >> ${LOG_FILE}
    sqoop_connect2="${sqoop_connect1}"
else

    case ${FileFormat} in
        # "av" is short for Application
        av  ) sqoop_connect2="${sqoop_connect1}  --as-avrodatafile" ;;
        # "pa" is short for Hive database name
        pa  ) sqoop_connect2="${sqoop_connect1}  --as-parquetfile" ;;
        # "se" is short for Hive database name
        se  ) sqoop_connect2="${sqoop_connect1}  --as-sequencefile" ;;
        # "tx" is short for Hive database name
        tx  ) sqoop_connect2="${sqoop_connect1}  --as-textfile" ;;
        *   )  sqoop_connect2="${sqoop_connect1}" ;
              echo "${ProgramName}:INFO:  Default File Format has been selected " >> ${LOG_FILE};;
    esac
fi


####--split-by column name  \

if [  -z ${SplitCol} ]; then
echo "${ProgramName}:INFO:                 Split by Column is not specified " >> ${LOG_FILE}
sqoop_connect3=${sqoop_connect2}
else
sqoop_connect3="${sqoop_connect2}  --split-by  ${SplitCol} "
fi


echo " sqoop connect is :   ${sqoop_connect3} "


echo "${ProgramName}:INFO:  ${ProgramName} is Ending at $(date)."  >> ${LOG_FILE}
echo "==========================End of the script====================================" >> ${LOG_FILE}