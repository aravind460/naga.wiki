package com.citi.db.dataimports;


import java.io.IOException;
import java.security.InvalidKeyException;
import java.security.NoSuchAlgorithmException;
import java.security.spec.InvalidKeySpecException;
import java.util.ArrayList;

import javax.crypto.BadPaddingException;
import javax.crypto.IllegalBlockSizeException;
import javax.crypto.NoSuchPaddingException;

import com.jcraft.jsch.JSchException;


public class SqoopDAO {


	String key;
	String hdfspath = "/sample";

	public String sqoopQueryGeneration(SqoopRequestDetails sb) throws IOException {
		String driver = "";
		String URL = "";
		String sqoopQuery = "";
		String destination = sb.getStoragetarget().toLowerCase();
		String userName = sb.getUsername();
		String encryptpassword = sb.getPassword();
		String tbName = sb.getSourcetable();
		String datafiletype = sb.getStorageformat();
		String splitbyColumn = sb.getSplitbycolumn();
		String compressiontype = sb.getStoragecompression();
		String loadType = sb.getLoadtype();
		long mapper = sb.getMappers();
		switch (sb.getType().toLowerCase()) {
		case "mysql":
			driver = SqoopConstants.MYSQL_DRIVER_CLASS;
			URL = SqoopConstants.MYSQL_CONNECTION_PREFIX;
			break;

		case "teradata":
			driver = SqoopConstants.TERADATA_DRIVER_CLASS;
			URL = SqoopConstants.TERADATA_CONNECTION_PREFIX + SqoopConstants.TERADATA_HOSTNAME + "/DATABASE="
					+ sb.getSourcedatabase();
			break;

		}

		switch (sb.getStoragecompression().toLowerCase()) {
		case "snappy codec":
			compressiontype = SqoopConstants.SNAPPY_CODEC_CLASS;
			break;
		default:
			compressiontype = "";
			break;
		}
		switch (datafiletype.toLowerCase()) {
		case "avro":
			datafiletype = "avrodatafile";
			break;
		case "text":
			datafiletype = "textfile";
			break;
		case "parquet":
			datafiletype = "parquetfile";
			break;
		case "sequence":
			datafiletype = "sequencefile";
			break;
		default:
			break;
		}

		String passwordDir = hdfspath.concat("/passwords");
		String passwordFile = passwordDir.concat("/" + sb.getRequestname() + ".enc");
		// HDFSUtil util = new HDFSUtil();
		// byte[] pwdarray = Base64.decodeBase64(encryptpassword);
		// util.writeFile(passwordFile, new ByteArrayInputStream(pwdarray),
		// false, "-rwx------"); //input-method

		if ("full".equalsIgnoreCase(loadType)) {
			sqoopQuery = "sqoop import  -Dorg.apache.sqoop.credentials.loader.class=org.apache.sqoop.util.password.CryptoFileLoader  -Dorg.apache.sqoop.credentials.loader.crypto.passphrase="
					+ key + " -Dorg.apache.sqoop.credentials.loader.crypto.salt=DESSSALTKEY --username " + userName
					+ " --password-file " + passwordFile + " --table " + tbName + " --as-" + datafiletype;

		} else {
			if ("monthly".equalsIgnoreCase(loadType) || "daily".equalsIgnoreCase(loadType)
					|| "adhoc".equalsIgnoreCase(loadType)) {
				// String startDate = sb.getStartdate();
				// String endDate = sb.getEnddate();
				String CriteriaColumn = sb.getCriteriacolumn();
				sqoopQuery = "sqoop import  -Dorg.apache.sqoop.credentials.loader.class=org.apache.sqoop.util.password.CryptoFileLoader  -Dorg.apache.sqoop.credentials.loader.crypto.passphrase="
						+ key + " -Dorg.apache.sqoop.credentials.loader.crypto.salt=DESSSALTKEY --username " + userName
						+ " --password-file " + passwordFile + " --query  " + "\"" + " select * from " + tbName;
				// + " WHERE (" + CriteriaColumn + " >'" + startDate + "' AND "
				// + CriteriaColumn + " <='" + endDate
				// + "' ) AND \\$CONDITIONS " + "\"";
			}
		}

		if (!compressiontype.isEmpty()) {
			sqoopQuery = sqoopQuery + " --compression-codec " + compressiontype;
		}
		if (sb.getMappers() > 1) {
			sqoopQuery = sqoopQuery + " -m " + mapper + " --split-by " + splitbyColumn;
		} else {
			sqoopQuery = sqoopQuery + " -m " + 1;
		}
		if (!sb.getInputsplitbyamp().isEmpty()) {
			sqoopQuery = sqoopQuery + " -- --input-method " + sb.getInputsplitbyamp();
		}
        
		sqoopQuery = sqoopQuery + " --connect " + URL + " --driver " + driver;

		switch (destination.toLowerCase()) {
		case "hdfs":
		case "hive":
			String targetDirectory = sb.getTargetdirectory();
			System.out.println(targetDirectory + "---------");
			sqoopQuery = sqoopQuery + " --target-dir " + targetDirectory
					+ " --delete-target-dir";
			break;
		}

		return sqoopQuery;

	}


