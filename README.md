# 3c.CREATION FOR FILE TRANSFER USING TCP SOCKETS
## AIM
To write a python program for creating File Transfer using TCP Sockets Links
## ALGORITHM:
1. Import the necessary python modules.
2. Create a socket connection using socket module.
3. Send the message to write into the file to the client file.
4. Open the file and then send it to the client in byte format.
5. In the client side receive the file from server and then write the content into it.
## PROGRAM
Developed By: NITHILA R J
Register Number: 212225040285
Server.py
```
import socket

s = socket.socket()
s.bind(('localhost', 12348))
s.listen(1)

print("Waiting for client...")
c, addr = s.accept()
print("Client connected")

filename = "send.txt"

with open(filename, "rb") as f:
    data = f.read()

c.send(data)
print("File sent successfully")

c.close()
s.close()
```
Client.py
```
import socket

s = socket.socket()
s.connect(('localhost', 12348))

data = s.recv(1024)

with open("received.txt", "wb") as f:
    f.write(data)

print("File received successfully")

s.close()
```
## OUPUT
<img width="1462" height="942" alt="image" src="https://github.com/user-attachments/assets/809eded2-39ad-46b1-8102-4f85dd878254" />

## RESULT
Thus, the python program for creating File Transfer using TCP Sockets Links was 
successfully created and executed.
