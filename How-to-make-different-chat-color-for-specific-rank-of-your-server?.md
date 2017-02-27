# [Tutorial] Setting up different chat color.

## Language used:
- C# (for server settings);
- Actionscript 3.0 (for client settings).

## Software used:
#### Intellij IDEA Ultimate:
- [x] **macOS**: download link [**here**](https://www.jetbrains.com/idea/download/download-thanks.html?platform=mac);
- [x] **Windows**: download link [**here**](https://www.jetbrains.com/idea/download/download-thanks.html?platform=windows);
- [x] **Linux**: download link [**here**](https://www.jetbrains.com/idea/download/download-thanks.html?platform=linux);
- [x] **Adobe Flex SDK 4.6.0**, download [**_requered_**](http://download.macromedia.com/pub/flex/sdk/flex_sdk_4.6.zip).

#### Microsoft Visual Studio Community:
- [x] **Windows**: download link [**here**](https://go.microsoft.com/fwlink/?LinkId=691978&clcid=0x409).

## Game Source used:
#### Realm of the Mad God 27.7 client:
- [x] Download link [**here**](https://github.com/cp-nilly/rotmg-deca-27.7).

#### Realm of the Mad God 27.3.2 Server:
- [x] Download link [**here**](https://github.com/ossimc82/fabiano-swagger-of-doom).


***


# How to setup client?
### Check tutorial [here](https://github.com/Devwarlt/COSD/wiki/How-to-setup-RotMG-27.7-client-to-FSOD-source%3F#how-to-setup-client).

# How to setup server with client packetID?
### Check tutorial [here](https://github.com/Devwarlt/COSD/wiki/How-to-setup-RotMG-27.7-client-to-FSOD-source%3F#how-to-setup-server-with-client-packetid).

# Setting up the server to send specific variables according to the user rank.
### 1) Navigate on your server solution and go to "_wServer > realm > ChatManager.cs_";
### 2) At "_ChatManager.cs_" will look like this:
>         ...

>         public void Say(Player src, string text)
>         {

>             src.Owner.BroadcastPacketSync(new TextPacket()
>             {

>                 Name = (src.Client.Account.Rank >= 2 ? "@" : src.Client.Account.Rank >= 1 ? "#" : "") + src.Name,
>                 ObjectId = src.Id,
>                 Stars = src.Stars,
>                 BubbleTime = 10,
>                 Recipient = "",
>                 Text = text.ToSafeText(),
>                 CleanText = text.ToSafeText()
>             }, p => !p.Ignored.Contains(src.AccountId));
>             log.InfoFormat("[{0}({1})] <{2}> {3}", src.Owner.Name, src.Owner.Id, src.Name, text);
>             src.Owner.ChatReceived(text);

>         }

>         ...

### 3) Write this function above `Say` function:
>         ...

>         private string SendVar(int PlayerRank)
>         {

>             switch (PlayerRank)
>             {

>                 case 1:
>                     return "#";
>                 case 2:
>                     return "@";
>                 default:
>                     return "";

>             }

>         }

>         public void Say(Player src, string text)
>         {

>             src.Owner.BroadcastPacketSync(new TextPacket()
>             {

>                 Name = (src.Client.Account.Rank >= 2 ? "@" : src.Client.Account.Rank >= 1 ? "#" : "") + src.Name,
>                 ObjectId = src.Id,
>                 Stars = src.Stars,
>                 BubbleTime = 10,
>                 Recipient = "",
>                 Text = text.ToSafeText(),
>                 CleanText = text.ToSafeText()
>             }, p => !p.Ignored.Contains(src.AccountId));
>             log.InfoFormat("[{0}({1})] <{2}> {3}", src.Owner.Name, src.Owner.Id, src.Name, text);
>             src.Owner.ChatReceived(text);

>         }

>         ...

### 4) Adapt the function `Say` to this one:
>         ...

>         private string SendVar(int PlayerRank)
>         {

>             switch (PlayerRank)
>             {

>                 case 1:
>                     return "#";
>                 case 2:
>                     return "@";
>                 default:
>                     return "";

>             }

>         }

>         public void Say(Player src, string text)
>         {

>             src.Owner.BroadcastPacketSync(new TextPacket()
>             {

>                 Name = (SendVar(src.Client.Account.Rank)) + src.Name,
>                 ObjectId = src.Id,
>                 Stars = src.Stars,
>                 BubbleTime = 10,
>                 Recipient = "",
>                 Text = text.ToSafeText(),
>                 CleanText = text.ToSafeText()
>             }, p => !p.Ignored.Contains(src.AccountId));
>             log.InfoFormat("[{0}({1})] <{2}> {3}", src.Owner.Name, src.Owner.Id, src.Name, text);
>             src.Owner.ChatReceived(text);

>         }

>         ...

### 5) Adapt function `SendVar` for new rank variable for `ChatManager`. In this case we are going to set variable "_%_" for rank 3:
>         ...

>         private string SendVar(int PlayerRank)
>         {

>             switch (PlayerRank)
>             {

>                 case 1:
>                     return "#";
>                 case 2:
>                     return "@";
>                 case 3:
>                     return "%";
>                 default:
>                     return "";

>             }

>         }

>         public void Say(Player src, string text)
>         {

>             src.Owner.BroadcastPacketSync(new TextPacket()
>             {

>                 Name = (SendVar(src.Client.Account.Rank)) + src.Name,
>                 ObjectId = src.Id,
>                 Stars = src.Stars,
>                 BubbleTime = 10,
>                 Recipient = "",
>                 Text = text.ToSafeText(),
>                 CleanText = text.ToSafeText()
>             }, p => !p.Ignored.Contains(src.AccountId));
>             log.InfoFormat("[{0}({1})] <{2}> {3}", src.Owner.Name, src.Owner.Id, src.Name, text);
>             src.Owner.ChatReceived(text);

>         }

>         ...

# Setting up the client to read specific variables according to the user rank sent by server.
### 1) Open your `Intellij IDEA Ultimate` then at tree structure on left corner of your window (if project tree is not opened use hotkey `ALT+1`), open this file "_rotmg-deca-27.7 > src > kabam > rotmg > chat > view > ChatListItemFactory.as_";
### 2) At "_ChatListItemFactory.as_" go to line 148 and it will look like this:
>         ...

>         private function processName():String
>         {

>             var _local1:String = ((((this.message.isWhisper) && (!(this.message.isToMe))))
>                     ? this.message.recipient
>                     : this.message.name);
>             if ((((_local1.charAt(0) == "#")) || ((_local1.charAt(0) == "@"))))
>             {

>                 _local1 = _local1.substr(1);

>             }

>             return ((("<" + _local1) + ">"));

>         }

>        ...

### 3) Change function `processName` to this one:
>         ...

>         private function processName():String
>         {

>             var _local1:String = ((((this.message.isWhisper) && (!(this.message.isToMe))))
>                     ? this.message.recipient
>                     : this.message.name);
>             if ((((_local1.charAt(0) == "#")) || ((_local1.charAt(0) == "@")) || ((_local1.charAt(0) == "%"))))
>             {

>                 _local1 = _local1.substr(1);

>             }

>             return ((("<" + _local1) + ">"));

>         }

>        ...

### 4) Navigate again into "_ChatListItemFactory.as_" file and find this string "_private function getNameColor():uint_" then you will get something like this:
>         ...

>         private function getNameColor():uint
>         {
>             if (this.message.name.charAt(0) == "#")
>             {
>                 return (0xFFA800);
>             }
>             if (this.message.name.charAt(0) == "@")
>             {
>                 return (0xFFFF00);
>             }
>             if (this.message.recipient == GUILD)
>             {
>                 return (10944349);
>             }
>             if (this.message.recipient != "")
>             {
>                 return (61695);
>             }
>             return (0xFF00);
>         }

>         ...

### 5) Change function `getNameColor` to this one:
>         ...

>         private function getNameColor():uint
>         {
>             var _HEXCOLOR = 0xFF6347;
>             if (this.message.name.charAt(0) == "%")
>             {
>                 return (_HEXCOLOR);
>             }
>             if (this.message.name.charAt(0) == "#")
>             {
>                 return (0xFFA800);
>             }
>             if (this.message.name.charAt(0) == "@")
>             {
>                 return (0xFFFF00);
>             }
>             if (this.message.recipient == GUILD)
>             {
>                 return (10944349);
>             }
>             if (this.message.recipient != "")
>             {
>                 return (61695);
>             }
>             return (0xFF00);
>         }

>         ...

### 6) At variable `_HEXCOLOR` you can change it to whatever HEX color type, e.g. _Tomato_ color use type _0xFF6347_. For more colors check this useful link [**here**](http://www.flextool.com.br/tabela_cores.html). Function `getNameColor` only change color of name at chat, but if you want to change color of text follow this step, bellow function `getNameColor` will be function called `getTextColor` and it will look like this:
>         ...

>         private function getTextColor():uint
>         {
>             var _local1:String = this.message.name;
>             if (_local1 == SERVER)
>             {
>                 return (0xFFFF00);
>             }
>             if (_local1 == CLIENT)
>             {
>                 return (0xFF);
>             }
>             if (_local1 == HELP)
>             {
>                 return (16734981);
>             }
>             if (_local1 == ERROR)
>             {
>                 return (0xFF0000);
>             }
>             if (_local1.charAt(0) == "@")
>             {
>                 return (0xFFFF00);
>             }
>             if (this.message.recipient == GUILD)
>             {
>                 return (10944349);
>             }
>             if (this.message.recipient != "")
>             {
>                 return (61695);
>             }
>             return (0xFFFFFF);
>         }

>         ...

### 7) Change function `getTextColor` to this one:
>         ...

>         private function getTextColor():uint
>         {
>             var _local1:String = this.message.name;
>             var _HEXCOLOR = 0xFF6347;
>             if (_local1.charAt(0) == "%")
>             {
>                 return (_HEXCOLOR);
>             }
>             if (_local1 == SERVER)
>             {
>                 return (0xFFFF00);
>             }
>             if (_local1 == CLIENT)
>             {
>                 return (0xFF);
>             }
>             if (_local1 == HELP)
>             {
>                 return (16734981);
>             }
>             if (_local1 == ERROR)
>             {
>                 return (0xFF0000);
>             }
>             if (_local1.charAt(0) == "@")
>             {
>                 return (0xFFFF00);
>             }
>             if (this.message.recipient == GUILD)
>             {
>                 return (10944349);
>             }
>             if (this.message.recipient != "")
>             {
>                 return (61695);
>             }
>             return (0xFFFFFF);
>         }

>         ...

### 8) At variable `_HEXCOLOR` you can change it to whatever HEX color type, e.g. _Tomato_ color use type _0xFF6347_. For more colors check this useful link [**here**](http://www.flextool.com.br/tabela_cores.html).


**Credits:**
- _@Devwarlt_ ([GitHub](https://github.com/Devwarlt)) for tutorial;
- _@Nilly_ ([GitHub](https://github.com/cp-nilly)) for AS3 Client source;
- _@Fabian_ ([GitHub](https://github.com/ossimc82)) for Server source.