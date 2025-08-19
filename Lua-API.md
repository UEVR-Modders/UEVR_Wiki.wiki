## Pros

* Easy to read
* Simple to learn
* Automatic handling of properties through Praydog's API

## Cons

* No memory handling
* Some types are not supported
* Unable to modify return values in a hooked function

## Basics

Get a property (case sensitive)
```lua
obj.Property
```

Call a function (case sensitive)
```lua
obj:YourFunction()
```

Get a UClass object (case sensitive with game path)
```lua
local function find_required_object(name)
    local obj = uevr.api:find_uobject(name)
    if not obj then
        error("Cannot find " .. name)
        return nil
    end

    return obj
end

local hitresult_c = find_required_object("ScriptStruct /Script/Engine.HitResult")
```

Get a static UClass object (default class object)
```lua
local find_static_class = function(name)
    local c = find_required_object(name)
    return c:get_class_default_object()
end

local Statics = find_static_class("Class /Script/Engine.GameplayStatics")
```

Get objects matching class (false = exclude default objects, true = include default objects)
```lua
class_obj:get_objects_matching(bool)
```

Make a Vector3f or Vector3d (set to whatever you need)
```lua
local my_vector3f = Vector3f.new(0,0,0) --UE4
local my_vector3d = Vector3d.new(0,0,0) --UE5
```

Make an FNAME from string
```lua
local kismet_string_library = find_static_class("Class /Script/Engine.KismetStringLibrary")
local yourstring_fname = kismet_string_library:Conv_StringToName("YourString")
```

Print to console

Print name of object (full or object name)
```lua
print("Obj full name: ", obj:get_full_name()) or print("Obj name: ", obj:get_fname:to_string())
```

Print FNAME to string
```lua
print("FNAME to string: ",obj:to_string())
```

Print vectors
```lua
print("Vectors: ", obj.x, obj.y, obj.z)
```

UEVR API

UEVR Params

UEVR Callbacks

UObject Hook

## Lua Prefabs and Examples

### Directional Audio
For fixing audio direction when using Aim Methods outside of "game"
```lua
if hmd_component~=nil then
   PlayerController:SetAudioListenerOverride(hmd_component,FVector,FRotator)
end
```
- needs HMD component or similar object (origin of listener)
- Vector and Rotator are relative and can be set to (0,0,0)
