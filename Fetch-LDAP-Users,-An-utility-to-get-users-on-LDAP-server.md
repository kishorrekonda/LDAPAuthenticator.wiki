### **Description**

This utility makes connection to LDAP server and gets list of users based on search filter passed.

What does this this tool offer?	
  *  Fetches list of users defined LDAP server tree
  *  Supports multiple security protocols - TLSv1, TLSv1.1 and TLSv1.2.
  *  Supports complex search filters for user search under search root.
  *  Able to list attributes associated with username being searched for.

Works with any LDAP Server. Successfully tested with OpenLDAP and Active Directory.

### **Download** 
  * [ListLDAPUsers.zip](https://github.com/kishorrekonda/LDAPAuthenticator/blob/master/FetchLDAPUsers.zip)
  * [readme](https://github.com/kishorrekonda/LDAPAuthenticator/blob/master/ldap-listusers-readme.txt)

### Usage
Extract ListLDAPUsers.zip to get ListLDAPUsers.jar and sample input file. You would have to replace sample values for all the properties with real values received from your LDAP server before executing following command.

_jdk/bin/java -jar ListLDAPUsers.jar  [location-of-properties-file]_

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
    <td>Valid search filter to look up for users on LDAP server. <br><b>sample</b>: (uid=*)<br><b>sample</b>: (&(uid=*)(cn=*))</td>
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
    <td>Limits how many user records to be pulled for the given LDAP_SEARCH_FILTER</td>
  </tr>
  </tr>
    <tr>
    <td>SEARCH_CONTROL_TIME_LIMIT</td>
    <td>Timeout in milli-sec</td>
  </tr>
</table> 
<br>

### Sample Execution
> $$ b2b_install/jdk/bin/java -cp ListLDAPUsers.jar ListLDAPUsers ldapuserlist.properties<br>

> Reading property file..<br>
> Input configuration: {SEARCH_CONTROL_TIME_LIMIT=5000, LDAP_BIND_PASSWORD=secret, SEARCH_CONTROL_COUNT_LIMIT=5, LDAP_SEARCH_ROOT=ou=resources,dc=support,dc=com, LDAP_SERVER_HOST=ldap-host, LDAP_IS_SECURE=Yes, LDAP_SSL_DEBUG=No , LDAP_BIND_PRINCIPAL=cn=Manager,dc=support,dc=com, LDAP_TRUST_STORE=/tmp//LDAP_TrustStore.jks, LDAP_SEARCH_FILTER=(sn=*), LDAP_TRUST_STORE_PASS=password, LDAP_SERVER_PORT=636, LDAP_TLS_VERSION=TLSv1.2}<br>
> Reading property file complete.<br>

> Making LDAP connection by service user...<br>
> SSL/TLS enabled connection<br>
> {java.naming.provider.url=ldap://ldap-host:636, java.naming.factory.initial=com.sun.jndi.ldap.LdapCtxFactory, java.naming.security.principal=cn=Manager,dc=support,dc=com, java.naming.security.authentication=simple, java.naming.security.credentials=secret, java.naming.security.protocol=ssl, java.naming.ldap.factory.socket=LDAPTLSVersionController, com.sun.jndi.ldap.read.timeout=5000}<br>
> Found internal config file /com/sterlingcommerce/security/jcae/provider.txt, loading it now!<br>
> Done loading it.
> This LDAP Client utility supports TLSv1,TLSv1.1,TLSv1.2<br>
> Client is currently configured to use protocols: [TLSv1.2]<br>
> TLS Alias name: TLSv1.2<br>
> TLSVersionController obtained TLS configuration :  tlsAlias=TLSv1.2 tlsVersions=[TLSv1.2]<br>
> Successful connection<br>

> Searching for user record on LDAP server....<br>
> Search Filter : (sn=*)<br>
> -------------------------------------<br>
> 1)<br>
> User Distinguished Name: cn=aa_ldap1,ou=resources,dc=support,dc=com<br>
> User Name: cn=aa_ldap1<br>
> Attributes: {userpassword=userPassword: [B@de0b4cbc, uid=uid: aa_ldap1, objectclass=objectClass: person, top, uidObject, sn=sn: 23456, cn=cn: aa_ldap1}<br>
> -------------------------------------<br>
> 2)<br>
> User Distinguished Name: cn=tester2,ou=resources,dc=support,dc=com<br>
> User Name: cn=tester2<br>
> Attributes: {userpassword=userPassword: [B@351b20ab, uid=uid: tester2, objectclass=objectClass: person, top, uidObject, sn=sn: myserial, cn=cn: tester2}<br>
> -------------------------------------<br>
> 3)<br>
> User Distinguished Name: cn=tester,ou=resources,dc=support,dc=com<br>
> User Name: cn=tester<br>
> Attributes: {userpassword=userPassword: [B@50d25d65, uid=uid: tester, objectclass=objectClass: person, top, uidObject, sn=sn: 123457, cn=cn: tester}<br>
> -------------------------------------<br>
> 4)<br>
> User Distinguished Name: cn=kishore,ou=resources,dc=support,dc=com<br>
> User Name: cn=kishore<br>
> Attributes: {userpassword=userPassword: [B@de8a1be5, uid=uid: kishore, objectclass=objectClass: person, top, uidObject, sn=sn: 123123123, cn=cn: kishore}<br>
> -------------------------------------<br>
> 5)<br>
> User Distinguished Name: cn=performer,ou=resources,dc=support,dc=com<br>
> User Name: cn=performer<br>
> Attributes: {userpassword=userPassword: [B@57eddb22, uid=uid: performer, objectclass=objectClass: uidObject, person, top, sn=sn: 987654, cn=cn: performer}<br>

> More user records matched to filter (sn=*). But output is limited to 5 records based on SEARCH_CONTROL_COUNT_LIMIT property