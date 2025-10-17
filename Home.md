Welcome to the com.castsoftware.uc.sendcredentials.blackboxes wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RNs)

<a name="introduction"></a>
# Introduction 
This extension provides a blackbox file defining additional `sendCredential methods` from several frameworks not covered by the standard configuration. The extension defines these methods as target for **CWE-798: Use of hard-coded credentials**.

<a name="situation"></a>
# In what situation should you install this extension?
When you are running AIP 8.3.x and your JEE or .NET application uses some unsupported DBCP, JDBC, SSH, FTP, SMTP or other libraries having sendCredendial methods, and you want to enable User input check Data flow analyzer with accurate results for the rule **CWE-798: Use of hard-coded credentials**.

For AIP 8.3.38 and above, only a subset of this custom extension is required, since the previous definitions have been integrated in AIP predefined methods.  

How can one notice such a configuration is required ?
When a `sendCredential method` is listed in the SecurityAnalyzer.log after the message :    
**`2018-11-17 11:14:52,870 WARN  SecurityAnalyzer.BlackboxDynamic BlackboxInputsAndTargets Method without implementation:`**    
Please note that sendCredential methods are usually named: `setUser`, `setUsername`, `setPassword`, `setCredential` but also `getConnection`, ...    

**List of supported libraries and classes** (partial support) for the last release :    

