
## Making a case for OPC-UA

In this discussion, five industrial automation communication protocols are reviewed.  They are;
1. OPC/UA
2. HART
3. Modbus
4. RS-485
5. Ethernet/IP

Alongside these protocols, the following protocols would also be, in-passing, made reference to. These notable mentions include
1. MQTT
2. DeviceNet
3. CAN
4. SparkplugB

The goal of this discussion is to evaluate these protocols, debunk the common misconceptions about these protocols and ultimately make a case for the OPC UA as one that is a preferred choice for industrial automation applications.

## The most common  misconception about communication protocols
The most common misconception I see when industry users attempt to compare communication protocols is doing so without a reference model.  This reference model has already been provided for us by the International  Standardization Organization (ISO) back in the1970s.  This reference model is known as the Open System Interconnect or OSI model.  The OSI model is a 7-layer reference.   This article will only surmise the OSI reference layer as the three upper application layers, the 3 lower communication layers, and the middle interconnecting layer that links the upper application layers with the lower communication layers.  The aim of the OSI reference layer is to ensure standardisation of the communication protocols while providing a reference for layer-specific implementation for hardware vendors and application implementers.

In addition, when the OSI model is adequately implemented, it should, in theory, separate the layers such that one can operate independently of the other.  In other words, the responsibility of the OSI layers is a well-defined separation of concerns by defining the unique functions of the individual layers.  Once again, in this article, we will only consider the abridged 3-layer OSI model which only looks at the application layer the middle transport layer, and the lower communication layers.  Therefore, we will constantly make reference to these layers.  So then, when comparing communication protocols, the first thing we establish is the unique aspects of the protocols with reference to the abridged OSI layers.

## OPC-UA as an application-focused protocol
This article establishes that the main advantage of the OPC-UA model is a complete open-ended OSI protocol stack implementation that embodies the OSI model.  Note the word open-ended.  The fact that OPC-UA is extensible leads us to the next concluded advantage of the technology and a bold statement to say that OPC-UA is not only an implementation but a reference implementation and therefore a reference model for desirable features of any industrial communication system. Furthermore, OPC-UA achieves this by focusing on robust application-layer features.  What features does OPC bring to the table?
1. Information modeling
2. Security modeling
3. Device discovery
4. Platform/layer independence

While other protocols provide data and a few non-standardized attributes to manage arbitration, OPC-UA provides a complete database-ready system for modeling the data received from edge devices.

OPC-UA provides a well-thought-out model by pushing security to the transport layer and providing abstractions for complex details of middle layer communication protocols while leveraging existing established standards such as Ethernet at the communication layer and XML at the application layer.  Another thing worthy of note is that not all features of OPC-UA  must be implemented by the implementing OPC-UA server/application.  This helps to keep an application lightweight if it needs to be.

## Common Communication Protocols

Now that we have seen the main advantages of OPC-UA, let us now consider how some common communication protocols stack up against OPC UA. Note that as these protocols are mostly communication-oriented they may not be directly compared with OPC UA.  However, with the knowledge of the OSI model at the back of our minds, it is possible to stack up these technologies using the OSI  model as a frame of reference.

### Hart
- Hart is a communication-focused protocol and hence not an all-encompassing protocol when it comes to the OSI model.  This is perfectly alright as protocol designers don't need to implement all the layers of the OSI model. 
- Hart is perfectly good at doing what it is designed to do which is transmitting 4-20 mA signals to disparate devices.
- This type of protocol is suited where the main type of signals being sent to devices are control signals that are analog in nature.
- Common parameters that can be controlled using this type of signal include temperature and pressure.
- In addition to analog signals, through a special type of modulation used in early-internet modem transceivers, HART is able to encode digital messages within the analog signal.

### RS-485
- This is one of the earliest protocols developed for devices to communicate with one another at the industrial level and was introduced as an extension of the RS-232 protocol.
- This communication-oriented protocol specifies hardware requirements for signal transmission at the physical communication layer of the OSI model.
- The main advantage of RS-485 over RS-232 is that RS-485 signals can travel as far as a kilometre.  This is much more than the few meters of RS-232.  
- Furthermore, where RS-232 could only talk to one device at a time ( also known as point-to-point communications), RS485 could communicate with multiple devices (also known as multi-drop or daisy-chaining).  
- Communication properties common to both RS-232 and RS-485 include full-duplex communications in addition to arbitration, handshaking, timing, and synchronisation communication elements.

### Modbus
- The Modbus protocol was developed as an attempt to provide some application capabilities to the RS-485 network.  However, it only provides fields at a communication level that manufacturers can populate with device-specific information.  In other words, the actual protocol interpretation can vary from one manufacturer to the other.
- The Modbus protocol, therefore, offers a level of vendor-specific device discovery and supervisory control.