	public String executeSqoopScripts( SqoopRequestDetails sqoop) throws InvalidKeyException, NoSuchAlgorithmException, NoSuchPaddingException, IllegalBlockSizeException, BadPaddingException, InvalidKeySpecException, JSchException  {
		String statusCode = SqoopConstants.FAILED;
		try {
			//HDFSUtil util = new HDFSUtil();
			String sqoopQuery = "";
			// ResourceBundle bundle = ResourceBundle.getBundle("parameters");
			// hdfspath = bundle.getString("hdfspath");
			// key = bundle.getString("key");
			//util.writeToOutPutStream(path, new Date() + " INFO: Generating Sqoop Query" + "\n");
			sqoopQuery = sqoopQueryGeneration(sqoop);
			//util.writeToOutPutStream(path, new Date() + " INFO: Generated Sqoop Query: " + sqoopQuery + "\n");
			// LOGGER.info(sqoopQuery);
			//util.writeToOutPutStream(path, new Date() + " INFO: Executing Sqoop Query" + "\n");

			 ArrayList<String> commands = new ArrayList<String>();
			// commands.add(0, "kinit -kt " + SqoopConstants.KEYTAB + " " +
		//	 SqoopConstants.PRINCIPAL);
			 commands.add(0,"sh /home/gff0276n/naga/sample.sh");
			 sqoopQuery="sqoop import -libjars /home/gff0276n/lib/sqoop-connector-teradata-1.2c5.jar,/home/gff0276n/lib/terajdbc4.jar,/home/gff0276n/lib/tdgssconfig.jar --driver com.teradata.jdbc.TeraDriver --connect jdbc:teradata://EDWDEV.NAM.NSROOT.NET/DATABASE=Q_AP_GNS_V72_V_I --table NC_PLN_AU_BAL_FACT --hive-table sqoop_test.NC_PLN_AU_BAL_FACT --username GNS_DERV_NA_DEP_QA --password G30534ns --num-mappers 5 --target-dir /user/gff0276n/NC_PLN_AU_BAL_FACT_8763574 --as-avrodatafile --create-hive-table --hive-overwrite --split-by MEAS_PRD_COB_DT -- --input-method split.by.amp";
			 
			 commands.add(1, sqoopQuery);
			System.out.println(sqoopQuery);
          String path ="";
			 statusCode = ShellUtil.executeShellCommands(commands, path);
			 System.out.println("status code"+ statusCode);
		} catch (IOException e) {
			System.out.println("Sqoop extraction process: " + e.getMessage());
		}
		return statusCode;
	}

}