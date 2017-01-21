package com.demo.sqoop;

public class SqoopImport {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		String status = SqoopConstants.RUNNING;
		SqoopRequestDetails request = new SqoopRequestDetails();
		request.setMappers(5);
		request.setSourcetable("NC_PLN_AU_BAL_FACT");
		request.setSourcedatabase("Q_AP_GNS_V72_V_I");
		request.setSplitbycolumn("MEAS_PRD_COB_DT");
		request.setUsername("GNS_DERV_NA_DEP_QA");
		request.setPassword("XXXXX");

		request.setStoragetarget("/data");
		request.setType("teradata");
		request.setStoragecompression("snappy codec");
		request.setStorageformat("avrodatafile");

		request.setLoadtype("full");
		status = new SqoopDAO().executeSqoopScripts(request);

		System.out.println(status);
	}

}
