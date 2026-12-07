# Ex-5a-Socket-Creation-for-HTTP

# Name: Joshna.M
# Reference Number: 212225230118

# AIM :
To write a PYTHON program for socket for HTTP for web page upload and download.

# ALGORITHM:
1.Start the program.
2.Get the frame size from the user
3.To create the frame based on the user request.
4.To send frames to server from the client side.
5.If your frames reach the server it will send ACK signal to client otherwise it will send NACK signal to client.
6.Stop the program

# PROGRAM:
**1. Server Program (server.py)**
```
import socket
s = socket.socket()
s.bind(("localhost", 1234))
s.listen(1)
print("Server is waiting for client...")
conn, addr = s.accept()
print("Client connected:", addr)
request = conn.recv(1024).decode()
print("Request:", request)
with open("index.html", "rb") as f:
    webpage = f.read()
response = (
    b"HTTP/1.1 200 OK\r\n"
    b"Content-Type: text/html\r\n"
    + b"Content-Length: " + str(len(webpage)).encode()
    + b"\r\nConnection: close\r\n\r\n"
    + webpage
)
conn.sendall(response)
print("Webpage sent successfully!")
conn.close()
s.close()
```
**2. Client Program (client.py)**
```
import socket
import webbrowser
import os
s = socket.socket()
s.connect(("localhost", 1234))
request = "GET / HTTP/1.1\r\nHost: localhost\r\n\r\n"
s.sendall(request.encode())
data = b""
while True:
    part = s.recv(4096)
    if not part:
        break
    data += part
# Remove HTTP headers
webpage = data.split(b"\r\n\r\n", 1)[1]
# Save downloaded webpage
filename = "download.html"
with open(filename, "wb") as f:
    f.write(webpage)
print("Webpage downloaded successfully!")
print("Saved as download.html")
# Open webpage automatically
filepath = os.path.abspath(filename)
webbrowser.open("file://" + filepath)
print("Webpage opened in browser!")
s.close()
```
**index.html**
```
<html>
<head>
    <title>My Webpage</title>
</head>
<body>
    <h1>Welcome</h1>
    <p>HTTP Socket Programming</p>
</body>
</html>
```
# OUTPUT:

<img width="1600" height="306" alt="image" src="https://github.com/user-attachments/assets/960b327d-1d8f-4cdf-9969-e755e1ebdba5" />

<img width="1600" height="794" alt="image" src="https://github.com/user-attachments/assets/27ecc057-a286-4447-b26d-9bc103ca699b" />

# RESULT:
Thus the socket for HTTP for web page upload and download created and Executed
