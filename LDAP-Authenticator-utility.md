## **LDAP Authenticator utility written in java**

### **Description**

Idea behind creating this utility is to simplify troubleshooting of LDAP integration/authentication issues within IBM Sterling B2B Integrator (B2Bi) product.
Here is the documentation link how LDAP server is integrated with B2Bi - 
https://www.ibm.com/support/knowledgecenter/en/SS3JSW_5.2.0/com.ibm.help.security.doc/SI_LDAPinSI.html

This utility should work with any LDAP Server. I tested with OpenLDAP and Active Directory.

It works in 3 stages -
  1. Connects to LDAP Server over host and port. Then gets access to LDAP tree by authenticating through LDAP BIND 
     admin credentials
  2. Search for login user, through search filter such as (uid=\<userid\>), under search root.
  3. Once login user is found as valid authorized user, moves onto authentication of login user. Where user will be  
     prompted to enter login password.

### **Download utility from here -** 
* [LDAPAuthenticator.zip](https://github.com/kishorrekonda/LDAPAuthenticator/blob/master/LDAPAuthenticator.zip)
* 


### **Usage** 

_jdk/bin/java -jar LDAPAuthenticator.jar [location-of-properties-file]_

properties file must contain following properties with respective values from your LDAP server

_LDAP_SERVER_HOST = [host]_

_LDAP_SERVER_PORT = [port]_

_LDAP_SEARCH_ROOT = [ldap_search_root]_

_LDAP_BIND_PRINCIPAL = [ldap_admin_user]_

_LDAP_BIND_PASSWORD = [ldap_admin_password]_

_LDAP_SEARCH_FILTER = (uid=\<userid\>)_

_LDAP_LOGIN_USERID = [ldap-login-username]_

_LDAP_IS_SECURE = Yes/No_

_LDAP_TRUST_STORE = [path-to-jks-file]_

_LDAP_TRUST_STORE_PASS = [password-of-truststore-jks]_

_LDAP_KEY_STORE = [path-to-jks-file]_

_LDAP_KEY_STORE_PASS = [password-of-keystore-jks]_

_LDAP_SSL_DEBUG = Yes/No_

_LDAP_TLS_VERSION = TLSv1/TLSv1.1/TLSv1.2_

_SEARCH_CONTROL_COUNT_LIMIT = [number-of-records-from-ldap-root-search]_

_SEARCH_CONTROL_TIME_LIMIT = [time-out-in-milli-sec]_

### **Documentation of input properties**
 <table>
  <tr>
    <th>Property</th>
    <th>Value</th>
  </tr>
  <tr>
    <td>LDAP_SERVER_HOST</td>
    <td>$100</td>
  </tr>
  <tr>
    <td>January</td>
    <td>$100</td>
  </tr
  <tr>
    <td>January</td>
    <td>$100</td>
  </tr>
  <tr>
    <td>January</td>
    <td>$100</td>
  </tr>
  <tr>
    <td>January</td>
    <td>$100</td>
  </tr>
  <tr>
    <td>January</td>
    <td>$100</td>
  </tr>
</table> 