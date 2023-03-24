## **JMS Tester for MQ**

### **Description**

Idea behind creating this utility is to simplify troubleshooting of JMS connectivity to IBM MQ from within IBM Sterling B2B Integrator (B2Bi) product. IBM MQ is required to accommodate communication between ASI and AC nodes.
[Here is IBM documentation](https://www.ibm.com/docs/en/b2b-integrator/6.0.0?topic=requirements-messaging-queue-mq) 

Few challenges to troubleshoot MQ connectivity issues arise when B2Bi being JMS client.
  * To test various combinations of MQ configurations require application restart.[Here is documentation](https://www.ibm.com/docs/en/b2b-integrator/6.1.2?topic=checklist-properties-messaging-queues) to list of mq properties that B2B use
  * logs spread among multiple log files both in ASI and AC logs.

### What does this this tool offer?
  * It works like any typical java based JMS client built using MQ classes for JMS.
  * Helps validating connection to IBM MQ with configuration in hand.
  * Allows to test production and consumption of messages to/from MQ queue.

### **Download** 
[jmsmq-client-tool.zip](https://github.com/kishorrekonda/LDAPAuthenticator/blob/master/jmsmq-client-tool.zip)

### **Prerequisite** 
Ensure you have access to list of mq client jars from B2Bi install under <b2b_install_home>/jar/mqseries/x_x_x_x folder
_com.ibm.mqjms.jar  
com.ibm.mq.headers.jar  
com.ibm.mq.jar  
com.ibm.mq.jmqi.jar  
jms.jar_

### Usage
* Extract jms.custom.connector.jar and jms-inputs.properties from jmsmq-client-tool.zip into a temporary folder on B2Bi host. Note this folder need not be under <b2b_install_home> location.
* copy jars from prerequisite section over to that same temporary folder. 
* replace sample values in jms-inputs.properties with needed settings that were received from MQ server admin. 

(Linux) _jdk/bin/java -classpath jms.custom.connector.jar:com.ibm.mqjms.jar JMSTester4MQ [path-to-input-file]_ <br>
(Windows) _jdk\bin\java -classpath jms.custom.connector.jar;com.ibm.mqjms.jar JMSTester4MQ [path-to-input-file]_

Note - If you are using this tool for B2Bi product, prefer to use jdk under <b2b_install_home> 
<br>_e.g., (Linux) <b2b_install_home>/jdk/bin/java -cp jms.custom.connector.jar:<b2b_install_home>/jar/mqseries/9_2_0_7/com.ibm.mqjms.jar JMSTester4MQ [path-to-input-file]_<br>
_e.g., (Windows) <b2b_install_home>\jdk\bin\java -cp jms.custom.connector.jar;<b2b_install_home>/jar/mqseries/9_2_0_7/com.ibm.mqjms.jar JMSTester4MQ [path-to-input-file]_

#### Documentation of input properties
 <table>
  <tr>
    <th>Property<br><br><i>*Required</i></th>
    <th>Details</th>
  </tr>
  <tr>
    <td>JMS_HOST</td>
    <td>Hostname or IP of MQ Server.</td>
  </tr>
  <tr>
    <td>JMS_PORT</td>
    <td>Port number of MQ Listener.<br></td>
  </tr
  <tr>
    <td>JMS_CONN_NAME_LIST</td>
    <td>It is required if JMS_HOST and JMS_PORT are missing.<br> syntax for this property looks _host(port)_</td>
  </tr>
  <tr>
    <td>JMS_USER*</td>
    <td>MQ connection username</td>
  </tr>
  <tr>
    <td>JMS_PASSWORD*</td>
    <td>MQ connection password</td>
  </tr>
  <tr>
    <td>JMS_CHANNEL*</td>
    <td>MQ server connection channel</td>
  </tr>
    <tr>
    <td>JMS_QUEUE*</td>
    <td>name of test queue</td>
  </tr>
  <tr>
    <td>JMS_CONNFACT_IMPL*</td>
    <td>com.ibm.mq.jms.MQQueueConnectionFactory<br>NOTE - Ensure this is set to com.ibm.mq.jms.MQQueueConnectionFactory</td>
  </tr>
</table> 
<br>

### Sample execution of tool:
**_jdk/bin/java -classpath jms.custom.connector.jar:com.ibm.mqjms.jar JMSTester4MQ jms_iwfcqueue.properties_<br><br>**
_#########_<br>
_loading inputs.._<br>
_Input configuration: {JMS_PASSWORD=hidden, JMS_USER=kkishore, JMS_PORT=1414, JMS_QUEUE=KK.Queue, JMS_CONN_NAME_LIST=mq-host(1414), JMS_CHANNEL=KK4AC.SVR.CONN, JMS_HOST=mq-host, JMS_CONNFACT_IMPL=com.ibm.mq.jms.MQQueueConnectionFactory}<br>_
_Done reading properties.<br><br>_
_MQ Environment on Client side IBM MQ classes for Java v9.2.0.7<br>_
_Creating Connection Factory using host/port<br>_
_Connection Factory got created<br><br>_

_Authenticaion enabled<br>_
_Connection obtained<br>_
_Session created<br>_
_Got queue handle to KK.Queue<br>_
_########_<br><br>
_Would you like to test produce/consume a sample message on queue 'KK.Queue' ? (Y/N): y<br><br>_

_producer ready<br>_
__connection started<br>_
_Enter message :<br>_
_First Test!!<br>_
_>>> Sent message<br>_
_closed connection<br><br>_

_Authenticaion enabled<br>_
_Connection obtained<br>_
_Session created<br>_
_Got queue handle to KK.Queue<br><br>_
_Async consumer ready : b2b.asi-ac.async.receiver<br>_
_waiting for messages (5 seconds)<br>_
_<<< b2b.asi-ac.async.receiver received : First Test!!<br>_
_.....<br>_
_closed connection<br>_