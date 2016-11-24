# **Memory optimization**
- - - -

According to [this](https://hackaday.com/2015/03/18/how-to-directly-program-an-inexpensive-esp8266-wifi-module/) site, in our NodeMCU is _"**~80kB DRAM** (Data RAM), and **~35kB of high speed IRAM** (Instruction RAM)"_. Processor in ESP8266 uses a Harvard architecture. _"The IRAM is loaded at boot with whatever the user wants to keep on-processor, though the processor can run code directly off of the external flash at a lower speed"._

_"The ESP8266 use onchip RAM and offchip Flash memory connected using a dedicated SPI interface. Both of these are very limited (when compared to systems than most application programmer use). The SDK and the Lua firmware already use the majority of this resource (the later build versions keep adding useful functionality, and unfortunately at an increased RAM and Flash cost)."_ [[source](https://nodemcu.readthedocs.io/en/master/en/lua-developer-faq/#how-is-coding-for-the-esp8266-different-to-standard-lua)]

Size of RAM seems to be even quite good. However, it's **very very little** while using LUA language. Therefore we must save RAM on each step. Each loaded module take a lot of RAM. How to manage with it? There are multiple ways to ommit this obstacle.

#### 1. **How memory is managed in NodeMCU** (optional)

- If you want to learn how Lua events and callbacks work - read [this topic in documentation](https://nodemcu.readthedocs.io/en/master/en/lua-developer-faq/#esp8266-specifics), it's quite good explained how it's working "under the hood". However, it may be quite complicated and too long...

#### 2. **How it connects with our code**

- It is important that **any event callback task is associated with a single Lua function**. Even dofile("...") can be treated as a special case of it.
    
    - Let's look at variables - any **Global will persist until we reassign it to _nil_**. This is how we can **recover some RAM!** As some libraries don't correctly do dereference, it's good to use Globals and _nil_ manually.
    
    - On the other side, there are **Upvalues**, which are built-in LUA language (just _closure_ feature). They are taking **a lot of RAM**, because of technical background connected with references and garbage collector... Upvalues are variables created in a functions and available in its' inner scopes (in inner functions). Therefore there is a huge overhead of RAM while creating applications.

- Example how to [**avoid running out of RAM**](https://nodemcu.readthedocs.io/en/master/en/lua-developer-faq/#can-i-encapsulate-actions-such-as-sending-an-email-in-a-lua-function) in our code.

- [**Avoid tmr.delay() !**](https://nodemcu.readthedocs.io/en/master/en/lua-developer-faq/#when-and-why-should-i-avoid-using-tmrdelay) - Great explanation "When and why should i avoid using tmrdelay".

- How to [**avoid a PANIC loop**](https://nodemcu.readthedocs.io/en/master/en/lua-developer-faq/#how-do-i-avoid-a-panic-loop-in-initlua) in "init.lua".

#### 3. **How to optimize RAM and Flash memory**

[Everything](https://nodemcu.readthedocs.io/en/master/en/lua-developer-faq/#techniques-for-reducing-ram-and-spiffs-footprint) about it in the Documentation.

1. **Flash the newest firmware**

    and ...

2. **Choose only these modules you really need**

    While flashing of course. Use [Cloud Build Service](https://nodemcu-build.com/).

2. **Reduce size of compiled code**

    Instead of ```dofile("file.lua")``` use ```node.compile("file.lua)``` and next ```require("file")``` which will firstly run compiled version of file ("file.lc").

3. **Reduce flash footprint**

    Use (LuaDrcDiet)[http://luaforge.net/projects/luasrcdiet/]** - to minimize file size.

4. **Don't use debug information**

5. **Use alternative memory optimization**

    You can use ["Massive memory optimization"](http://www.esp8266.com/viewtopic.php?f=19&t=1940). However, it causes that our program will operate not only in RAM (loaded once from flash) but also it will use a flash memory a lot. Therefore, lifetime of our flash memory will be quickly reduced. It's the mechanism of last resort.

6. **Use Globals**
    
    ...and reassign them to ```nil``` after using them.
    
7.  **Use volatile modules**
    
    Modules also can be reassinged to ```nil``` ...but **inside** of them. Read how to do it - at the bottom of [this paragraph](https://nodemcu.readthedocs.io/en/master/en/lua-developer-faq/#how-do-i-minimise-the-footprint-of-running-application).
