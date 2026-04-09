Project Documentation: FTP (File Transfer
Protocol) Server in C
1. Project Overview
This project implements a basic File Transfer Protocol (FTP) Server using TCP socket
programming in C on a Linux platform.
The server allows multiple clients to connect and request files. Each client request is
handled using process-based concurrency with fork().
The server reads the requested filename from the client, checks for its availability, and
transfers the file along with a header indicating the file status and size.

2. Objectives
• Understand TCP socket programming
• Implement concurrent client handling using fork()
• Learn Linux system calls for file handling
• Design a simple file transfer protocol
• Practice networking and process management concepts

3. System Architecture
Client sends filename request to the server.
Server accepts the connection and creates a new child process.
The child process reads the filename, checks file existence, and sends the file to the client.
Parent process continues to listen for new client connections.

4. Working Principle
Step 1: Server creates a TCP socket.
Step 2: Server binds to the specified port.
Step 3: Server listens for client connections.
Step 4: Server accepts the client request.
Step 5: Server creates a child process using fork().
Step 6: Child process handles file transfer.
Step 7: Parent process waits for new clients.

5. Header Protocol Used
Before sending the file data, the server sends a header to the client:
OK -> File found, followed by file size
ERR -> File not found
Example:
OK 2048

6. System Calls Used
socket() : Create TCP socket
bind() : Bind socket to port
listen() : Listen for connections
accept() : Accept client request
fork() : Create child process
open() : Open requested file
read() : Read file data
write() : Send data to client
stat() : Get file size
close() : Close file/socket descriptors

7. Compilation and Execution
Compile:
gcc server.c -o server
Run:
./server
Example:
./server 9000

8. File Transfer Flow
Client sends: filename
Server replies: OK
Server sends: file data

9. Features
• Concurrent client handling
• Efficient buffer-based file transfer
• Simple custom protocol
• Lightweight implementation
• Linux system call usage

11. Conclusion
This project demonstrates the implementation of a concurrent FTP server using C
programming, Linux system calls, and TCP networking concepts.
It provides practical understanding of networking, file handling, and process management.

12. Author
Prathmesh Dagade
BTech IT TY
Socket Programming Project
