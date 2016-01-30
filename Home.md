To run client program:

Download and place the following files into the same package (default coded package name is _client_):

Client.java
DataObject.java
Decrypt.java
Encrypt.java
XOR.java

Compile and run the Client.java file.  The client should then automatically connect to the server.  Enter text to be encrypted; the client software will encode the text in Base64 encoding, encrypt it using my custom XOR algorithm, and then send it to the server in the form of a _DataObject_ object, containing the encrypted data and the encryption key.

The server will then process the object, decrypt and decode the data, and then re-encode and re-encrypt the plain text and send it back to the client as the same sort of _DataObject_ object.

The client will then decrypt and decode the data to retrieve the original plaintext.

The code is sloppy and not well commented; it is only meant as a proof of concept, which demonstrates that we can connect to a remote server, exchange objects containing encryption data, and successfully extract the original user data from such objects.  When the server sends the encrypted text back to the client, the encrypted data sent by the server is reported in the windows as being different than what the client receives, and I'm not really sure why this is, but the point is, it works...

(January 29, 2016)