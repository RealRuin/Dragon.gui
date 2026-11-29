# Dragon.gui
A simple Roblox UI Library, still work in progress. Testing will be done with [Potassium](https://potassium.pro).

Made for executor environments, do not use this in studio, it probably won't work.

## Guide
Loading the library:
```luau
local library = loadstring(game:HttpGet("https://raw.githubusercontent.com/RealRuin/Dragon.gui/refs/heads/main/source.luau"))()
```
Creating a window:
```luau
local window = library:CreateWindow({Name = "Example",Executor = true})
```
Creating tabs:
```luau
local tab = window:CreateTab({Name = "Example"})
```
Creating Sections:
```luau
local section = tab:CreateSection({Side = "Left"})
```
Creating Labels:
```luau
local label = section:CreateLabel({Text = "Example",Align = "Left"})
```
Creating Buttons:
```luau
local button = section:CreateButton({Name = "PrintButton",Callback = function()
    print("Hello world!")
end})
```
