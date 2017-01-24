package com.Test.util;

import java.io.IOException;
import java.util.List;

import org.apache.hadoop.yarn.api.records.ApplicationReport;
import org.apache.hadoop.yarn.api.records.QueueInfo;
import org.apache.hadoop.yarn.client.api.YarnClient;
import org.apache.hadoop.yarn.conf.YarnConfiguration;
import org.apache.hadoop.yarn.exceptions.YarnException;





public class Test {
	public static void main(String[] args) throws YarnException, IOException {

		System.out.println("in main class");
		YarnConfiguration conf = new YarnConfiguration();
		YarnClient c = YarnClient.createYarnClient();
		c.init(conf);
		c.start();
		List<QueueInfo>  queues =c.getAllQueues();
		for (QueueInfo a:queues){
			System.out.println(a.getQueueName());
		}
		List<ApplicationReport> lsit=c.getApplications();
		for(ApplicationReport h:lsit){
			System.out.println(h.getApplicationId());
		System.out.println(h.getStartTime() );
		System.out.println(h.getTrackingUrl()  );
		System.out.println(h.getName()   );
		System.out.println(h.getProgress()  );
		}
		
		
}
}



command to execute hadoop jar  /hivestage/test/test-1.jar

sample output :

in main class
root.01ureg1hdpe_itt_res
root.01ureg1hdpe_bip_res
root.01ureg1hdpe_pgle_res
root.01ureg1hdpe_ibgt
root.default
application_1484743949304_6959
1484891311720
https://x01shdpeapp1a.sgp.dbs.com:8090/proxy/application_1484743949304_6959/jobhistory/job/job_1484743949304_6959
with
                bd_tbl as (
       ...0(Stage-69)
1.0
application_1484743949304_6958
1484891287596
https://x01shdpeapp1a.sgp.dbs.com:8090/proxy/application_1484743949304_6958/jobhistory/job/job_1484743949304_6958
with
                bd_tbl as (
       ...0(Stage-66)
1.0
application_1484743949304_6961
1484891323416
https://x01shdpeapp1a.sgp.dbs.com:8090/proxy/application_1484743949304_6961/jobhistory/job/job_1484743949304_6961
select distinct business_...cn_imex_ixqdwfev(Stage-1)
1.0