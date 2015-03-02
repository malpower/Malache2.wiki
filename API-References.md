## Malache

### require()
this is referred to require() of node.

### loadPlug(module)
use require() to load the "module" in Plugs folder.

### Flow
This is a class for optimizing the structure of activities code.
With this, we can kill the deep callbacks.
First, you should create an instance of Flow:
```
var flow=new malache.Flow;
```
#### add()
you should use this method to add a step like below:

```
flow.add(function()
{
    //...
});
```
this supports chain calls, so you can use it like this:
```
flow.add(function()
{
    //...
}).add(function()
{
    //...
});
```