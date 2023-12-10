This document covers the general structure and thread model of UbntDiscoveryTool. While it tries to be readable, you should probably have a basic understanding of how to use `DatagramSockets` in Java and of course, to build its graphical interface a basic understanding of Swing elements.

#### UbntDiscoveryTool - Main Class

[UbntDiscoveryTool](https://github.com/MatrixEditor/ubnt-discovery-tool/blob/master/src/main/java/com/ubnt/discovery/UbntDiscoveryTool.java) will be the main class of this application providing some utilities such as storing an application wide configuration and servers that should query for `IUbntService` elements. Basic configuration variables are stored in an external Properties-file with the following attributes:

* `ubnt.ipv6.enabled`: a boolean property to determine whether the `UbntDiscoveryServer` should also create IPv6 sockets.
* `ubnt.ui.laf`: this property stores the complete class name of the LookAndFeel to use, e.g. the light FlatLaf: 
      
      ubnt.ui.laf=com.formdev.flatlaf.FlatLightLaf

* `frame.width` & `frame.height`: two integer variables storing the main frame's starting width and height.
* `ubnt.config.save`: a boolean property indicating whether a ubnt-tool.properties file should be created to save the config. (default is false)

This class is also used to schedule a scan by all registered [QueryServer](https://github.com/MatrixEditor/ubnt-discovery-tool/blob/master/src/main/java/com/ubnt/net/QueryServer.java) objects.


#### UbntResourceBundle - Localization Manager

All resource strings used in localization can be retrieved via this class. Additionally, icons of this application are loaded via the `getResourceIcon` method - icons with "_dark" in the file name will be loaded automatically if the current LookAndFeel is dark.

#### Thread Model

Threading is an important context of this application as it provides parallel executing of different actions to take. For instance, every import will be executed on another daemon thread to ensure the main GUI doesn't freeze. The general threading model can be packed into the following nodes:

1. [QueryScheduler](https://github.com/MatrixEditor/ubnt-discovery-tool/blob/master/src/main/java/com/ubnt/discovery/QueryScheduler.java): Every time a scan is requested, a new scheduler will be created that runs for 10 seconds on a daemon thread and requests all servers to send their query packets.
2. [IDiscoveryServer](https://github.com/MatrixEditor/ubnt-discovery-tool/blob/master/src/main/java/com/ubnt/net/IDiscoveryServer.java): Each server (instance of a QueryServer) will be executed on a new demon thread to reduce the pressure on the application's main thread.
3. [IDiscoveryChannel](https://github.com/MatrixEditor/ubnt-discovery-tool/blob/abdaa5a2e5a96dfb633c61456b2355bd8a790b7f/src/main/java/com/ubnt/net/IDiscoveryServer.java#L383): Each channel that is created on each server will listen for packets on its interface on a new thread created by a fixed size thread pool.

In different test cases this threading model reduces the CPU usage of UbntDiscoveryTool heavily in comparison to the DatagramChannel variant provided by Ubiquiti. The strong CPU usage at start of the application (up to 2 seconds in initializing state) is caused by different swing and look and feel operations and could not be lowered (not yet).

#### IUbntService - Object Model

Every service/ device discovered through the local area network will be saved in an [IUbntService](https://github.com/MatrixEditor/ubnt-discovery-tool/blob/master/src/main/java/com/ubnt/net/IUbntService.java) object. The three main attributes are the interface name, source address and packet version. Because the received packets are structured by the TLV (Type-Length-Value) scheme, all typed attributes are stored in [Record](https://github.com/MatrixEditor/ubnt-discovery-tool/blob/abdaa5a2e5a96dfb633c61456b2355bd8a790b7f/src/main/java/com/ubnt/net/IUbntService.java#L276) objects. In order to reduce the objects created for displaying the name of each record's type, all registered type names are stored in an extra map. 

All attributes of these services should be read-only and modified objects will be created automatically if newer packets of a specific service have been received.

#### Persistence - XML

Discovered services/ devices can be imported and exported since patch version `1.2`. The following code illustrates the general structure of the saved files:

````xml
<!-- ... -->
<iubntservice>
  <services>
    <service>
      <address>127.0.0.1</address> <!-- the source address -->
      <interface>eth0</interface>  <!-- local interface name the service packet was received on -->
      <version>2</version> <!-- received packet version -->
      <records>
        <!-- every record contains its type number, type class and its value -->
        <record type="1" class="STRING">FF:FF:FF:FF:FF:FF</record> 
      </record>
    </service>
  </services>
<iubntservice>
````

For a more accurate example of how the full structure of an XML-file looks like, see [example.xml](https://github.com/MatrixEditor/ubnt-discovery-tool/blob/master/docs/example.xml).

