# Lua Code 

> **Note**
> The Lua Code both supports Lua and luau(Lua implemented to games)

***

Exploit:  

    local cdotapi = loadstring(("https://raw.githubusercontent.com/D3x-Scripts/cursor.api/main/lua.lua"))()

***

Serverside(coming soon):

    local cdotapi = require(0)


***

Module to get(coming soon):

    https://www.roblox.com/library/0 


***


Initalise a new cursor:
    `<func> initc(v: text)`  


    cdotapi.initc("cursor.api FTW")

Get Cursor:
     `<func> cursor()` 

    cdotapi.cursor()

Get Cursor value from pos:
    `<func> getc(pos: number)`
 

    cdotapi.getc(3) <--- Gets from the .initc function

Compare cursor value from pos to a value:
     `<func> comparec(pos: number,value: text)` 

    cdotapi.comparec(3,"r") <--- true  
    cdotapi.comparec(2,"r") <--- false

Replace cursor value from pos:
    `<func> replacec(pos:number,v: text)` 
    
    cdotapi.replacec(3,”a”)
    







