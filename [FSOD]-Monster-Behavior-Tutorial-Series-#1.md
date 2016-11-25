## Default structure of Behavior Db file

### Declaring libraries:
https://github.com/Devwarlt/COSD/blob/master/Import%20common%20libraries.cs

### Adding to logic folder as wServer.logic this partial class of BehaviorDb file:
```
namespace wServer.logic 
{ 
	partial class BehaviorDb 
	{ 
		private _ MyCustomBehaviorFile = () => Behav() 
			.Init("MyMonsterName");
	}
}
```