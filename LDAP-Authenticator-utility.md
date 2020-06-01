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


### Usage

_jdk/bin/java -jar LDAPAuthenticator.jar [location-of-properties-file]_

Following are the properties to be configured inside properties file being passed to the utility.

### Documentation of input properties
 <table>
  <tr>
    <th>Property<br><i>*Required</i></th>
    <th>Value</th>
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
    <td>>Password that allows access to LDAP_KEY_STORE. <br>Required if LDAP_KEY_STORE is specified</td>
  </tr>
    </tr>
    <tr>
    <td>LDAP_SSL_DEBUG</td>
    <td>Tells if SSL traces are needed. Valid values are Yes or No</td>
  </tr>
    </tr>
    <tr>
    <td>LDAP_TLS_VERSION</td>
    <td>Specify which TLS protocol. Values values are TLSv1, TLSv1.1, TLSv1.2 or combination of these such as TLSv1-TLSv1.2. Default is TLSv1.2<br>It is used if LDAP_IS_SECURE=Yes</td>
  </tr>
    </tr>
    <tr>
    <td>SEARCH_CONTROL_COUNT_LIMIT</td>
    <td></td>
  </tr>
  </tr>
    <tr>
    <td>SEARCH_CONTROL_TIME_LIMIT</td>
    <td></td>
  </tr>
</table> 
