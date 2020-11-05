### Current state
The server is not optimised for multiplayer gaming. The clients are receiving data too slow. This may be caused by the use of TCP input and output streams. The TCP protocol is a handshaking method or connection-oriented protocol. This means both ends constantly checks if the other is ready to receive data, it also checks if there has been any errors, which will be corrected if found. This results in TCP being more reliable if it is absolut necessary that the correct data arrives.

TCP limits the server:
* High latency for player positions.
* Even higher latency if more data are to be transmitted through the connections.


***


### Possible optimization
If the server is to be optimized for multiplayer gaming, a UDP protocol could be more advantageous. This is due to the connectionless method that UDP uses. It streams out data without the need for a end to end connection established. The clients would then simply "pick up" the packets that are meant for them to read. If a UDP server was made instead, it will result in lower latency and therefore enabling the server to also transmit data such as ingame elements.

UDP would allow the server to:
* Lower latency for all sent and received data
* A multiplayer game where ingame objects is streamed from the host of the game.