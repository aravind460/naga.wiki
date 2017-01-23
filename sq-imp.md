import java.security.InvalidKeyException;
import java.security.NoSuchAlgorithmException;
import java.security.spec.InvalidKeySpecException;

import javax.crypto.BadPaddingException;
import javax.crypto.IllegalBlockSizeException;
import javax.crypto.NoSuchPaddingException;

import com.jcraft.jsch.JSchException;

public class SqoopImport {


	public static void main(String[] args) throws InvalidKeyException, NoSuchAlgorithmException, NoSuchPaddingException, IllegalBlockSizeException, BadPaddingException, InvalidKeySpecException, JSchException {
		// TODO Auto-generated method stub
		SqoopShell.readBashScript();
		String status = SqoopConstants.RUNNING;
		SqoopRequestDetails request = new SqoopRequestDetails();
		request.setMappers(5);
		request.setSourcetable("vbcnvc");
		request.setSourcedatabase("GNS_jhfhdg_V_I");
		request.setSplitbycolumn("MEAS_PRD_COB_DT");
		request.setUsername("GbnvbA");
		request.setPassword("XXXXX");
        request.setInputsplitbyamp("");
		request.setStoragetarget("/data");
		request.setType("teradata");
		request.setStoragecompression("snappy codec");
		request.setStorageformat("avrodatafile");
        
		request.setLoadtype("full");
		status = new SqoopDAO().executeSqoopScripts(request);

		System.out.println(status);
	}

}