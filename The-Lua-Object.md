So you want to use Lua in your C++ program? Well first of all you need a Lua context. You can easily create one by simply declaring a variable of the type Lua.

```c++
#include <luacppinterface.h>

int main()
{
    Lua lua;
    return 0;
}
```

That's right, Lua has a default constructor (no parameters) and the mere act of declaring one gives you a Lua context. This is where it all begins!

##Pointer form

You can also create a Lua object like this, if you like pointers:
```c++
#include <luacppinterface.h>

int main()
{
    Lua* lua = new Lua();
    return 0;
}
```

##Shared Pointer Form

Or like this, if you don't like managing memory:

```c++
#include <memory>
#include <luacppinterface.h>

int main()
{
    std::shared_ptr<Lua> lua( new Lua() );
    return 0;
}
```

But for the purposes of this tutorial, lets stick with just `Lua lua`

##Copying

Copying the Lua object around is quite simple.

```c++
#include <luacppinterface.h>

int main()
{
    Lua lua;
    Lua lua2 = lua;
    return 0;
}
```

The object is quite small so passing it around does not cost much either.

```c++
#include <luacppinterface.h>

void hello(Lua lua)
{
    // ... do something
}

int main()
{
    Lua lua;
    hello(lua);
    return 0;
}
```


#Stuff you can do

##Hello world

Of course, just having a context is like, useless. You need to be able to do more. More importantly, you need to be able to use a Lua Script! Let's say we have a simple Lua script:

```lua
print ('hello moon')
```

How do we run this? 

```c++
Lua lua;
lua.RunScript("print ('hello moon')");
```

##Running a script from a file

LuaCppInterface doesn't do file loading. That's your job. You just give it strings to run. But if you want to run a script from a file, here's how

```c++
#include <fstream>
#include <streambuf>
#include <luacppinterface.h>

int main()
{
  std::ifstream file("hello.lua");
  std::string script((std::istreambuf_iterator<char>(file)), std::istreambuf_iterator<char>());
  Lua lua;
  lua.RunScript(script);

  return 0;
}
```