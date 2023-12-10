This page focusses on the proprietary device discovery protocol by Ubiquiti and its different versions. At next, there will be also an overview of the internal parsing architecture and an example of how to use this to parse version 1 and version 2 discovery packets. Note that there are some fields that remain unknown and no explicit parsing will be done.

#### Structure

    ┌───────────────────────────────────────────────┐
    │ Ubnt Device Discovery Protocol (based on UDP) │
    ├───────────────┬───────────────┬───────────────┤
    │ version: byte │ command: byte │ length: short │  The 'version' byte sets the version both of the packet and the created IUbntservice. Next,
    ├───────────────┴───────────────┴───────────────┤  a command variable is given with three options:
    │                                               │      1. Number '0' : no specific command
    │ ┌────────────────────────────┐                │      2. Number '6' : delete a previous service information by this device
    │ │ TLV (Type/Length/Value)    │                │      3. Number '11': start the SSH-Daemon on the source device by sending [0x02, 0x0a, 0x00, 
    │ ├────────────┬───────────────┤                │                      0x00] with UDP to the source address and delivered source port.
    │ │ type: byte │ length: short │ ...            │  
    │ ├────────────┴───────────────┤                │  The packet contains TLV (Type/Length/Value) fields (in this tool called Record) until the 
    │ │ value: byte[length]        │                │  data length is reached. Some fields may contain the same structure, therefore one Record-
    │ └────────────────────────────┘                │  Parser can be used for multiple TLV fields.
    │                                               │
    └───────────────────────────────────────────────┘

At the end of this document there will be a list describing all approved TLV fields and their meaning/ structure.

#### Parsing System

