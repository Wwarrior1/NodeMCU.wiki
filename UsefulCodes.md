# **Useful Codes**
- - -

## **Useful Commands**

```file.remove("init.lua")```

```node.compile("info.lua")```

```require("basic") == dofile("basic.lc")```

```package.loaded['filename']=nil | only with require()```

```collectgarbage()```

## **Useful codes**

* ### Module templates

```
local M, module = {}, ...
...
function M.init(csocket)
    package.loaded[module]=nil
    ...
end
...
return M
```

Using: ```require("connector").init(c)```

```
local module = _  -- this is a situation where using an upvalue is essential!
return function (csocket)
  package.loaded[module]=nil
  module = nil
  ...
end
```

Using: ```require("connector")(c)```

###### *last updated: 2017-01-23*