package com.citi.yarn.service;
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.StringReader;
import java.net.HttpURLConnection;
import java.net.MalformedURLException;
import java.net.URL;
import java.security.KeyManagementException;
import java.security.NoSuchAlgorithmException;
import java.security.cert.X509Certificate;
import java.util.ArrayList;
import java.util.List;

import javax.net.ssl.HttpsURLConnection;
import javax.xml.bind.JAXBContext;
import javax.xml.bind.JAXBException;
import javax.xml.bind.Unmarshaller;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.PropertySource;
import org.springframework.core.env.Environment;

import com.sun.jersey.api.json.JSONJAXBContext;
import com.sun.jersey.api.json.JSONUnmarshaller;
import com.sun.net.ssl.SSLContext;
import com.sun.net.ssl.TrustManager;
import com.sun.net.ssl.X509TrustManager;
import com.yarn.app.pojo.App;
import com.yarn.app.pojo.Application;
import com.yarn.cluster.pojo.Cluster;
import com.yarn.cluster.pojo.ClusterMetrics;


public class YarnExtract {
	

	@SuppressWarnings({ "unchecked", "rawtypes" })
	public static void main(String args[])
	{
		List list = new ArrayList<App>();
		try {
			//list = checkParams("CLUSTER","https://bdgtr015x02h2.nam.nsroot.net","8090","");
			//list.addAll(checkParams("APPLICATION","http://bdgtmaster02i1d.nam.nsroot.net","8088","application_1482617501953_2740"));
//			list.addAll(checkParams("APPLICATION","http://bdgtmaster03h1d.nam.nsroot.net","8088","application_1482617501953_2740"));
			list.addAll(checkParams("APPLICATION","https://bdgtr015x02h2.nam.nsroot.net","8090","application_1483204990311_13881"));
			//list.addAll(checkParams("APPLICATION","https://bdgtr015x02h2.nam.nsroot.net","8090","application_1478971921183_50478"));
			//list.addAll(checkParams("APPLICATION","http://bdgtmaster02i1d/","8088","application_1481417041452_47839"));
			System.out.println(list.toString().indexOf("]",1));
			System.out.println(list.toString().indexOf("[",2));
			System.out.println(list.toString().substring(17, 118).replaceAll("=", ":"));
			
		} catch (KeyManagementException e) {
			e.printStackTrace();
		} catch (NoSuchAlgorithmException e) {
			e.printStackTrace();
		}catch(Exception e)
		{
			e.printStackTrace();
		}
	}
	
	public List getMetrics(String webserviceType, String serverId, String serverPort, String applicationId){
		
		List<App> list = new ArrayList<App>();
		String appMetrics = null;
		try {
			//list = checkParams("CLUSTER","https://bdgtr015x02h2.nam.nsroot.net","8090","");
			//list.addAll(checkParams("APPLICATION","https://bdgtr015x02h2.nam.nsroot.net","8090","application_1478971921183_50478"));
			list.addAll(checkParams(webserviceType , serverId, serverPort, applicationId));
			
			
			
		} catch (KeyManagementException e) {
			e.printStackTrace();
		} catch (NoSuchAlgorithmException e) {
			e.printStackTrace();
		}catch(Exception e)
		{
			e.printStackTrace();
		}
		return list;
	}
	
	@SuppressWarnings("rawtypes")
	private static List checkParams(String identifier, String serverName, String portNo, String additionalId) throws KeyManagementException, NoSuchAlgorithmException
	{
		String jsonString = "";
		UrlFormatter uObj = new UrlFormatter();
		
		uObj.setServerName(serverName.trim());
		uObj.setPortnumber(":"+portNo.trim());
		uObj.setSpecificId("/"+additionalId.trim());
		
		switch(ServiceEnums.valueOf(identifier).value())
		{
		case 1:
			uObj.setSpecific_Path("apps");
			break;
		case 2:
			uObj.setSpecific_Path("metrics");
			break;
		}
		
		jsonString = establishConnectionAndFetch(uObj.toString());
		//System.out.println(jsonString);
		List listPojos =  processJson(jsonString,ServiceEnums.valueOf(identifier).value());
		//System.out.println("JSON:: "+processJson(jsonString,ServiceEnums.valueOf(identifier).value()));
		return listPojos;
	}
	
