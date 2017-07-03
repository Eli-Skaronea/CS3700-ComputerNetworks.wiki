Welcome to the CS3700-ComputerNetworks wiki!

**Email - Protocol**

_TCPEmailClient, TCPMultiThreadEmail, TCPMultiServer_

These java files can be used to create a mock email protocol. Running TCPEmailClient while the TCPMultiServer is running with TCPMultiThreadEmail in the same directory on another machine will allow the user to send an email through the server. The server thread will also be able to receive commands such as "HELO", "MAIL FROM", "RCPT TO", and "DATA" 

**HTTP - Protocol**

_TCPMultiServer, TCPClientHTTP_Protocol, TCPMultiThreadHTTP_Protocol_

These java files can be used to create a mock HTTP protocol. Running TCPClientHTTP_Protocol while TCPMultiServer is running with TCPMultiThreadHTTP in the same directory on another machine will allow the user to send a request message using HTTP format to request data from the servers directory. 

