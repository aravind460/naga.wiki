import java.io.IOException;
import java.util.Properties;
import com.cloudera.sqoop.SqoopOptions;
import com.cloudera.sqoop.SqoopOptions.FileLayout;
import com.cloudera.sqoop.tool.ImportTool;


@SuppressWarnings("deprecation")
public class DemoJob {
	
	static Properties prop =new Properties();
	
	public static void main(String[] args) throws IOException  {
		prop=Property.getProperty();
		
       SqoopOptions options = new SqoopOptions();//you need this code 
        options.setDriverClassName(prop.getProperty("JDBCCLASS"));
        options.setConnectString(prop.getProperty("jdbc:teradata://$TDHOST/DATABASE=$TDDB"));// conncetion url
        options.setUsername(prop.getProperty("TDUSER"));
	    options.setPassword(prop.getProperty("TDPASS"));
	    //options.setTableName("TDTABLE");//optional when query is set
	    options.setSqlQuery(prop.getProperty("QUERY"));
	    options.setNumMappers(5);
	    options.setSplitByCol(prop.getProperty("SPLITBYCOLUMN"));
	    options.setFileLayout(FileLayout.AvroDataFile); 
	    options.setTargetDir(prop.getProperty("TARGET_DIR"));
	   /* ImportTool impTool = new ImportTool();
	    System.out.println(impTool.getToolName());
	   
	    try{
		   impTool.run(options);
		   System.out.println("Run satered");
		}catch(Exception e){
		   e.printStackTrace();
	    }
	    System.out.println("end of the class");
	   */
	    
	   new ImportTool().run(options);
	}

}
sqoop import \
-libjars /home/sqoop-connector-teradata-1.2c5.jar,/home/lib/terajdbc4.jar,/home/lib/tdgssconfig.jar \
--driver com.teradata.jdbc.TeraDriver \
--connect jdbc:teradata://TDHOST/DATABASE=TDDB \
--table NC_PLN_AU \
--hive-table sqoop_test.NC_PLN_AU \
--username xxxxxx\
--password xxxxxx \
--num-mappers 5 \
--target-dir /user/xxx \
--as-textfile \
--create-hive-table \
--split-by MEAS_ID \
-- --input-method split.by.amp