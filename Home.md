. ./setenv.ksh

ENGINE_USAGE="Usage: $0 {\e[00;32mstart\e[00m|\e[00;31mstop\e[00m|\e[00;31mkill\e[00m|\e[00;32mstatus\e[00m|\e[00;31mrestart\e[00m} <engine-name>"

export ENGINE_NAME=$2
export ENGINE_PID=`ls -1 $PID_DIR/ | grep -w $ENGINE_NAME | grep running |cut -d"." -f2`
echo "ENGINE_NAME=[$ENGINE_NAME] ENGINE_PID=[$ENGINE_PID]"


start() {
        if [ -n "$ENGINE_PID" ]
        then
                echo -e "\e[00;31m Engine[$ENGINE_NAME] is already running (pid: $ENGINE_PID)\e[00m"
        else
                echo -e "\e[00;32mStarting Engine [$ENGINE_NAME]\e[00m"
                launch_java.ksh "$ENGINE_NAME"  > $DATABRIDGE_BASE/cluster/engine-10/logs/$ENGINE_NAME.`date +"%Y-%m-%d_%H%M%S"`.stdout 2>&1 &
#               status
        fi
  return 0
}

status(){
          echo "$ENGINE_PID"
          if [ -n "$ENGINE_PID" ]
            then echo -e "\e[00;32mEngine[$ENGINE_NAME] is running with pid: $ENGINE_PID\e[00m"
          else
            echo -e "\e[00;31mEngine is not running\e[00m"
            return 3
          fi
}

stop() {
        echo -e "\e[00;31mStopping Engine[$ENGINE_NAME] $ENGINE_PID\e[00m"
          if [ -n "$ENGINE_PID" ]
            then echo -e "\e[00;32mEngine[$ENGINE_NAME] is running with pid: $ENGINE_PID\e[00m"
                kill -9 $ENGINE_PID
                PID_FILE_RUNNING="$PID_DIR/$ENGINE_NAME.$ENGINE_PID.running"
                PID_FILE_STOPPED="$PID_DIR/$ENGINE_NAME.$ENGINE_PID.stopped"
                mv $PID_FILE_RUNNING $PID_FILE_STOPPED
          else
            echo -e "\e[00;31mEngine is not running\e[00m"
            return 3
          fi
}

case $1 in
        start)
          start
        ;;
        stop)
          stop
        ;;
        restart)
          stop
          start
        ;;
        status)
                status
                exit $?
        ;;
        kill)
                terminate
        ;;
        *)
                echo -e $ENGINE_USAGE
        ;;
esac
exit 0