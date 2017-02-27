# [Tutorial] Setting up by-pass command only to use in Nexus to reconnect to another place to purchase specific items.

## Language used:
- C#.

## Software used:
#### Microsoft Visual Studio Community:
- [x] **Windows**: download link [**here**](https://go.microsoft.com/fwlink/?LinkId=691978&clcid=0x409).

## Game Source used:
#### Realm of the Mad God 27.3.2 Server:
- [x] Download link [**here**](https://github.com/ossimc82/fabiano-swagger-of-doom).

***

# Setting up command to specific place.

### 1) Navigate on your server solution and go to "_wServer > realm > World.cs_";
### 2) At "_World.cs_" will be something like this:
> ...

> namespace wServer.realm
> {

>     public abstract class World : IDisposable
>     {

>         public const int TUT_ID = -1;
>         public const int NEXUS_ID = -2;
>         //public const int RAND_REALM = -3;
>         public const int NEXUS_LIMBO = -3;
>         public const int VAULT_ID = -5;
>         public const int TEST_ID = -6;
>         public const int GAUNTLET = -7;
>         public const int WC = -8;
>         public const int ARENA = -9;
>         public const int GHALL = -10;
>         public const int MARKET = -11;
>         public const int PETYARD_ID = -12;
>         public const int DAILY_QUEST_ID = -13;
>         public const int GUILD_ID = -14;
>         protected static readonly ILog Log = LogManager.GetLogger(typeof(World));
>         public string ExtraVar = "Default";
>         private int entityInc;
>         private RealmManager manager;
>         private bool canBeClosed;

> ...

### 4) Create new public variable called `ANOTHER_PLACE` with value "_-15_":
> ...

> namespace wServer.realm
> {

>     public abstract class World : IDisposable
>     {

>         public const int TUT_ID = -1;
>         public const int NEXUS_ID = -2;
>         //public const int RAND_REALM = -3;
>         public const int NEXUS_LIMBO = -3;
>         public const int VAULT_ID = -5;
>         public const int TEST_ID = -6;
>         public const int GAUNTLET = -7;
>         public const int WC = -8;
>         public const int ARENA = -9;
>         public const int GHALL = -10;
>         public const int MARKET = -11;
>         public const int PETYARD_ID = -12;
>         public const int DAILY_QUEST_ID = -13;
>         public const int GUILD_ID = -14;
>         public const int ANOTHER_PLACE = -15;
>         protected static readonly ILog Log = LogManager.GetLogger(typeof(World));
>         public string ExtraVar = "Default";
>         private int entityInc;
>         private RealmManager manager;
>         private bool canBeClosed;

> ...

### 5) Using your client follow this gif. Use different store tile, e.g. "_Store 10_":
![make a map](https://cloud.githubusercontent.com/assets/21364516/23375134/ffb5c1b6-fd05-11e6-8c8c-8522bbd7985c.gif)

### 6) Save map as "_AnotherPlace_", not necessary to put `*jm` extension of file format, your client will add it for you;
### 7) Navigate on your server solution and go to "_wServer > realm > worlds". Right click on folder "_worlds_" then click on "_Add_" then "_New Item..._". Rename new item as "_AnotherPlace.cs_";
### 8) At "_AnotherPlace.cs_", delete everything then add this:
> namespace wServer.realm.worlds
> {

>     public class AnotherPlace: World
>     {

>         public AnotherPlace()
>         {

>             Id = ANOTHER_PLACE;
>             Name = "Another Place";
>             ClientWorldName = "Another Place";
>             Background = 0;
>             AllowTeleport = false;
>             Dungeon = false;
>             Difficulty = 0;

>         }

>         protected override void Init()
>         {
>             LoadMap("wServer.realm.worlds.maps.AnotherPlace.jm", MapType.Json);
>         }

>     }

> }

### 9) At "_maps_" folder right click on it and select "_Add_" then "_Existing Item..._":
![importing exist](https://cloud.githubusercontent.com/assets/21364516/23375358/db1d4300-fd06-11e6-9091-29ba0d62cd6c.png)

### 10) Import your map called "AnotherPlace.jm", but make sure you selected this option to look your file:
![file type](https://cloud.githubusercontent.com/assets/21364516/23375785/633c582e-fd08-11e6-82d6-5beed4b33e5a.png)

### 11) After imported your file, find it at "_maps_" folder and select it. At `Properties` will be something like this:
![properties](https://cloud.githubusercontent.com/assets/21364516/23375944/fd7ac4a2-fd08-11e6-847f-e30c821e18f6.png)

### 12) At `Build Action` select `Embedded Resource`:
![build option](https://cloud.githubusercontent.com/assets/21364516/23376019/525e72fc-fd09-11e6-9d8f-765baa70697d.png)

### 13) Now, navigate on your server solution and go to "_wServer > realm > World.cs_";
### 14) At "_World.cs_" find this string "_public bool IsDungeon()_" and you will get something like this:
>        ...

>         public bool IsDungeon()
>         {
>             return !(this is Nexus) && !(this is GameWorld) && !(this is ClothBazaar) && !(this is Test) && !(this is GuildHall) && !(this is Tutorial) && !(this is DailyQuestRoom) && !IsLimbo;
>         }

>         ...

### 15) Add new exception to notify your server to do not remove your dungeon and make it permanently as Nexus or Cloth Bazaar;
>        ...

>         public bool IsDungeon()
>         {
>             return !(this is AnotherDungeon) && !(this is Nexus) && !(this is GameWorld) && !(this is ClothBazaar) && !(this is Test) && !(this is GuildHall) && !(this is Tutorial) && !(this is DailyQuestRoom) && !IsLimbo;
>         }

>         ...

### 16) Navigate on your server solution and go to "_wServer > realm > entities> merchant > MerchantLists.cs_";
### 17) At "_MerchantLists.cs_" find this string "_public static int[] store10List = {0xb41, 0xbab, 0xbad, 0xbac};_" and you get something like this:
>         ...

>         public static int[] store10List = {0xb41, 0xbab, 0xbad, 0xbac};
>         public static int[] store11List = {0xb41, 0xbab, 0xbad, 0xbac};
>         public static int[] store12List = {0xb41, 0xbab, 0xbad, 0xbac};
>         public static int[] store13List = {0xb41, 0xbab, 0xbad, 0xbac};
>         public static int[] store14List = {0xb41, 0xbab, 0xbad, 0xbac};
>         public static int[] store15List = {0xb41, 0xbab, 0xbad, 0xbac};
>         public static int[] store16List = {0xb41, 0xbab, 0xbad, 0xbac};
>         public static int[] store17List = {0xb41, 0xbab, 0xbad, 0xbac};
>         public static int[] store18List = {0xb41, 0xbab, 0xbad, 0xbac};
>         public static int[] store19List = {0xb41, 0xbab, 0xbad, 0xbac};

>         ...

### 18) In this case we are going to put "_Potion of Life_" for 100 realm gold:

>         ...


>         public static Dictionary<int, Tuple<int, CurrencyType>> prices = new Dictionary<int, Tuple<int, CurrencyType>>
>         {
>             {0xae9, new Tuple<int, CurrencyType>(100, CurrencyType.Gold)},
>             ...
>         }

>         public static int[] store10List = {0xae9};
>         public static int[] store11List = {0xb41, 0xbab, 0xbad, 0xbac};
>         public static int[] store12List = {0xb41, 0xbab, 0xbad, 0xbac};
>         public static int[] store13List = {0xb41, 0xbab, 0xbad, 0xbac};
>         public static int[] store14List = {0xb41, 0xbab, 0xbad, 0xbac};
>         public static int[] store15List = {0xb41, 0xbab, 0xbad, 0xbac};
>         public static int[] store16List = {0xb41, 0xbab, 0xbad, 0xbac};
>         public static int[] store17List = {0xb41, 0xbab, 0xbad, 0xbac};
>         public static int[] store18List = {0xb41, 0xbab, 0xbad, 0xbac};
>         public static int[] store19List = {0xb41, 0xbab, 0xbad, 0xbac};

>         ...

### 19) Navigate on your server solution and go to "_wServer > realm > commands> WorldCommand.cs_";
### 20) At "_WorldCommand.cs_" bellow scope of static class add this internal function:
> using wServer.realm.worlds;

> namespace wServer.realm.commands
> {

>     internal class AnotherPlaceCommand : Command
>     {

>         public AnotherPlaceCommand() : base("anotherplace") { }
>         protected override bool Process(Player player, RealmTime time, string[] args)
>         {
>             if ((player.Owner.Name == "Nexus") || (player.Owner is Nexus))
>             {
>                 player.Client.Reconnect(new ReconnectPacket
>                 {
>                     Host = "",
>                     Port = Program.Settings.GetValue<int>("port"),
>                     GameId = World.ANOTHER_PLACE,
>                     Name = "Another Place",
>                     Key = Empty<byte>.Array,
>                 });
>                 return true;
>             } else
>             {

>                 player.SendHelp("You are not in Nexus to use this command.");
>                 return true;
>             }
>         }
>     }

>     ...

**Credits:**
- _@Devwarlt_ ([GitHub](https://github.com/Devwarlt)) for tutorial;
- _@Fabian_ ([GitHub](https://github.com/ossimc82)) for Server source.