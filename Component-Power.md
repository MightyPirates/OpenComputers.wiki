This components represents a [[Power Distributor block|Blocks#power-distributor]]. It can be used to figure out how much power there is available in their component network.

Component name: `power`.  
Callbacks:
- `buffer(): number`  
  The currently globally stored energy. This is the energy stored across all [[capacitors|Blocks#capacitor]] connected to this component network.
- `bufferSize(): number`  
  The maximum amount of energy that can be stored. This is the amount of energy that can be stored across all capacitors connected to this component network.

Example use:
```lua
local p = component.power -- get primary power distributor
print("Global buffer fill rate: " .. math.floor(100 * p.buffer() / p.bufferSize()) .. "%")
```