The [Parser](https://github.com/MatrixEditor/ubnt-discovery-tool/blob/eb48958b1a5c63ba052f4704b16f01ebae8949ae/src/main/java/com/ubnt/net/IUbntService.java#L254) class used to convert received packets into [IUbntService](https://github.com/MatrixEditor/ubnt-discovery-tool/blob/master/src/main/java/com/ubnt/net/IUbntService.java) objects is defined to be a Java-service. Therefore, if you want to add a new packet version parser
just add your parser's class name to the [com.ubnt.net.IUbntService$Parser](https://github.com/MatrixEditor/ubnt-discovery-tool/blob/master/src/main/resources/META-INF/services/com.ubnt.net.IUbntService$Parser) file in the META-INF/services directory in the resources of this application. The ServiceLoader class instantiates the new parser class, which opens different ways to register the parser to a specific packet version. By default,
there will be two [DefaultParser](https://github.com/MatrixEditor/ubnt-discovery-tool/blob/master/src/main/java/com/ubnt/net/DefaultServiceParser.java) instances registered to version 1 and 2. Imagine the following parser class:

````Java
public class FooParser extends IUbntService.Parser {
    
    static {
        UbntDiscoveryServer.registerVersion(3, new FooParser());
    }
    // You must set a default constuctor to enable the ServiceLoader
    // create an instance of this class.
    public FooParser() {}

    //...
}
````

After adding it to the required location, the new parser will be mapped to version 3 packets. The default parser implementation is provided in [this](https://github.com/MatrixEditor/ubnt-discovery-tool/blob/master/src/main/java/com/ubnt/net/BaseServiceParser.java) which just needs a factory to create the service objects.

#### RecordParser Subsystem

To enable dynamic parsing, there is another parsing system that enables you to put different parsers to the different TLV field types. Lets assume, we want to have a new parser for the TLV field with type number '43'. If this record contains a common structure, you can use the pre-defined parsers:
| Type | Function |
|---|---|
| [JoiningRecordParser](https://github.com/MatrixEditor/ubnt-discovery-tool/blob/eb48958b1a5c63ba052f4704b16f01ebae8949ae/src/main/java/com/ubnt/net/UbntIOUtilities.java#L73) | This parser will map all incoming bytes separated by a given delimiter. |
| [IpAddressRecordParser](https://github.com/MatrixEditor/ubnt-discovery-tool/blob/eb48958b1a5c63ba052f4704b16f01ebae8949ae/src/main/java/com/ubnt/net/UbntIOUtilities.java#L114) | Parses an IP-Address |
| [HexStringRecordParser](https://github.com/MatrixEditor/ubnt-discovery-tool/blob/eb48958b1a5c63ba052f4704b16f01ebae8949ae/src/main/java/com/ubnt/net/UbntIOUtilities.java#L134) | Wraps the raw byte array into an hex-string (upper case) |
| [IntegerRecordParser](https://github.com/MatrixEditor/ubnt-discovery-tool/blob/eb48958b1a5c63ba052f4704b16f01ebae8949ae/src/main/java/com/ubnt/net/UbntIOUtilities.java#L157) | Parses an integer value from the given byte array. (The returned object is actually a number of type Long to prevent its value to be greater than Integer.MAX_VALUE) |
| [BooleanRecordParser](https://github.com/MatrixEditor/ubnt-discovery-tool/blob/eb48958b1a5c63ba052f4704b16f01ebae8949ae/src/main/java/com/ubnt/net/UbntIOUtilities.java#L176) | Returns whether the first data byte is 1. |
| [IpInfoRecordParser](https://github.com/MatrixEditor/ubnt-discovery-tool/blob/eb48958b1a5c63ba052f4704b16f01ebae8949ae/src/main/java/com/ubnt/net/UbntIOUtilities.java#L193) | Parses the given data and converts it into an [IpInfo](https://github.com/MatrixEditor/ubnt-discovery-tool/blob/master/src/main/java/com/ubnt/net/IpInfo.java) object. |

New parsers can be registered via the following method:

````Java
// Register the created parser to a specific type
IUbntService.Record.register(43, new FooRecordParser());
````

#### Example: Parse an Ubnt Device Discovery Protocol Packet

Let'S assume the raw data from a discovery packet is present, you can use the following code to parse the packet and retrieve an IUbntService object:

````Java
public static void main(String[] args) {
    byte[] data = ...

    int version = data[0]
    IUbntService.Parser parser = UbntDiscoveryServer.ofVersion(version);
    // Note that the parser can be null if no instance exists for the
    // requested packet version.
    if (parser != null) {
        IUbntService service = parser.parse(data, data.length);
    }
}
````

#### TLV Fields

| Name          | Value | Description                                                           |
|---------------|-------|-----------------------------------------------------------------------|
| HW_ADDRESS    | 1     | Hardware Address of the device.                                       |
| IPINFO        | 2     | Information about the IP configuration of the device.                |
| FW_VERSION    | 3     | Firmware version installed on the device.                             |
| ADDRESS_ENTRY | 4     | Address entry in a network-related context.                           |
| MAC_ENTRY     | 5     | MAC (Media Access Control) entry in a network-related context.        |
| USERNAME      | 6     | Username associated with the device.                                  |
| SALT          | 7     | Salt used for cryptographic purposes.                                 |
| RND_CHALLENGE | 8     | Random challenge data.                                                |
| CHALLENGE     | 9     | Challenge data for authentication or verification purposes.           |
| UPTIME        | 10    | Time duration for which the device has been continuously powered on.  |
| HOSTNAME      | 11    | Name of the device on the network.                                    |
| PLATFORM      | 12    | Hardware or software platform of the device.                          |
| ESSID         | 13    | Extended Service Set Identifier (ESSID) for Wi-Fi networks.           |
| WIFI_MODE     | 14    | Wi-Fi mode of operation for the device.                                |
| WEB_UI        | 16    | Availability of a web user interface.                                  |
| MODEL         | 20    | Model identification of the device.                                    |
| SEQ           | 18    | Sequence number for tracking purposes (v2-specific).                   |
| SOURCE_MAC    | 19    | Source MAC address (v2-specific).                                      |
| MODEL_V2      | 21    | Model identification of the device (v2-specific).                      |
| SHORT_VERSION | 22    | Short version information about the device (v2-specific).              |
| DEFAULT       | 23    | Default setting or value (v2-specific).                                |
| LOCATING      | 24    | Locating the device or its position (v2-specific).                     |
| DHCPC         | 25    | Dynamic Host Configuration Protocol (DHCP) client status.              |
| DHCPC_BOUND   | 26    | Bound IP address obtained from DHCP (v2-specific).                     |
| REQ_W         | 27    | Request for a specific action or status (v2-specific).                 |
| SSHD_PORT     | 28    | SSH (Secure Shell) daemon port number (v2-specific).                   |

#### Python Implementation

A minimal python implementation of the Ubnt Discovery protocol is defined below:
```python
import construct as cs
from construct_dataclasses import dataclass_struct, csfield

@dataclass_struct
class Record:
    type: int = csfield(cs.Int8ub)
    length: int = csfield(cs.Int16ub)
    value: bytes = csfield(cs.Bytes(cs.this.length))

@dataclass_struct
class Frame:
    version: int = csfield(cs.Int8ub)
    command: int = csfield(cs.Int8ub)
    size: int = csfield(cs.Int16sb)
    records: list[Record] = csfield(cs.GreedyRange(Record.struct))
``` 
