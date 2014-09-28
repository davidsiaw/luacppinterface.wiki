The LuaReference object is the object that LuaTable, LuaCoroutine, LuaFunction<SIGNATURE> and LuaUserdata inherit from. It is the basis of LuaCppInterface's reference objects. The LuaReference object carries with it the lua_State* of the Lua object that created it. Therefore, as long as a LuaReference to a Lua object lives, the context will **NEVER DIE**

-- todo -- more