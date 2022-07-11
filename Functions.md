# Available functions
The library provides the following functions which are implemented as "methods". This means these functions are called using the `object:functionName` syntax and are designed to pass and receive the associated object back and forth
### set_line_terminator
The set_line_terminator function allows you to specify on what characters the library uses to determine the end of sent and received message and the beginning of another. This will default to "\n" if you do not set it. This function will only accept a "string" as determined by the LUA type system.
#### usage
```lua
Connection:set_line_terminator("\n\r") -- returns nothing
```
Setting this value to an empty string or nil will mean your program will never receive a call back telling you a message is received. Rather it will just continue to add the incoming textual stream to the buffer until your game client probably locks up from lack of RAM capacity! 
### on_connect
The on_connect function is used to set a function that will be called when the client connects. The function you provide will receive as it's first argument the connection object itself
#### usage
```lua
Connection:on_connect(
    function(conn) 
        print("we are connected or not") 
    end
)
-- alternatively you can define your function elsewhere and send just a reference to it
local function foo(conn)
    print("we are connected or not")
end

Connection:on_connect(foo)
```
### on_disconnect
the on_disconnect function is used to set a function that will be called when the client disconnects. The function you provide will receive as it's first argument the connection object itself
####
```lua
Connection:on_disconnect(
    function(conn) 
        print("we are connected or not") 
    end
)
-- alternatively you can define your function elsewhere and send just a reference to it
local function foo(conn)
    print("we are connected or not")
end

Connection:on_disconnect(foo)
### on_message