### Ethernet/IP
Ethernet IP along with DeviceNet uses an application layer protocol known as Common Industrial Protocol (CIP) to provide services that run over legacy TCP/IP communications.  While ethernet IP runs on TCP/IP, the DeviceNet technology uses a Controller Area Network (CAN) as the medium of communication.

### OPC/UA
We have talked a lot about OPC/UA but we have not actually defined what it is.  OPC/UA was formerly known as OPC commonly referred to as classic OPC.  Classic OPC and OPC/UA have different acronym meanings.  Classic OPC was developed by Microsoft and represented Object Linking and Embedding (OLE) for Process Control.  This was a port of the desktop computer Object-oriented technology to the Industrial Automation Industry.  Due to the limitations of classic OPC, including the platform is specific to the Windows operating system, the new OPC/UA was developed.  OPC/UA now represents Open Platform Communications - Universal Architecture.  In this new platform, the OLE technology is replaced with alternative object-oriented technologies that are platform-independent and can run on all operating systems.

OPC/UA provides a complete implementation on all the layers of the OSI network.  OPC/UA provides device discovery, client-server,  and information modeling at the application layer; security at the transport layer; and TCP/IP at the communication level.

### Making a case for OPC/UA

It is evident that the OPC/UA is more encompassing than the other protocols as far as the OSI model is concerned.

While other protocols such as HART, Modbus, and Ethernet/IP provide application-focused messaging, they still fall short in the following areas:  
1. Information modeling:  This is OPC/UA's strongest point because information can be hierarchical and object-oriented.  In addition, OPC/UA provides a base structure that vendors can build on.  This makes the information model both a standard data model and at the same time extensible by vendors.  Other protocols provide data models that are either non-standard or rigid.
2. Device discovery:  While other protocols provide device discovery support, this discovery protocol would support only devices using the same protocol.  With OPC however, combined with the rich information model helps to connect systems having different underlying protocols.  This is also partially seen with the Modbus protocol that can support devices running on TCP as well as RS-485 networks due to having protocols for both TCP as well as RS-485 networks.  This, however, is not as robust as OPC capabilities.
3. Security:  OPC/UA provides transport-layer security.

Having made a case for the OPC/UA technology, no one technology comes without weaknesses.  OPC/UA tends to have the following weaknesses.
1. Requires specialist knowledge to properly configure.
2. It can tend to be bulky on the network and requires special software for implementing devices.

OPC/UA later introduced a publisher/subscriber information model to improve the efficiency of communications so that devices request only data that are relevant to them.  The pub-sub model in OPC however, is not as robust as that of the MQTT protocol.  Thus, MQTT is considered a faster and more lightweight protocol than OPC/UA.  MQTT, which is also an application, focused protocol that includes security, is sometimes seen as an alternative for OPC/UA, especially for devices IIOT devices that have a very light footprint and may not be able to carry an OPC server within them. MQTT also has an information model that is, however, not as robust as the OPC information model.  For this purpose, the SparkPlugB protocol has been introduced as having a robust information model yet running over the MQTT protocol.

###  Conclusion
I guess in some sense this article can also be coined as a case for SparkPlugB as it appears to make a stronger case for being both lightweight and providing a robust information model.  As MQTT is a relatively new technology, SparkPlugB may be better appreciated when compared to OPC-UA.   In this article, we have explored OPC-UA and compared it to common communication protocol architectures such as HART, Modbus, RS485, and Ethernet/IP.  It is important when considering new technologies to understand the challenges the industry has faced over the years and how the technologies have evolved to overcome the challenges.  This article has discussed the transition from analog communication protocols to digital protocols and then from serial networks to TCP/IP networks. Finally, we have seen how OPC and OPC/UA have advanced the transition from communication-oriented protocols to application-focused protocols.  The case for OPC/UA can be appreciated when faced with the challenge of not just communicating device data but device information and control.  We have also seen how OPC/UA also provides device discovery and security services to automation devices.  Next-generation technologies such as SparkPlugB (which runs over MQTT) attempts to also provide these application-oriented services in a lightweight manner compatible with edge-IIoT devices.

### References
- Rinaldi, J. S. (2016). _OPC UA: The everyman's guide to the most important communications architecture of industrial automation_. Createspace Independent Publishing Platform.
- Rinaldi, J., & Lydon, W. (2015). Modbus: the everyman’s guide to modbus. _John S Rinaldi, Mechanicville_. Chicago
- Sparkplug Specification. (2022). Retrieved 25 September 2022, from https://projects.eclipse.org/projects/iot.tahu/downloads
- White Paper - Industrial Ethernet Communication Protocols. (2022). Retrieved 25 September 2022, from https://www.encoder.com/hubfs/white-papers/WP-2019_Industrial-Ethernet-Protocols/wp2019-industrial-ethernet-communication-protocols.pdf 