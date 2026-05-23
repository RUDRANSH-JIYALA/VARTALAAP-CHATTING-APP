# VARTALAAP - Multi-User Chat Application

A robust, multi-threaded Java-based chat application that enables real-time messaging between multiple users with support for both public and private conversations. VARTALAAP provides both a graphical user interface and a command-line interface for seamless communication.

## Overview

VARTALAAP is a full-featured chat server with multiple client implementations. It allows users to engage in group conversations, exchange private messages, share files, and maintain conversation history. The application uses socket programming for network communication and supports concurrent user sessions.

## Features

- **User Authentication**: Secure login and registration system with credentials stored locally
- **Public Chat**: Broadcast messages to all connected users in real-time
- **Private Messaging**: Send direct messages to specific users with delivery confirmation
- **File Transfer**: Share files between users with automatic file naming to prevent conflicts
- **Chat History**: Retrieve and view complete conversation history for both public and private chats
- **Multi-Client Support**: Choose between GUI and command-line interfaces
- **Concurrent Connections**: Handle multiple simultaneous user connections efficiently
- **User Status Notifications**: Automatic notifications when users join or leave the chat
- **Timestamp Logging**: All messages are logged with precise timestamps

## System Requirements

- Java Development Kit (JDK) 8 or higher
- Java Runtime Environment (JRE) 8 or higher
- Minimum 256 MB RAM
- Network connectivity between client and server

## Project Structure

```
VARTALAAP/
├── ChatServer.java           # Server application handling connections
├── ChatClient.java           # Command-line client interface
├── ChatClientGUI.java        # Graphical user interface client
├── users.txt                 # User credentials database (auto-generated)
├── public_chat.txt           # Public conversation logs (auto-generated)
├── received_files/           # Directory for shared files (auto-generated)
└── [username]_[username].txt # Private conversation logs (auto-generated)
```

## Installation

### Clone or Download the Repository

```bash
git clone https://github.com/yourusername/vartalaap.git
cd vartalaap
```

### Compile the Source Code

Navigate to the project directory and compile all Java files:

```bash
javac ChatServer.java
javac ChatClient.java
javac ChatClientGUI.java
```

## Configuration

### Server Configuration

Edit the `ChatServer.java` file to modify the following constants if needed:

```java
private static final int PORT = 12345;              // Main chat server port
private static final int FILE_PORT = 12346;         // File transfer port
private static final String FILE_DIR = "received_files";  // Directory for received files
```

### Client Configuration

Edit the configuration constants in client files:

**ChatClient.java and ChatClientGUI.java:**
```java
private static final String SERVER_ADDRESS = "10.12.42.59";  // Server IP address
private static final int SERVER_PORT = 12345;                // Server port
```

Update these values to match your server's IP address and port.

## Usage

### Starting the Server

Run the server on the machine where it will be hosted:

```bash
java ChatServer
```

You should see output indicating:
```
Chat server is running on port 12345
File server running on port 12346
User data loaded.
```

### Running the Command-Line Client

Open a terminal and run:

```bash
java ChatClient
```

Follow the prompts to login or register:
```
Connected to the chat server.
Do you want to login or register? (login/register): register
Enter username: john_doe
Enter password: securepassword
```

#### Command-Line Client Commands

- **Public Message**: Simply type your message and press Enter
- **Private Message**: `/private username message content here`
- **View History**: `/history` - displays all public and private conversations
- **Exit**: `/exit` - leave the chat gracefully

### Running the GUI Client

Execute the graphical client:

```bash
java ChatClientGUI
```

The GUI provides an intuitive interface with the following features:

- **Login/Register Dialog**: Authenticate with your credentials on startup
- **Chat Area**: Central display for all messages
- **Message Field**: Type and send messages
- **Send Button**: Submit your message to the chat
- **Emoji Button**: Access a panel of common emojis to enhance messages
- **Private Chat**: Open a dialog to send direct messages to specific users
- **File Button**: Browse and send files to other users
- **User List**: View online users (infrastructure for future expansion)

## Network Communication Protocol

### Main Chat Protocol

Clients communicate with the server using a line-based protocol:

- Authentication requests: `/<command> <username> <password>`
- Public messages: `<message_content>`
- Private messages: `/private <recipient_username> <message_content>`
- Special commands: `/exit`, `/history`

### File Transfer Protocol

File transfers use a separate connection on port 12346 with binary transmission:

1. Sender establishes connection to file server port
2. Sends sender username, recipient username, filename, and file size
3. Transmits file in 4KB chunks
4. Server notifies recipient of file availability

## Data Storage

### users.txt

Stores registered user credentials in the format:
```
username:password
john_doe:securepassword
jane_smith:anotherpassword
```

### public_chat.txt

Logs all public messages with timestamps:
```
[14:30:45] john_doe: Hello everyone
[14:31:22] jane_smith: Hi John, how are you?
```

### Private Chat Files

Named as `[user1]_[user2].txt` (usernames sorted alphabetically):
```
[14:32:10] [Private from john_doe]: How's the project going?
[14:32:45] [Private to jane_smith]: It's coming along well
```

### received_files/

Contains all transferred files with unique timestamps:
```
1715945400000_document.pdf
1715945523000_image.jpg
```

## Troubleshooting

### Connection Refused

**Problem**: "Error connecting to server" message appears
- Ensure the server is running on the specified address and port
- Verify the SERVER_ADDRESS constant matches your server's IP address
- Check firewall settings to allow connections on ports 12345 and 12346

### Authentication Failures

**Problem**: "Invalid username or password" error
- Verify credentials are correctly entered (case-sensitive)
- Ensure users.txt file exists in the server directory
- Confirm you're using the correct login or register command

### File Transfer Not Working

**Problem**: Files not being received or saved
- Verify the `received_files/` directory exists and has write permissions
- Ensure the file server port (12346) is open and accessible
- Check that sufficient disk space is available

### Message Delivery Issues

**Problem**: Messages appear delayed or not received by some users
- Verify all clients are still connected (check server console output)
- Ensure the recipient is online for private messages
- Check network connectivity and bandwidth

## Security Considerations

- Passwords are stored in plain text in `users.txt`. For production use, implement encryption
- Consider using secure socket connections (SSL/TLS) for sensitive deployments
- Validate and sanitize all user inputs to prevent injection attacks
- Implement user input size limits to prevent buffer overflow issues
- Add rate limiting to prevent spam and denial-of-service attacks

## Future Enhancements

- User authentication with encrypted password storage
- SSL/TLS encryption for secure communication
- Database integration for persistent user management
- User profiles and avatars
- Message persistence in a database
- Audio and video calling features
- Message encryption for private conversations
- Group chat creation and management
- Message search functionality
- User blocking and muting features
- Read receipts and typing indicators

## License

This project is provided as-is for educational purposes. Modify and distribute as needed.

## Contributing

Contributions are welcome. Please follow these guidelines:

1. Fork the repository
2. Create a feature branch for your changes
3. Test thoroughly before submitting
4. Submit a pull request with a clear description of your changes

## Support

For issues, questions, or suggestions, please open an issue on the GitHub repository.

## Authors

VARTALAAP Chat Application - Multi-user communication platform

## Acknowledgments

This application demonstrates fundamental concepts in:
- Multi-threaded programming
- Socket programming and network communication
- Java GUI development with Swing
- File handling and I/O operations
- Authentication and user management
