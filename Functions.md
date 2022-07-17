# Available functions
The library provides the following functions which are implemented as "methods". This means these functions are called using the `object:functionName()` syntax and are designed to pass and receive the associated object back and forth
### new()
The new() function accepts a table with a host and port as an argument and returns a new client connection object. It does not connect or do anything until it's instructed to do so with the other methods. You can set the call backs and other parameters by placing them in a table as an argument or not at all... if you do not set some parameters, they will be set to defaults to avoid errors.

**Usage:**
```lua
-- create the object to be modified later using the other functions
local connection = TCP.client.new {
    ['host'] = '0.0.0.0',
    ['port'] = 1111
}

-- alternatively create the object with all the parameters or some of the parameters set:
local connection = TCP.client.new {
    ['host']     = '0.0.0.0',
    ['port']     = 1111,
    ['debug']    = true,         -- optional, defaults to false
    ['line_end'] = "\n",         -- optional, defaults to "\n"
    ['onCon']    = somefunction, -- optional but defaults to a blank function
    ['onDis']    = somefunction, -- optional but defaults to a blank function
    ['onMsg']    = somefunction  -- optional but defaults to a blank function
}
```
### set_line_terminator()
The set_line_terminator() function allows you to specify on what characters the library uses to determine the end of sent and received message and the beginning of another. This will default to "\n" if you do not set it. This function will only accept a "string" as determined by the LUA type system.

**Usage:**
```lua
Connection:set_line_terminator("\n\r") -- returns nothing
```
Setting this value to an empty string or nil will mean your program will never receive a call back telling you a message is received. Rather it will just continue to add the incoming textual stream to the buffer until your game client probably locks up from lack of RAM capacity! 
### on_connect()
The on_connect() function is used to set a function that will be called when the client connects or fails to connect. The function you provide will receive as it's first argument the connection object itself and as it's second argument an error message or nil

**Usage:**
```lua
Connection:on_connect(
    function(conn, errmsg)
        if errmsg then
            print("failed to connect")
        else
            print("we are connected or not") 
        end
    end
)
-- alternatively you can define your function elsewhere and send just a reference to it
local function foo(conn, errormsg)
    print("we are connected or not")
end

Connection:on_connect(foo)
```
### on_disconnect()
the on_disconnect function is used to set a function that will be called when the client disconnects. The function you provide will receive as it's first argument the connection object itself.

**Usage:**
```lua
Connection:on_disconnect(
    function(conn) 
        print("we have disconnected") 
    end
)
-- alternatively you can define your function elsewhere and send just a reference to it
local function foo(conn)
    print("we have disconnected")
end

Connection:on_disconnect(foo)
```
### on_message()
the on_message() function is used to set a function that will be called when the client receives a message that ends with the designated line ending. The function you provide will receive as it's first argument the connection object itself and as a second argument a string that is the message that has been received excluding the line ending marker.

**Usage:**
```lua
Connection:on_message(
    function(conn,msg) 
        print("we received a message: "..msg) 
    end
)
-- alternatively you can define your function elsewhere and send just a reference to it
local function foo(conn, msg)
    print("we received a message: "..msg)
end
```
### is_connected()
The is_connected() function accepts no arguments and will return two values, the first is the connection object itself, the second is a boolean that is either true or false. This function asks the underlying layer for the "peerName" to see if the connection is truly connected. It is also used internally for this purpose due to a buggy underlying connection system.

**Usage:**
```lua
Connection:is_connected() -- returns true or false based on whether the connections responds to tcp's peerName request
```
### debug()
The debug() function accepts a true or false boolean value and returns nothing. Setting this to "true" will give many debug messages that can help you follow execution of the code.

**Usage:**
```lua
Connection:debug(true) -- debug messages turned on
Connection:debug(false) -- debug messages turned off
```
