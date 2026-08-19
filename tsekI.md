Structs
[tsekIWindow](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekIWindow)

A struct encapsulating a specific window. Members not directly accessible.

[tsekIContext](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekIContext)

A struct encapsulating a windowing context. Members not directly accessible.

[tsekIPixelFormat](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekIPixelFormat)

A struct specifying information about how pixel data is stored.

[tsekIWindowInfo](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekIWindowInfo)

A struct specifying parameters for window creation.

[tsekICallbacks](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekICallbacks)

A struct containing pointers to functions called upon certain window events.

[tsekIRect](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekIRect)

A utility struct containing size and position data of a rectangle.

[tsekISocket](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekISocket)

A struct containing a handle to a socket.

[tsekIAddressInfo](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekIAddressInfo)

A struct containing info about a host address.

[tsekITLSContext](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekITLSContext)

A struct containing a handle to a TLS context.

[tsekITLSSocket](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekITLSSocket)

A struct containing a handle to a TLS socket

Enums
[tsekIKeyCode](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekIKeyCode)

An enum with platform-agnostic codes for every keyboard and mouse button.

[tsekIWindowState](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekIWindowState)

An enum specifying fullscreen state of a window.

[tsekIWindowParam](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekIWindowParam)

An enum specifying modifiable and retrievable properties of a window.

Functions
Windowing
[tsekI_init(0)](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekI_init)

Initialises tsekI.

[tsekI_quickstart(4)](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekI_quickstart)

A utility function to initialise a context and window with default window info and load OpenGL.

[tsekI_fill_context(1)](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekI_fill_context)

Initialises a context with required platform-specific info, and binds as default context used in all other functions.

[tsekI_destroy_context(1)](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekI_destroy_context)

Destroys and frees a context.

[tsekI_create_window(3)](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekI_create_window)

Creates a window with specified info.

[tsekI_destroy_window(1)](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekI_destroy_window)

Destroys and frees a window.

[tsekI_is_window_closed(1)](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekI_is_window_closed)

Returns if window has been closed.

[tsekI_update_window(1)](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekI_update_window)

Registers window events and calls callbacks.

[tsekI_get_time(1)](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekI_get_time)

Returns relative time.

[tsekI_get_fixed_time(1)](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekI_get_fixed_time)

Returns time since window opening.

[tsekI_set_time(2)](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekI_set_time)

Sets relative time.

[tsekI_allocate_time(4)](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekI_allocate_time)

Sleeps for time appropriate to maintain a desired framerate.

[tsekI_get_cursor_visible(1)](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekI_get_cursor_visible)

Returns the cursor visibility in a window.

[tsekI_set_cursor_visible(2)](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekI_set_cursor_visible)

Sets the cursor visibility in a window.

[tsekI_swap_buffers(1)](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekI_swap_buffers)

Swaps the display and rendering buffer of the window for graphics purposes.

[tsekI_get_param(3)](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekI_get_param)

Puts value of specified window parameter in given pointer.

[tsekI_set_param(3)](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekI_set_param)

Sets value of specified window paramater from given pointer.

Networking
[tsekI_init_network(0)](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekI_init_network)

Initialises tsekI networking capabilities.

[tsekI_cleanup_network(0)](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekI_cleanup_network)

Frees any memory allocated during network initialisation.

[tsekI_get_address_info(3)](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekI_get_address_info)

Runs DNS to find host information.

[tsekI_display_addrinfo(1)](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekI_display_addrinfo)

Displays IP and Port from tsekIAddrInfo

[tsekI_destroy_address_info(1)](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekI_destroy_address_info)

Frees allocated addrinfo.

[tsekI_socket_create(1)](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekI_socket_create)

Initialises a socket for use.

[tsekI_socket_close(1)](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekI_socket_close)

Closes and frees a socket, stopping any connection.

[tsekI_socket_bind(2)](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekI_socket_bind)

Associates a socket with a port to receive connections.

[tsekI_socket_listen(2)](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekI_socket_listen)

Sets a socket to listen for incoming connections.

[tsekI_socket_accept(3)](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekI_socket_accept)

Accepts the first incoming connection, and returns host information.

[tsekI_socket_connect(2)](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekI_socket_connect)

Attempts to connect to a server.

[tsekI_socket_send(4)](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekI_socket_send)

Sends char buffer to the desired socket.

[tsekI_socket_recv(4)](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekI_socket_recv)

Receives data from the desired socket.

[tsekI_socket_geterror(1)](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekI_socket_geterror)

Returns the last error a socket encounters.

[tsekI_socket_set_nonblocking(2)](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekI_socket_set_nonblocking)

Sets a socket to wait or not wait for data when receiving.

[tsekI_TLS_init(1)](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekI_TLS_init)

Initialises TLS capability provided by the OS

[tsekI_TLS_connect(4)](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekI_TLS_connect)

Connects to a secure server with TLS handshake.

[tsekI_TLS_send(3)](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekI_TLS_send)

Sends a message with TLS encryption.

[tsekI_TLS_recv(3)](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekI_TLS_recv)

Receives and decrypts a TLS message.

[tsekI_TLS_destroy_socket(2)](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekI_TLS_destroy_socket)

Destroys and frees a TLS socket, closing connection.

[tsekI_TLS_destroy_context(1)](https://github.com/SentientDoorknob/tsekX/wiki/tsekI/tsekI_TLS_destroy_context)

Destroys and frees a TLS context.