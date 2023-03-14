## **LDAP Authenticator**

### **Description**

Idea behind creating this utility is to simplify troubleshooting of LDAP integration/authentication issues within IBM Sterling B2B Integrator (B2Bi) product. 
[Here is documentation](https://www.ibm.com/support/knowledgecenter/en/SS3JSW_5.2.0/com.ibm.help.security.doc/SI_LDAPinSI.html) how LDAP server is integrated with B2Bi - 

Some of challenges to troubleshoot LDAP authentication issues B2Bi being LDAP client 
  * LDAP authentication policy changes in B2Bi requires application restart.
  * Capturing ssl traces for LDAP connections requires application restart
  * B2Bi's ssl traces printed in one single log file, makes it hard to review traces of one single connection

### How does this work?
There are 3 stages in the way it works.
  1. Connects to LDAP Server over host and port. Then gets access to LDAP tree by authenticating through LDAP BIND 
     admin credentials.
  2. Search for login user, through search filter such as (uid=\<userid\>), under search root.
  3. Once login user is found as valid authorized user, goes onto authentication of the same user by user's DN 
     (Distinguished Name). This is where user would be prompted to enter password.

### What does this this tool offer?
  * It works like any typical LDAP client supports both LDAP as well as LDAPS. 
  * Allows to capture java ssl traces.
  * Supports multiple security protocols - TLSv1, TLSv1.1 and TLSv1.2.
  * Supports complex search filters for user search under search root.
  * Does list attributes associated with username being authenticated.

Work with any LDAP Server. Successfully tested with OpenLDAP and Active Directory. 

### **Download** 
* [LDAPAuthenticator.zip](https://github.com/kishorrekonda/LDAPAuthenticator/blob/master/LDAPAuthenticator.zip)
* [readme](https://github.com/kishorrekonda/LDAPAuthenticator/blob/master/ldapauthenticator-readme.txt)

### Usage
Extract LDAPAuthenticator.zip to get LDAPAuthenticator.jar and sample input file. You would have to replace sample values for all the properties with real values received from your LDAP server before executing following command.

_jdk/bin/java -jar LDAPAuthenticator.jar [location-of-properties-file]_

Note - If you are using this tool for B2Bi product, prefer to use jdk under <b2b_install_home> 
<br>_i.e., <b2b_install_home>/jdk/bin/java -jar LDAPAuthenticator.jar [location-of-properties-file]_

### Documentation of input properties
 <table>
  <tr>
    <th>Property<br><br><i>*Required</i></th>
    <th>Details</th>
  </tr>
  <tr>
    <td>LDAP_SERVER_HOST*</td>
    <td>Hostname or IP of LDAP Server.</td>
  </tr>
  <tr>
    <td>LDAP_SERVER_PORT</td>
    <td>Port number of LDAP server. Use 1 if there is no port associated with LDAP server but want to go just with LDAP_SERVER_HOST.<br><b>hint</b> - 389 is usual LDAP port if non TLS/SSL. 636 is Usual SSL/TLS port.<br></td>
  </tr
  <tr>
    <td>LDAP_BIND_PRINCIPAL*</td>
    <td>Identity of the principal to authenticate, which enables the system to perform queries.<br><b>sample</b>: cn=Managers,dc=support,dc=com</td>
  </tr>
  <tr>*
    <td>LDAP_BIND_PASSWORD*</td>
    <td>Password of LDAP_BIND_PRINCIPAL on LDAP server.</td>
  </tr>
  <tr>
    <td>LDAP_SEARCH_ROOT*</td>
    <td>Root from which the user query is based while searching for user being authenticated. </td>
  </tr>
  <tr>*
    <td>LDAP_SEARCH_FILTER*</td>
    <td>Template to use in the search. It must contain &lt;userid&gt; place holder so <userid> value is dynamically replaced at request time with the actual username of the user being authenticated. <br><b>sample</b>: (uid=&lt;userid&gt;)<br><b>sample</b>: (&(uid=&lt;userid&gt;)(cn=&lt;userid&gt;))</td>
  </tr>
    <tr>
    <td>LDAP_LOGIN_USERID*</td>
    <td>username of user being authenticated</td>
  </tr>
    <tr>
    <td>LDAP_IS_SECURE</td>
    <td>Specify whether it is TLS/SSL connection. Yes or No. <br>Default is No</td>
  </tr>
    <tr>
    <td>LDAP_TRUST_STORE</td>
    <td>File path to LDAP trust store (<i>.jks</i> file).<br>Required if LDAP_IS_SECURE=Yes</td>
  </tr>
    <tr>
    <td>LDAP_TRUST_STORE_PASS</td>
    <td>Password that allows access to LDAP_TRUST_STORE. <br>Required if LDAP_TRUST_STORE is specified</td>
  </tr>
    <tr>
    <td>LDAP_KEY_STORE</td>
    <td>File path to LDAP client key store (<i>.jks</i> file).<br>Required if LDAP_IS_SECURE=Yes and client SSL/TLS authentication is enabled</td>
  </tr>
    </tr>
    <tr>
    <td>LDAP_KEY_STORE_PASS</td>
    <td>Password that allows access to LDAP_KEY_STORE. <br>Required if LDAP_KEY_STORE is specified</td>
  </tr>
    </tr>
    <tr>
    <td>LDAP_SSL_DEBUG</td>
    <td>Tells if SSL traces are needed. Valid values are Yes or No</td>
  </tr>
    </tr>
    <tr>
    <td>LDAP_TLS_VERSION</td>
    <td>Specify TLS protocol to be used. Valid values are TLSv1, TLSv1.1, TLSv1.2 or their combination such as TLSv1-TLSv1.2. Default is TLSv1.2<br>It is used if LDAP_IS_SECURE=Yes</td>
  </tr>
    </tr>
    <tr>
    <td>SEARCH_CONTROL_COUNT_LIMIT</td>
    <td>Number of user records to be pulled during userid search (This is used during stage#2 of tool execution)</td>
  </tr>
  </tr>
    <tr>
    <td>SEARCH_CONTROL_TIME_LIMIT</td>
    <td>Timeout in milli-sec</td>
  </tr>
</table> 
<br>

### Sample execution of tool:
> $$ b2b_install/jdk/bin/java -jar LDAPAuthenticator.jar ldap.properties <br>
> #########<br>
> Reading property file..<br>
> Input configuration: {SEARCH_CONTROL_TIME_LIMIT=15000, LDAP_BIND_PASSWORD=secret, SEARCH_CONTROL_COUNT_LIMIT=50, LDAP_SEARCH_ROOT=ou=resources,dc=services,dc=com, LDAP_SERVER_HOST=ldap-host-ip, LDAP_SSL_DEBUG=No, LDAP_BIND_PRINCIPAL=cn=Manager,dc=services,dc=com, LDAP_TRUST_STORE=/tmp/TrustStore.jks, LDAP_SEARCH_FILTER=(&(cn=<userid>)(cn=<userid>)), LDAP_TRUST_STORE_PASS=password, LDAP_SERVER_PORT=389, LDAP_TLS_VERSION=TLSv1-TLSv1.1, LDAP_LOGIN_USERID=kishore}<br>
> Reading property file complete.<br>
> ########<br>
> Making LDAP connection by service user...<br>
> {java.naming.provider.url=ldap://ldap-host-ip:389, java.naming.factory.initial=com.sun.jndi.ldap.LdapCtxFactory, java.naming.security.principal=cn=Manager,dc=services,dc=com, java.naming.security.authentication=simple, java.naming.security.credentials=secret, com.sun.jndi.ldap.read.timeout=15000}<br>
> Successful connection<br>
> #########<br>
> Searching for user record on LDAP server....<br>
> Search Filter: (&(cn=kishore)(cn=kishore))<br>
> User search Successful! Means user is authorized.<br>
> User Attributes :: {userpassword=userPassword: [B@6e8ea4c7, uid=uid: kishore, objectclass=objectClass: person, top, uidObject, sn=sn: 123123123, cn=cn: kishore}<br>
> User Distinguished Name: cn=kishore,ou=resources,dc=services,dc=com<br>
> User Name: cn=kishore<br>
> ########<br>
> Would you like to test authentication? (Y/N):  y<br>
> Going ahead with Authentication...<br>
> Enter login password of user 'kishore' :<br>
> Password entered by user: password<br>
> Authenticating User by this configuration: {java.naming.provider.url=ldap://ldap-host-ip:389, java.naming.factory.initial=com.sun.jndi.ldap.LdapCtxFactory, java.naming.security.principal=cn=kishore,ou=resources,dc=services,dc=com, java.naming.security.authentication=simple, java.naming.security.credentials=password, com.sun.jndi.ldap.read.timeout=15000}
> <br>'kishore' is authenticated succesfully.
