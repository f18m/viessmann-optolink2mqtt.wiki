This page is just the 1:1 translation from German to English of https://github.com/openv/openv/wiki/Protokoll-300

To understand this document keep in mind that:

* KW protocol = VS1
* Protocol 300 = VS2

See also https://github.com/sarnau/InsideViessmannVitosoft/blob/main/VitosoftCommunication.md

---

This protocol is supported by newer Vitotronic control units.

Compared to the KW protocol, it offers several advantages:
* Requests can be sent to the system at any time—there is no need to wait for an `0x05` signal—allowing multiple queries to be sent in quick succession.
* Highly reliable transmission, thanks to a CRC checksum.

As far as is known, all control units that support "Protocol 300" are backward-compatible with the [KW protocol](Protokoll-KW) and can also be accessed using that protocol.

**Serial Interface (Optolink):**

* 4800 8 E 2, no handshake protocol

**Initializing Communication (all values ​​in hex)**

* The Vitotronic periodically sends `0x05` (approximately every 2 seconds).
* Send `0x04` (EOT) to establish a defined initial state.
* Wait for the next `0x05` signal from the Vitotronic.
* Immediately respond with the synchronization sequence `0x16 0x00 0x00` (this sequence can also be sent periodically by the connected software to prevent a communication timeout).
* The Vitotronic responds with `0x06`.
* The periodic transmission of `0x05` then ceases.

**Ending Communication**
* Sending the "End of Transmission" (EOT) control character `0x04` resets the Vitotronic, causing it to resume the periodic transmission of `0x05`.
* It is recommended to send an `0x04` when starting an application to ensure a defined initial state. **Responses from Vitotronic**
* `0x15` NACK/Error
* `0x05` ENQ/not initialized
* `0x06` ACK; response to `0x16 0x00 0x00` and to correctly received telegrams. The program connected to a Vitotronic also responds to telegrams from the Vitotronic with `0x06`.

The communication appears to be based on [ASCII control characters](https://en.wikipedia.org/wiki/Control_character).

**Telegram Details:**

When **reading data**:
* `0x41` Telegram start byte
* `0xXX` Length of the payload (number of bytes between the telegram start byte (`0x41`) and the checksum)
* `0x0X` MessageIdentifier (lower 4 bits): `0x00` = Request, `0x01` = Response, `0x02` = UNACKD, `0x03` = Error
* `0x0X` FunctionCode (lower 5 bits): `0x01` = Virtual_READ, `0x02` = Virtual_WRITE, `0x07` = Remote_Procedure_Call<br />
Bits 5–7 represent a message sequence number, which is also included in the reply. * `0xXX 0xXX` 2-byte address of the data or procedure
* `0xXX` Number of bytes expected in the response
* `0xXX` Checksum = sum of the values ​​starting from the 2nd byte (excluding 0x41)

When **data is to be written**:
* `0x41` Telegram start byte
* `0xXX` Length of the payload (number of bytes between the telegram start byte (0x41) and the checksum)
* `0x0X` 0x00 = Request, 0x01 = Response, 0x03 = Error
* `0x0X` 0x01 = ReadData, 0x02 = WriteData, 0x07 = Function Call<br />
Bits 7, 6, and 5 can be set arbitrarily; they will also be set in the response.
* `0xXX 0xXX` 2-byte address of the data or procedure
* `0xXX` Number of bytes to be written
* `0xXX` ... Content to be written
* `0xXX` Checksum = sum of the values ​​starting from the 2nd byte (excluding 0x41)

Upon a **successful write operation**, the heating controller responds with:
`0x41 LE 0x01 0x02 @@ @@ NM XX`, where LE = length of the payload, @@ @@ = 2-byte address, NM = number of bytes written, and XX = checksum.<br />
Bits 7, 6, and 5, which were sent in the function type byte (the 4th byte) of the request, are also included in the response.
For example, if `0x02` (WriteData) was sent as the function type, `0x02` will appear in the response. If `0xA2` is sent, `0xA2` is returned.<sup><a name="fn1text"></a>[1](#fn1)</sup>


**Example: Querying the outside temperature (Vitotronic 333)**
* Send `0x41 05 00 01 55 25 02 82`
* Receive `0x06 41 07 01 01 55 25 02 07 01 8D`
* Response: 0x0107 = 263 = 26.3°

**Example: Querying the device identifier**
* Send `0x41 05 00 01 00 F8 02 00`
* Receive `0x06 41 07 01 01 00 F8 02 20 B8 DB`
* 0x20B8 = V333MW1

**Example: Setting the operating mode for Vitodens 333:**
* Send `0x41 06 00 02 23 23 01 XY xx`
* Receive `0x06 41 06 01 02 23 23 01 01 xx`
* XY:
* 0 = Shutdown
* 1 = DHW (domestic hot water) only
* 2 = Heating with DHW
* 3 = Always reduced mode
* 4 = Always normal mode

----
<sup><a name="fn1"></a>[1](#fn1text)</sup> Speculations regarding this behavior can be found in the [construction guide for the ...described in [USB_Duo-Sniffer](https://github.com/openv/openv/wiki/Bauanleitung-USB_Duo-Sniffer#datenverkehr-der-vitoconnect-100) and in [VitoConnect 100 with Raspberry PI as a proxy #425](https://github.com/openv/openv/issues/425#issuecomment-427967186).