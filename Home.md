cat output.log |egrep 'job_|running'| awk '{ print $6}'| uniq > nag.out

