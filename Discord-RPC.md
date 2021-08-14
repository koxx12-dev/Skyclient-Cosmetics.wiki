Discord Rich Presence allows users to show what they are playing\
Skyclient Cosmetics allows users to edit Discord RPC in the config (/scc)\
SCC also has some cool "placeholders" that u can imput in any RPC text field to get certain values from Minecraft like
```
%player% - Gets your player name
%hand% - Gets your item in hand
%fps% - Gets your current fps
%tag% - Gets your SCC tag
%shorttag% - Gets your SCC short tag
%bits%

%bits%
```
                case "bits":
                    try {
                        txt.set(i,Sidebar.getBits());
                    } catch (Exception ignored) {}
                    break;
                case "time":
                    try {
                        txt.set(i,Sidebar.getSBTime());
                    } catch (Exception ignored) {}
                    break;
                case "date":
                    try {
                        txt.set(i,Sidebar.getSBDate());
                    } catch (Exception ignored) {}
                    break;
                case "loc":
                    try {
                        txt.set(i,Sidebar.getSBLoc());
                    } catch (Exception ignored) {}
                    break;
                case "server":
                    try {
                        txt.set(i,Sidebar.getServer());
                    } catch (Exception ignored) {}
                    break;
                case "objective":
                    try {
                        txt.set(i,Sidebar.getObjective());
                    } catch (Exception ignored) {}
                    break;
                case "purse":
                    try {
                        txt.set(i,Sidebar.getPurse());
                    } catch (Exception ignored) {}
                    break;

