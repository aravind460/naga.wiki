package com.demo.sqoop;

import java.io.IOException;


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


	public String executeSqoopScripts( SqoopRequestDetails sqoop)  {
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

			// ArrayList<String> commands = new ArrayList<String>();
			// commands.add(0, "kinit -kt " + SqoopConstants.KEYTAB + " " +
			// SqoopConstants.PRINCIPAL);
			// commands.add(1, sqoopQuery);
			System.out.println(sqoopQuery);

			// statusCode = ShellUtil.executeShellCommands(commands, path);
		} catch (IOException e) {
			System.out.println("Sqoop extraction process: " + e.getMessage());
		}
		return statusCode;
	}

}