	private static List<Object> processJson(String jsonString,int value)
	{
		List<Object> list = new ArrayList<Object>();
		switch(value)
		{
		case 1:
			Application a = configJSonToPOJOConverter(jsonString,Application.class);
			App ap = a.getApp();
			//System.out.println("App::"+jsonString);
			if ("SUCCEEDED".equalsIgnoreCase(ap.getFinalStatus())){
				ap.setLogsData(readLogs(ap.getAmContainerLogs()));
			}
			list.add(ap);
			break;
		case 2:
			Cluster c = configJSonToPOJOConverter(jsonString,Cluster.class);
			ClusterMetrics cm =  c.getClusterMetrics();
			list.add(cm);
			break;
		}
		return list;
		
	}
	
	/**
	 * @param logloc
	 * @return
	 */
	private static String readLogs(String logloc) {
        URL logsPage = null;
        BufferedReader in;
        
        try {
			logsPage= new URL(logloc);
		} catch (MalformedURLException e1) {
			// TODO Auto-generated catch block
			e1.printStackTrace();
			return null;
		}
        
		try {
			in = new BufferedReader(
			new InputStreamReader(logsPage.openStream()));
			String inputLine;
			StringBuilder build = new StringBuilder();
	        while ((inputLine = in.readLine()) != null){
	            build.append(inputLine);
	        }
	        in.close();
	        return build.toString();
		} catch (IOException e) {
			
			return null;
		}
	}
	
	private static String establishConnectionAndFetch(String urlpath) throws NoSuchAlgorithmException, KeyManagementException
	{
		TrustManager[] trustAllCerts = new TrustManager[] { new X509TrustManager() {
		      public java.security.cert.X509Certificate[] getAcceptedIssuers() {
		        return null;
		      }

			@Override
			public boolean isClientTrusted(X509Certificate[] arg0) {
				return true;
			}

			@Override
			public boolean isServerTrusted(X509Certificate[] arg0) {
				return true;
			}
		    } };

		   /* SSLContext sc = SSLContext.getInstance("SSL");
		    sc.init(null, trustAllCerts, new java.security.SecureRandom());
		    HttpsURLConnection.setDefaultSSLSocketFactory(sc.getSocketFactory());*/

		    StringBuilder sb = new StringBuilder("");
		  try {
			  URL url = new URL(urlpath);
			  HttpURLConnection conn = (HttpURLConnection) url.openConnection();
			  conn.setRequestMethod("GET");
			  conn.setRequestProperty("Accept", "application/json");
	
				if (conn.getResponseCode() != 200) {
					throw new RuntimeException("Failed : HTTP error code : "
							+ conn.getResponseCode());
				}
	
			BufferedReader br = new BufferedReader(new InputStreamReader(
				(conn.getInputStream())));
	
			String output;
			
			while ((output = br.readLine()) != null) {
				sb.append(output);
			}
			
			conn.disconnect();
	
		  } catch (MalformedURLException e) {
	
			e.printStackTrace();
	
		  } catch (IOException e) {
	
			e.printStackTrace();
	
		  } catch (Exception e) {
			e.printStackTrace();
		}
		  return sb.toString();
	}
	
	
	public static <T> T configJSonToPOJOConverter(String x, Class<T> type) {
		JAXBContext jc;
			
		try {
			jc = JAXBContext.newInstance(type);
			Unmarshaller unm = jc.createUnmarshaller();
			JSONUnmarshaller JNUM = JSONJAXBContext.getJSONUnmarshaller(unm, null);
			T w = JNUM.unmarshalFromJSON(new StringReader(x), type);
			return w;
		} catch (JAXBException e) {
			//System.out.println(e.toString());
		}

		return null;
	}
	
