# LUA guide
These pages describe the provided Lua API
Each entity can currently have one Lua script attached to it.

A basic script looks like the following:
```lua
function setup()
end

function update()
end
```
The setup function is called at the creation of the object, while the update function is called every game loop.


## Simple movement example code with other random features

```lua
function setup()
	print("Hello World Boot");

	print(self:GetTagComponent().Tag);
	print(self:GetTransformComponent().position.x);
	ent = Engine:GetCurrentScene():GetEntityByTag("ColoredB");
	ent:GetLuaScript():Get("test").testVar = "New Data";
	print(ent:GetLuaScript():Get("test").testVar);
end

function update()
	if Engine:GetInput().IsKeyPressed("A") == true then
			self:GetTransformComponent().position.x = self:GetTransformComponent().position.x - 0.5;
	end
	if Engine:GetInput().IsKeyPressed("D") == true then
			self:GetTransformComponent().position.x = self:GetTransformComponent().position.x + 0.5;
	end
	if Engine:GetInput().IsKeyPressed("W") == true then
			self:GetTransformComponent().position.y = self:GetTransformComponent().position.y - 0.5;
	end
	if Engine:GetInput().IsKeyPressed("S") == true then
			self:GetTransformComponent().position.y = self:GetTransformComponent().position.y + 0.5;
	end
end
```