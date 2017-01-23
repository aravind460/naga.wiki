package com.citi.db.dataimports;



public class SqoopRequestDetails {

	
	private int requestid;
	private String requestname;
	private int serverid;
	private String sourcedatabase;
	private String sourcetables;
	private String sourcetable;
	private String username;
	private String password;
	private String storagetarget;
	private String inputsplitbyamp;

	public int getRequestid() {
		return requestid;
	}

	public void setRequestid(int requestid) {
		this.requestid = requestid;
	}

	public String getRequestname() {
		return requestname;
	}

	public void setRequestname(String requestname) {
		this.requestname = requestname;
	}

	public int getServerid() {
		return serverid;
	}

	public void setServerid(int serverid) {
		this.serverid = serverid;
	}

	public String getSourcedatabase() {
		return sourcedatabase;
	}
	public String getInputsplitbyamp() {
		return inputsplitbyamp;
	}

	public void setInputsplitbyamp(String inputsplitbyamp) {
		this.inputsplitbyamp = inputsplitbyamp;
	}

	public void setSourcedatabase(String sourcedatabase) {
		this.sourcedatabase = sourcedatabase;
	}

	public String getSourcetables() {
		return sourcetables;
	}

	public void setSourcetables(String sourcetables) {
		this.sourcetables = sourcetables;
	}

	public String getSourcetable() {
		return sourcetable;
	}

	public void setSourcetable(String sourcetable) {
		this.sourcetable = sourcetable;
	}

	public String getUsername() {
		return username;
	}

	public void setUsername(String username) {
		this.username = username;
	}

	public String getPassword() {
		return password;
	}

	public void setPassword(String password) {
		this.password = password;
	}

	public String getStoragetarget() {
		return storagetarget;
	}

	public void setStoragetarget(String storagetarget) {
		this.storagetarget = storagetarget;
	}

	public String getStorageformat() {
		return storageformat;
	}

	public void setStorageformat(String storageformat) {
		this.storageformat = storageformat;
	}

	public String getStoragecompression() {
		return storagecompression;
	}

	public void setStoragecompression(String storagecompression) {
		this.storagecompression = storagecompression;
	}

	public String getTargetdirectory() {
		return targetdirectory;
	}

	public void setTargetdirectory(String targetdirectory) {
		this.targetdirectory = targetdirectory;
	}

	public String getCriteriacolumn() {
		return criteriacolumn;
	}

	public void setCriteriacolumn(String criteriacolumn) {
		this.criteriacolumn = criteriacolumn;
	}

	public int getMappers() {
		return mappers;
	}

	public void setMappers(int mappers) {
		this.mappers = mappers;
	}

	public String getSplitbycolumn() {
		return splitbycolumn;
	}

	public void setSplitbycolumn(String splitbycolumn) {
		this.splitbycolumn = splitbycolumn;
	}

	public String getRowkey() {
		return rowkey;
	}

	public void setRowkey(String rowkey) {
		this.rowkey = rowkey;
	}

	public String getLoadtype() {
		return loadtype;
	}

	public void setLoadtype(String loadtype) {
		this.loadtype = loadtype;
	}

	public String getProvisionstatus() {
		return provisionstatus;
	}

	public void setProvisionstatus(String provisionstatus) {
		this.provisionstatus = provisionstatus;
	}

	public String getRequestedby() {
		return requestedby;
	}

	public void setRequestedby(String requestedby) {
		this.requestedby = requestedby;
	}

	public String getServername() {
		return servername;
	}

	public void setServername(String servername) {
		this.servername = servername;
	}

	public String getServerhost() {
		return serverhost;
	}

	public void setServerhost(String serverhost) {
		this.serverhost = serverhost;
	}

	public String getServerport() {
		return serverport;
	}

	public void setServerport(String serverport) {
		this.serverport = serverport;
	}

	public String getType() {
		return type;
	}

	public void setType(String type) {
		this.type = type;
	}
	private String storageformat;
	private String storagecompression;
	private String targetdirectory;
	private String criteriacolumn;
	private int mappers;
	private String splitbycolumn;
	private String rowkey;
	private String loadtype;
	private String provisionstatus;
	private String requestedby;
	// private ServerDetails serverdetails;
	private String servername;
	private String serverhost;
	private String serverport;
	private String type;

}
