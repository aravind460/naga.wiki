if [ -z "$ENGINE_SETUP" ] ; then

export JAVA_HOME=/opt/jdk/1.8.0_91l64
export PATH=$JAVA_HOME/bin:$PATH

export PWP=/opt/pwp/3.0/

export DATABRIDGE_BASE=/home/gff0276n/databridge_virtualization/databridge_virtualization

export ACCESS_FILE=$DATABRIDGE_BASE/config/access.cf
export PWP_PASSWORD_FILE=$DATABRIDGE_BASE/config/password.cf

export PID_DIR="$PWD/pid"

export CLASSPATH=.
export CLASSPATH=$CLASSPATH:"$DATABRIDGE_BASE/CURRENT/*"
export CLASSPATH=$CLASSPATH:"$DATABRIDGE_BASE/lib/dependency/*"
export CLASSPATH=$CLASSPATH:"$PWP/lib/pwp.jar:$PWP/lib/RemotePwp.jar"

export SHUTDOWN_WAIT=20

export ENGINE_SETUP="DONE"
fi;
