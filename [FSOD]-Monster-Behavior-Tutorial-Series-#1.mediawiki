## Default structure of Behavior Db file
Declaring libraries:

**using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using wServer.logic.behaviors;
using System.Threading.Tasks;
using wServer.logic.transitions;
using wServer.logic.loot;**

Adding to logic folder as wServer.logic this partial class of BehaviorDb file:
**namespace wServer.logic
{
    partial class BehaviorDb
    {
        private _ MyCustomBehaviorFile = () => Behav()
            
            .Init("MyMonsterName");
    }
}**