| Library name             | class package name                        | promoted in AIP since V. |
| -------------------------|:----------------------------------------- |:----------------------- |
| c3p0                     | com.mchange.v2.c3p0.ComboPooledDataSource             | 8.3.16 |
| c3p0                     | com.mchange.v2.c3p0.AbstractComboPooledDataSource     | 8.3.16 |
| c3p0                     | com.mchange.v2.c3p0.impl.AbstractPoolBackedDataSource | 8.3.16 |
| c3p0                     | com.mchange.v2.c3p0.PoolBackedDataSource              | 8.3.16 |
| Apache Commons DBCP      | org.apache.commons.dbcp.datasources.PerUserPoolDataSource | 8.3.16  |     
| Apache Commons DBCP      | org.apache.commons.dbcp.datasources.SharedPoolDataSource  | 8.3.16  |   
| Apache Commons DBCP v2   | org.apache.commons.dbcp2.BasicDataSource              | 8.3.16  |
| Apache Commons DBCP v2   | org.apache.commons.dbcp2.PoolingDataSource            | 8.3.16  |
| PostgreSQL JDBC Driver   | org.postgresql.ds.common.BaseDataSource               | 8.3.16  |
| PostgreSQL JDBC Driver   | org.postgresql.ds.common.PGSimpleDataSource           | 8.3.16  |
| IBM Data Server Driver for JDBC and SQLJ | com.ibm.db2.jcc.DB2BaseDataSource       | 8.3.16  |
| IBM Data Server Driver for JDBC and SQLJ | com.ibm.db2.jcc.DB2SimpleDataSource     | 8.3.16  |
| IBM Data Server Driver for JDBC and SQLJ | com.ibm.db2.jcc.DB2ConnectionPoolDataSource  | 8.3.16  |
| IBM Data Server Driver for JDBC and SQLJ | com.ibm.db2.jcc.DB2XADataSource         | 8.3.16  |
| HikariCP                 | com.zaxxer.hikari.HikariConfig                          | 8.3.16  | 
| HikariCP                 | com.zaxxer.hikari.HikariConfigMXBean                    | 8.3.16  | 
| Jsch                     | com.jcraft.jsch.Session                                 | 8.3.16  |
| Jsch                     | com.jcraft.jsch.JSch                                    | 8.3.16  |
| SecureBlackbox.SFTP      | SecureBlackbox.SFTPClient.TElSimpleSFTPClient           | 8.3.16 |
| SecureBlackbox.SFTP .NET | SBSimpleSftp.TElSimpleSFTPClient                        | 8.3.16  |
| Ganymede SSH-2           | ch.ethz.ssh2.Connection                                 | 8.3.16  |
| Java Simplified Encryption | org.jasypt.encryption.pbe.config.SimpleStringPBEConfig| 8.3.16 |
| Zip4j                    | net.lingala.zip4j.model.ZipParameters                   | 8.3.16 |
| Spring Security          | org.sp....security.core.userdetails.UserDetails         | 8.3.16 |
| Spring Security          | org.sp...sec...config.annot...web.conf...FormLoginConfigurer| 8.3.16 |
| MongoDB Java client      | com.mongodb.MongoCredential                              | 8.3.16 |
| MongoDB .NET Driver      | MongoDB.Driver.MongoCredential                           | 8.3.16 |
| Hazelcast IMDG           | com.hazelcast.config.GroupConfig                               | 8.3.38 |
| Spring JDBC Datasource   | org.sp...jdbc.datasource.AbstractDriverBasedDataSource + 3     | 8.3.38 |
| Apache Tomcat JDBC Pool  | org.apache.tomcat.jdbc.pool.PoolProperties/PoolConfiguration   | 8.3.38 |  
| Apache Tomcat JDBC Pool  | org.apache.tomcat.jdbc.pool.PoolProperties/PoolConfiguration   | 8.3.38 |  
| Apache Axis 1.x          | org.apache.axis.client.Call , org.apache.axis.client.Stub      | 8.3.38  | 
| Oracle DataSource        | oracle.jdbc.pool.OracleDataSource + 3 other classes            | 8.3.38  | 
| ORION SSH-2 for Java     | com.trilead.ssh2.Connection                                    | 8.3.38  | 
| OpenSMPP                 | org.smpp.Session & org.smpp.pdu.BindRequest                    | 8.3.38  |
| Java SMPP API            | org.jsmpp.session.SMPPSession see javadoc at https://search.maven.org/search?q=g:org.jsmpp| 8.3.38  |
| Voltage SecureData       | com.voltage.securedata.enterprise.LibraryContext               | 8.3.38  |
| Apache iBATIS            | org.apache.ibatis.datasource.pooled.PooledDataSource + unpooled.UnpooledDataSource | 8.3.38  |
| Apache POI               | org.apache.poi.xssf.usermodel.XSSFWorkbook                     | 8.3.38  |
| GWT Http client          | com.google.gwt.http.client.RequestBuilder                      | 8.3.38  |     
| RabbitMQ .Net client     | RabbitMQ.Client.IConnectionFactory                             | 8.3.38  |      
| Apache Commons Net       | org.apache.commons.net.ftp.FTPClient, imap.IMAPClient          | 8.3.38  |    
| Apache ActiveMQ™         | org.apache.activemq.ActiveMQConnectionFactory                  | 8.3.38  |   
| Java CIFS Client Library | jcifs.smb.NtlmPasswordAuthentication                           | 8.3.38  |  
| kevinsawicki/http-request| com.github.kevinsawicki.http.HttpRequest                       | 8.3.38  |  
| edtFTPj                  | com.enterprisedt.net.ftp.FileTransferClient, FileTransferClientInterface | 8.3.38  |  
| .Net WCF                 | System.ServiceModel.Security.UserNamePasswordClientCredential  | 8.3.38  |  
| Paypal Java SDK          | com.paypal.core.credential.CertificateCredential + siblings    | 8.3.38  |
| Crystal Decisions        | CrystalDecisions.CrystalReports.Engine.ReportDocument          | SecAna 1.0.1-funcrel |
| SQLServer SDK            | Microsoft.SqlServer.ReportingServices2010                      | SecAna 1.0.1-funcrel |
| IBM Data Server Driver for JDBC and SQLJ extensions to JDBC | com.ibm.db2.jdbc.app.DB2ConnectionPool | SecAna 1.0.1-funcrel |
| IBM Data Server Driver for JDBC and SQLJ extensions to JDBC | com.ibm.db2.jdbc.app.DB2GenericDataSource | SecAna 1.0.1-funcrel |
| IBM i Access Client Solutions | com.ibm.as400.access.AS400JDBCDataSource | SecAna 1.0.1-funcrel |
| IBM i Access Client Solutions | com.ibm.as400.access.AS400 + SecureAS400  | SecAna 1.0.1-funcrel |
| Renci.SshNet                  | Renci.SshNet.SshClient                   | SecAna 1.0.1-funcrel |
| iBatis v1,X, v2.x             | com.ibatis.common.jdbc.SimpleDataSource  | SecAna 1.0.1-funcrel |
| javax.sql                     | javax.sql.ConnectionPoolDataSource + javax.sql.XADataSource | SecAna 1.0.1-funcrel |
| JBoss Security                | org.jboss.security.SecurityAssociation    | SecAna 1.0.1-funcrel |
| DME - DIRECT MESSAGING ENGINE | com.att.aft.dme2.api.DME2Client           | SecAna 1.0.1-funcrel |
| H2 JDBC DataSource            | org.h2.jdbcx.JdbcDataSource               | SecAna 1.0.1-funcrel |
| AWS SDK for Java v1 and v2    | com.amazonaws.auth.BasicAWSCredentials software.amazon.awssdk.auth.credentials.AwsBasicCredentials| SecAna 1.0.1-funcrel |
| Yodlee Java SDK               | com.yodlee.soap.ext.login.CobrandPasswordCredentials, PasswordCredentials  | SecAna 1.0.1-funcrel |
| Smack SMMP client             | org.jivesoftware.smack.XMPPConnection + 3 other classes  | SecAna 1.0.1-funcrel |
| DataStax Java driver for Apache Cassandra®| com.datastax.oss.driver.api.core.session.SessionBuilder  | SecAna 1.0.1-funcrel |
| PGJDBC-NG Jdbc driver         | com.impossibl.postgres.jdbc.AbstractDataSource + 2 other classes  | not yet |
| JDBC                          | javax.sql.RowSet + 7 other interfaces                  | not yet |
| Oracle JDBC driver            | oracle.jdbc.rowset.OracleCachedRowSet + 4 other classes| not yet |
| DBPool                        | snaq.db.DBPoolDataSource                               | not yet |
| IntelliSMS                    | IntelliSoftware.IntelliSMS                             | not yet |
| MailKit                       | MailKit.IMailService + MailKit.MailService             | not yet |
| Spring Boot                   | org.springframework.boot.jdbc.DataSourceBuilder        | not yet |
| Axis_JAXRPC                   | org.apache.axis.client.Call + Stub + MessageContext    | not yet |
| Alibaba Druid                 | com.alibaba.druid.pool.DruidDataSource + DruidAbstractDataSource  | not yet |
| Vibur DBCP                    | org.vibur.dbcp.ViburDBCPDataSource + ViburDataSource   | not yet |
| Oracle Universal Connection Pool for JDBC| oracle.ucp.jdbc.PoolDataSource              | not yet |   
| Oracle Universal Connection Pool for JDBC| oracle.ucp.jdbc.PoolDataSourceImpl          | not yet |  
| MySQL Connector/J API JDBC    | com.mysql.cj.jdbc.MysqlDataSource                      | not yet |    
| MySQL Connector/J APIDBCP     | ccom.mysql.cj.jdbc.MysqlConnectionPoolDataSource       | not yet |   
| Mariadb MySQLDataSource       | org.mariadb.jdbc.MySQLDataSource                       | not yet |
| IBM Informix JDBC             | com.informix.jdbcx.IfxConnectionPoolDataSource & IfxCoreDataSource    | not yet |
| NCR Teradata JDBC             | com.ncr.teradata.TeraDataSource & ConnectionPoolDataSource            | not yet |
| Weblogic WLDataSource         | weblogic.jdbc.extensions.WLDataSource                  | not yet |
| OpenPop                       | OpenPop.Pop3.Pop3Client                                | not yet |
| Spring Integration            | org.springframework.integration.ftp.session.DefaultFtpSessionFactory  | not yet |


