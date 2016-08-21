Issues that need implementing:

1. Need to add a check for MP_CAPABLE options, and a fallback to normal TCP when they are missing. This shouldn't be too difficult to add, either and MpTcpMetaSocket's subflow can have a flag which indicates whether it operates as a normal TCP socket, or even better, the MpTcpMetaSocket itself owns a fallback TcpSocketBase object which it uses if the MPTCP connection negotiation fails. I believe this is a cleaner way of doing things than promoting a normal TCP socket to an MPTCP meta socket, because any call from the App layer will still go through the meta socket. Note: there will be an extra function call due to this indirection.

2. The Socket.h functions like GetIpTtl () etc. need to be made virtual, and overriden in the MpTcpMetaSocket, so it can communicate these settings to all the subflows it creates.

3. The Data Fin data sequence number values aren't quite right at the moment, see the RFC, should be 1 higher than the last data sequence number.

4. Initial data sequence numbers derived from the connection keys are not implemented at the moment.

5. Currently, there are no timeouts in the MpTcpMetaSocket for retransmitting data sequences on a different subflow. We should add this.

6. Lots of cleanup of dead code which is never called. Also lots of virtual functions in MpTcpSubflow which can be removed since they only call the superclass functions without modification.

7. TcpL4Protocol's m_sockets now contains the MptcpMetaSockets and MptcpSubflows. What is the correct behaviour here? Should probably only contain meta sockets and not subflows... Also fix destroying sockets so that it works correctly.

8. Code that deals with the 32-bit variants of the DSN and Data ACK, i.e. to do the offsets correctly.

9. ADD_ADDR not supported yet.

10. The MptcpMetaSocket states can really just be TcpSocketStates, but we don't have an actual meaning of SYN_SENT and SYN_RCVD at the connection level.

11. Fix/implement Fast Close.

12. Infinite mappings?

13. Binding to net devices, right now if Bind(Address addr) not explicitly called, doesn't bind to a device and doesn't work correctly (i.e. Bind () without any arguments is called) Need better way of doing this.

14. Need to write tests for connection termination to make sure all states work correctly.

15. Ipv6 not implemented.