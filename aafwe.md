${sqoop_connect3}

 RC=$?

     echo "${ProgramName}:INFO:  `date` : Return Code = \"${RC}\" from host \"${TDHOST}\" database \"${TDDATABASE}\" as \"${TDUSER}\"" >> ${LOG_FILE}
     if [ ${RC} != "0" ]
     then

          echo "${ProgramName}:ERROR:  sqoop import command failed with the below error code ...."  >> ${LOG_FILE}
          echo "${ProgramName}:ERROR:  Job aborted on  \"${TDHOST}\" database \"${TDDATABASE}\" as \"${TDUSER}\"" >> ${LOG_FILE}

          echo "==========================End of the script====================================" >> ${LOG_FILE}
          exit ${RC}
     else
        echo "${ProgramName}:INFO:  sqoop import command is successfully completed... at $(date)."  >> ${LOG_FILE}

        echo "${ProgramName}:INFO:  ${ProgramName} is Ending at $(date)."  >> ${LOG_FILE}

        echo "==========================End of the script====================================" >> ${LOG_FILE}

    fi