**Upside** (not yet implemented)

| Library name             | class package name                        | status                  |
| -------------------------|:----------------------------------------- |:----------------------- |    
| Spring Security oAuth2   | org.springframework.security.oauth2.client.token.grant.password.ResourceOwnerPasswordResourceDetails | not yet defined|
| Spring Security oAuth2   | org.springframework.security.oauth2.client.resource.BaseOAuth2ProtectedResourceDetails | not yet defined|
| Java Security            | javax.security.auth.callback.Callback , PasswordCallback and others | not yet defined|    
| SshTools Java client     | com.sshtools.j2ssh.SshClient  - authPassword("username", "password")| not yet defined| 
| Maverick Legacy Client   | com.maverick.ssh.SshAuthentication (Interface) , Ssh2Client...      | not yet defined| 
| SSHv2 library for Java   | net.schmizz.sshj.SSHClient                                          | not yet defined| 
| JAAS                     | javax.security.auth.kerberos.KerberosKey                            | not yet defined|
| Apache Http Credentials  | 3 classes implementing Interface org.apache.http.auth.Credentials (1 already PREDEFINED)   | not yet defined|
| Java net Authenticator   | java.net.PasswordAuthentication                                     | not yet defined|
| Tomcat    | org.apache.catalina.startup.Tomcat.addUser(java.lang.String user, java.lang.String pass) | not yet defined| 
| More SSH Java clients   | See http://linuxmafia.com/ssh/java.html                                  | not yet defined|
| .NET SQL Server data provider| System.Data.SqlClient.SqlCredential                                 | not yet defined|
| .NET Utilities for InstallUtil| System.ServiceProcess.ServiceProcessInstaller                      | not yet defined|
| .NET SMTP Client API          | System.Net.Mail.SmtpClient                                         | not yet defined|
| System.Web.Services  | System.Web.Services.Protocols.WebClientProtocol.set_Credentials([System]System.Net.ICredentials)     | not yet defined|
| System   | System.Net.HttpWebRequest.set_Credentials([System]System.Net.ICredentials)              | not yet defined|
| Spring Security| org.springframework.security.authentication.UsernamePasswordAuthenticationToken   | not yet defined|
| Mobicents Protocols SMPP |  TBD                                                                    | not yet defined|
| Other SMPP libraries | see https://mvnrepository.com/search?q=smpp&c=smpp-libraries                | not yet defined|
| Other SMPP libraries | see https://github.com/topics/xmpp-client-library                           | not yet defined|
| Tamir.SharpSsh| TBD at https://www.nuget.org/packages/Tamir.SharpSsh.dll/ - 2 apps on AppFinder    | not yet defined|
| Apache Mina SSHD | org.apache.sshd.client.SshClient - 1 app on AppFinder                           | not yet defined|
| Apache Derby     | org.apache.derby.jdbc.EmbeddedDataSource; EmbeddedSimpleDataSource              | not yet defined|
| SQLite JDBC      | org.sqlite.SQLiteDataSource                                                     | not yet defined|
| ADO.NET provider for SQLite  | System.Data.SQLite.SQLiteConnection                                 | not yet defined|
| JSCAPE FTPS      | com.jscape.inet.sftp.Sftp.SshParameters (p2 and p3)                             | not yet defined|
| Twilio SendGrid  | TwilioEmailClient                                                               | not yet defined|
| Azure SDK for .NET | Microsoft.Rest.BasicAuthenticationCredentials                                 | not yet defined|
| List of JDBC drivers | See https://www.soapui.org/docs/jdbc/reference/jdbc-drivers/                | not yet defined|
| List of JDBC drivers | See http://www.java2s.com/Tutorial/Java/0340__Database/AListofJDBCDriversconnectionstringdrivername.htm | not yet defined|
| List of JDBC vendors | See https://www.oracle.com/java/technologies/industry-support.html          | not yet defined|
| BEA Jolt          | bea.jolt.pool.UserInfo                                                         | not yet defined|
| TIBCO JMS         | com.tibco.tibjms.TibjmsConnectionFactory, TibjmsQueueConnectionFactory & TibjmsTopicConnectionFactory | not yet defined|
| Jetty             | org.mortbay.jetty.security.SslSocketConnector , Password, ...                  | not yet defined|
| Apache Commons Email | org.apache.commons.mail.MultiPartEmail, HtmlEmail, ImageHtmlEmail           | not yet defined|
| Jcabi-ssh        |  com.jcabi.ssh.SSH                                                              | not yet defined|
| Jcraft Sftp      |  com.jcraft.jsch.ChannelSftp                                                    | not yet defined|
| Vert.x™ Sqlclient |  io.vertx.sqlclient.SqlConnectOptions + classes                                | not yet defined|
| XQuery           |  [xqj-api-1.0]javax.xml.xquery.XQDataSource + [OXQDataSource](https://docs.oracle.com/database/121/JAXML/oracle/xml/xquery/OXQDataSource.html), [OXQDDataSource](https://docs.oracle.com/database/121/JAXML/oracle/xml/xquery/xqjdb/OXQDDataSource.html)                         | not yet defined|
| BEA WLS          | weblogic.jdbc.extensions.WLDataSource                                                       | not yet defined|
| ADO.NET          | System.Data.Common.DbConnectionStringBuilder                                                | not yet defined|
| ADO.NET          | System.Data.SqlClient.SqlConnectionStringBuilder                                            | not yet defined|
| ADO.NET          | System.Data.OleDb.OleDbConnectionStringBuilder                                              | not yet defined|
| ADO.NET          | System.Data.Odbc.OdbcConnectionStringBuilder                                                | not yet defined|
| ADO.NET          | System.Data.OracleClient.OracleConnectionStringBuilder                                      | not yet defined|
| ADO.NET          | System.Data.EntityClient.EntityConnectionStringBuilder                                      | not yet defined|
| ADO.NET Core     | Microsoft.Data.Common.DbConnectionStringBuilder                                             | not yet defined|
| ADO.NET Core     | Microsoft.Data.SqlClient.SqlConnectionStringBuilder                                         | not yet defined|
| ADO.NET Core     | Microsoft.Data.OleDb.OleDbConnectionStringBuilder                                           | not yet defined|
| ADO.NET Core     | Microsoft.Data.Odbc.OdbcConnectionStringBuilder                                             | not yet defined|
| ADO.NET Core     | Microsoft.Data.OracleClient.OracleConnectionStringBuilder                                   | not yet defined|
| ADO.NET Core     | Microsoft.Data.EntityClient.EntityConnectionStringBuilder                                   | not yet defined|
| JMS              | javax.jms.ConnectionFactory x 3 methods + 4 Subinterfaces                                   | not yet defined|
| Jakarta Messaging API | jakarta.jms.ConnectionFactory x 3 methods + 4 Subinterfaces                            | not yet defined|
| MS SQL Server JDBC    | com.microsoft.sqlserver.jdbc.SQLServerDataSource                            | not yet defined|
| ArangoDB Java driver  | com.arangodb.ArangoDB.Builder                                               | not yet defined|
| Pointbase Java driver  | com.pointbase.net.netJDBCDriver.getConnection()                               | not yet defined|
| JFreeChart JDBC | org.jfree.data.jdbc.JDBCXYDataset.+ctor JDBCPieDataset.+ctor JDBCCategoryDataset.+ctor | not yet defined|
| VertX PgClient  | io.vertx.pgclient.PgConnectOptions                                                     | not yet defined|
| Open Message Queue (JMS RI)  | com.sun.messaging.AdminConnectionFactory                                  | not yet defined|
| JDBC-ODBC Bridge             | sun.jdbc.odbc.ee.DataSource , sun.jdbc.odbc.ee.ConnectionPoolDataSource      | not yet defined|
| UCanAccess for MS-Access     | net.ucanaccess.jdbc.UcanaccessDataSource                                     | not yet defined|
| Magnitude Simba Connectivity     | com.simba.googlebigquery.jdbc.DataSource + com.simba. .jdbcNN.DataSource | not yet defined|
| LibreOffice / OpenOffice SDBC API | com.sun.star.sdbc.XDataSource.getConnection(user, password)             | not yet defined|
| FedEx SOAP APIs | (com.fedex.rate.stub.WebAuthenticationCredential( password)             | not yet defined|
| P6spy (JDBC proxy driver, for tracing)  | com.p6spy.engine.spy.P6DataSource + PooledConnection getPooledConnection(String user, String password) + XAConnection getXAConnection(String user, String password)              | not yet defined|



and more to come as soon as reported by observation in the field and systematic researches


<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with **all AIP versions from 8.3.3** and above, and will be also in future versions.

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 and CSS4 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:     
**SecurityAnalyzer.log**     
1) Check that the custom blackbox named **`sendCredentials_addon_2.1.0`** (version will vary) has been loaded correctly as follow:              

2018-11-27 23:27:46,500 INFO  CastIL.Application AddBlackbox Adding blackbox C:\ProgramData\CAST\CAST\Extensions\com.castsoftware.uc.sendcredentials.blackboxes.2.1.1\configuration\blackboxes\sendcredentials.blackbox.xml
2018-11-27 23:27:46,505 INFO  CastIL.Blackboxes.BlackBoxHelper **Validate Validating sendCredentials_addon_2.1.0**
2018-11-27 23:27:46,506 WARN  CastIL.Blackboxes.BlackboxTranslator InstallMethod A method overrides that existing method: [cast#lib]Network.sendCredential([cast#lib]!!0)
2018-11-27 23:27:46,507 WARN  CastIL.Blackboxes.BlackboxTranslator InstallMethod A method overrides that existing method: [cast#lib]Network.sendCredential([cast#lib]!!0)
2018-11-27 23:27:46,507 WARN  CastIL.Blackboxes.BlackboxTranslator InstallMethod A method overrides that existing method: [cast#lib]Network.sendCredential([cast#lib]!!0)
2018-11-27 23:27:46,507 WARN  CastIL.Blackboxes.BlackboxTranslator InstallMethod A method overrides that existing method: [cast#lib]Network.sendCredential([cast#lib]!!0)
2018-11-27 23:27:46,507 WARN  CastIL.Blackboxes.BlackboxTranslator InstallMethod A method overrides that existing method: [cast#lib]Network.sendCredential([cast#lib]!!0)
2018-11-27 23:27:46,507 WARN  CastIL.Blackboxes.BlackboxTranslator InstallMethod A method overrides that existing method: [cast#lib]Network.sendCredential([cast#lib]!!0)
2018-11-27 23:27:46,507 WARN  CastIL.Blackboxes.BlackboxTranslator InstallMethod A method overrides that existing method: [cast#lib]Network.sendCredential([cast#lib]!!0)
2018-11-27 23:27:46,507 WARN  CastIL.Blackboxes.BlackboxTranslator InstallMethod A method overrides that existing method: [cast#lib]Network.sendCredential([cast#lib]!!0)
2018-11-27 23:27:46,508 WARN  CastIL.Blackboxes.BlackboxTranslator InstallMethod A method overrides that existing method: [cast#lib]Network.sendCredential([cast#lib]!!0)
2018-11-27 23:27:46,508 WARN  CastIL.Blackboxes.BlackboxTranslator InstallMethod A method overrides that existing method: [cast#lib]Network.sendCredential([cast#lib]!!0)
2018-11-27 23:27:46,508 WARN  CastIL.Blackboxes.BlackboxTranslator InstallMethod A method overrides that existing method: [cast#lib]Network.sendCredential([cast#lib]!!0)
2018-11-27 23:27:46,508 WARN  CastIL.Blackboxes.BlackboxTranslator InstallMethod A method overrides that existing method: [cast#lib]Network.sendCredential([cast#lib]!!0)
2018-11-27 23:27:46,508 WARN  CastIL.Blackboxes.BlackboxTranslator InstallMethod A method overrides that existing method: [cast#lib]Network.sendCredential([cast#lib]!!0)   
...    


2) Check that the search **Process flaw 18 of 20 : Hard-coded Credentials** has couple of entrypoints (the number of calls to DBCP lib target methods (setUser, setPassword, getConnection). This is the number of flaw searches.     
**`Tested= 0 entrypoints, Found= 0 flaws`**     would be the sign that either the application does not use any DBCP lib directly, or that the blackbox did not apply correctly.


<a name="expect"></a>
# What results can you expect?

Flaw search for QR "CWE-798: Use of hard-coded credentials" will be enabled for JEE or .Net applications using one of the sendCredential methods defined.    

<a name="rules"></a>
## List of quality rules

none


<a name="KnownIssues"></a>
# Known issues

- none

<a name="Limitations"></a>
# Limitations and potential enhancements

- methods other than setUser, setPassword, getConnection, getSession,... and ctor+  could be defined as collection    
- A complete coverage of DBCPs should use `interface` once rather than each specific class definition, since this is a powerful feature in blackbox definitions: no need to explicitely declare all classes implementing the interface.    
- Add sendCredential methods of libraries listed in `Upside` paragraph above (just after the table listing the coverage.    

<a name="RNs"></a>
## Release Notes

## Version 2.1.0 Release Notes
* Initial publication
*  Define 12 target methods for SendCredential, for 3 DBCP libraries + 1 SSH2 implementation

## Version 2.1.1 Release Notes
* Bug fix : typo fixed : changed all [cast#lib]Network.sendcredential to [cast#lib]Network.sendCredential

## Version 2.2.0 Release Notes
* Added SimpleStringPBEConfig.setPassword(String password) for library Java Simplified Encryption (org.jasypt.encryption.pbe.config)

## Version 2.3.0 Release Notes
* Added .NET and Java methods for TElSimpleSFTPClient, an implementation for SSH File Transfer Protocol from [SecureBlackbox.SFTP] library

## Version 2.4.0 Release Notes
* Added class JSch for JSch library (previous support was limited to com.jcraft.jsch.Session class)
* Added 4 classes for IBM Data Server Driver for JDBC and SQLJ

## Version 2.5.0 Release Notes
* Added 3 methods of class com.zaxxer.hikari.HikariConfig

## Version 2.6.0 Release Notes
* Added 3 classes (PGSimpleDataSource, Zip4j, ch.ethz.ssh2.Connection)    

## Version 2.7.0 Release Notes
* Added 3 classes : 1 class Hikari + 2 classes Spring Security

## Version 2.8.1 Release Notes
* Added 4 classes : 2 classes C3P0 + 2 classes MongoCredential (Java and .NET clients)

## Version 2.9.0 Release Notes
* Added 2 classes, for Hazelcast IMDG and from Spring JDBC Datasource

## Version 2.10.0 Release Notes
* Added 10 classes, for Axis 1.x JAXRPC, Apache Tomcat JDBC Pool, OracleDataSource, Spring JDBC Datasource.     
* Splitted the new comers in separate .blackbox.xml files, to ease the maintainance and the loading validation 

## Version 2.11.0 Release Notes
*  Fixed the blackbox file names for last 5 blackbox files : this was reported as follow in Security Analyzer log:    
2020-09-04 20:39:51,137 [1] WARN  The file 'C:\CASTONCAST\RUNNING_FLAT\CastDataStorage\Extensions\com.castsoftware.uc.sendcredentials.blackboxes.2.10.0\configuration\blackboxes\sendcredentials.blackbox2.xml' located in the folder ... **has not a blackbox extension**   
and same message for sendcredentials.blackbox3.xml and next files. This issue was affection previous release 2.10.0 only, and made this addition inoperative.   
* Added  blackbox files, for SMPP (2 libraries), Orion SSH-2, Voltage Securedata, Google GWT http.client, Apache iBatis, Apache POI.     

## Version 2.12.0 Release Notes
* Added 2 classes, for org.apache.commons.net.ftp.FTPClient and imap.IMAPClient          
* Renamed the library-specific blackbox files, to ease maitainance.   Kept the original one, gathering 10+ libraries, with unchanged name.  

## Version 2.13.0 Release Notes
* Added 1 class, for Apache ActiveMQ™.   

## Version 2.14.0 Release Notes
*  Added 1 class, for Java CIFS Client Library

## Version 2.15.0 Release Notes
* Added 3 classes, com.enterprisedt.net.ftp.FileTransferClient, com.enterprisedt.net.ftp.FileTransferClientInterface, org.apache.axis.client.Stub

## Version 2.16.0 Release Notes
* Added 1 classe for .Net : System.ServiceModel.Security.UserNamePasswordClientCredential

## Version 2.17.0 Release Notes
* Added 2 classes for PayPal Java SDK

## Version 2.18.0 Release Notes
* Added 1 classe for CrystalDecisions.CrystalReports.Engine.ReportDocument (.Net)

## Version 2.19.0 Release Notes
* Added 9 classes for SQLServer SDK, IBM Db2 JDBC (2), AS400JDBCDataSource, Renci.SshNet.SshClient, iBatis, javax.sql, JBoss Security and DME2Client.  

## Version 2.19.1 Release Notes
* Fixed 5 files extensions (out of the 28 delivered) : they were not loading fine, and it was reported as:   
`WARN  The file '###/com.castsoftware.uc.sendcredentials.blackboxes.2.19.0\configuration\blackboxes\sendcredentials.com.IBM.Db2.XXX.xml' located in the folder '###/com.castsoftware.uc.sendcredentials.blackboxes.2.19.0\configuration\blackboxes' has not a blackbox extension`

## Version 2.20.0 Release Notes
* Added 5 classes for H2 JDBC DataSource and AWS SDK for Java v1 and v2

## Version 2.21.0 Release Notes
* Added 10 classes for Yodlee Java SDK (2), Smack SMMP client (4), and DataStax Java driver for Apache Cassandra® (4) 

## Version 2.22.0 Release Notes
* Added +ctor for AS400JDBCDataSource( introduced in 2.19.0)   

## Version 2.23.0 Release Notes
* Added 6 methods for AS400 and SecureAS400 (2 new classes from IBM i Access Client Solutions - IBM® Toolbox for Java™)  

## Version 2.24.0 Release Notes
* Added 5 methods for PGJDBC-NG (3 classes, package com.impossibl.postgres.jdbc and below  )

## Version 2.25.0 Release Notes
* Added 16 methods of 8 interfaces for JDBC RowSet interface  
* Added 10 methods of 5 classes for Oracle JDBC RowSet classes

## Version 2.26.0 Release Notes
* Added 2 methods of snaq.db.ConnectionPool for DBPool
* Added 2 methods of IntelliSoftware.IntelliSMS
* Added 4 methods of MailKit (2 classes)

## Version 2.27.0 Release Notes
* Added 2 methods of org.springframework.boot.jdbc.DataSourceBuilder
* Added 6 methods of Axis_JAXRPC
* Added 2 methods of org.springframework.integration.ftp.session.DefaultFtpSessionFactory
* Added 43 methods of 15 misc. DataSource classes : from com.alibaba.druid.pool.DruidDataSource to weblogic.jdbc.extensions.WLDataSource
* Added 2 methods of OpenPop.Pop3.Pop3Client   

## Version 2.28.0 Release Notes
* Added 6 methods of org.springframework.integration.* additional classes   