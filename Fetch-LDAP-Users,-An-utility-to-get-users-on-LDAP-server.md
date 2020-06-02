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