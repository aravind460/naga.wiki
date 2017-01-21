#!/bin/ksh

. ./setenv.ksh
export PWP=/opt/pwp/3.0/

if [ -z "$PWP_KEY" -a -z "$PWP_FD" ] ; then
while getopts a: name
do
case $name in
a) ACCESS_FILE="$OPTARG";;
esac
done
exec ${PWP}/bin/pwpl -a $ACCESS_FILE -- $0 "$@"
fi;

export ENGINE_NAME=$1;
export ENGINE_PID=$$

PID_FILE="$PID_DIR/$ENGINE_NAME.$ENGINE_PID.running"
echo $PID_FILE
touch $PID_FILE


ENGINE_CMD="java  -Xms2g -Xmx4g"

ENGINE_CMD="$ENGINE_CMD -DdataBridgeBase=$DATABRIDGE_BASE"
ENGINE_CMD="$ENGINE_CMD -DengineinstanceId=$ENGINE_NAME"
ENGINE_CMD="$ENGINE_CMD -Dlogback.configurationFile=$PWD/conf/logback.xml"
ENGINE_CMD="$ENGINE_CMD -Dext.properties.dir=$PWD/conf"
ENGINE_CMD="$ENGINE_CMD -DengineId=10"
ENGINE_CMD="$ENGINE_CMD -DPWP_FD=$PWP_FD"
ENGINE_CMD="$ENGINE_CMD -DPWP_PORT=$PWP_PORT"
ENGINE_CMD="$ENGINE_CMD -Doracle.jdbc.useFetchSizeWithLongColumn=true"


ENGINE_CMD="$ENGINE_CMD com.citi.db.virtualization.job.ExtractAndLoadGroovyJob"

echo $ENGINE_CMD
exec $ENGINE_CMD
