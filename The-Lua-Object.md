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

Funny thing is, nothing happens. You compile the above program, run it, and nothing gets printed.

Weird.

It turns out RunScript returns a string. This string gives you information about what happened to the run. Let us modify our program a bit.

```c++
Lua lua;
std::string result = lua.RunScript("print ('hello moon')");
std::cout << result << std::endl;
```

All of a sudden, we see it! The script had an error! You should get this error too.

```
resultError: [string "print ('hello moon')"]:1: attempt to call global 'print' (a nil value)
```

What? no `print`? How do we write to the console then? Do we have to write all the functions ourselves?

The answer is no.

Lua comes with a set of [standard libraries](http://www.lua.org/manual/5.2/manual.html#6) that you can use to debug your code. The Lua context is basically really empty so you decide whatever you want to put in it. So if you want to you can load the standard libraries like this:

```c++
Lua lua;
lua.LoadStandardLibraries();
std::string result = lua.RunScript("print ('hello moon')");
std::cout << result << std::endl;
```

Notice that the result now returns "No errors".

##Running a script from a file

Now, so far we have only been running strings. If you have some more complex code, its better to put it in a Lua file. The thing is, LuaCppInterface doesn't do file loading. That's your job. You just give it strings to run. But if you want to run a script from a file, here's how:

```c++
#include <fstream>
#include <streambuf>
#include <luacppinterface.h>

int main()
{
  std::ifstream file("hello.lua");
  std::string script((std::istreambuf_iterator<char>(file)), std::istreambuf_iterator<char>());
  Lua lua;
  lua.LoadStandardLibraries();
  std::string result = lua.RunScript(script);
  std::cout << result << std::endl;

  return 0;
}
```

All is well and good. We can now load a file and run the Lua script! This is great. But how is this useful? First of all, let us have a look at a very basic use-case of a Lua script: a Configuration File. In order to be able to use a script as a Configuration File, we must first of all understand the [Global Environment](https://github.com/davidsiaw/luacppinterface/wiki/The-Global-Environment).

Next: [The Global Environment](https://github.com/davidsiaw/luacppinterface/wiki/The-Global-Environment)