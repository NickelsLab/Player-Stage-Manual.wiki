1 Introduction 4 1.1 ANoteonInstallingPlayer/Stage ................. 4 1.2 ANoteaboutTRYITOUTboxes ................. 5
2 The Basics 7 2.1 ImportantFileTypes ........................ 7 2.2 Interfaces,DriversandDevices ................... 8
3 Building a World 10
3.1 BuildinganEmptyWorld ...................... 10 3.1.1 Models ............................ 12 3.1.2 DescribingthePlayer/StageWindow. . . . . . . . . . . . 15 3.1.3 MakingaBasicWorldfile .................. 16
3.2 BuildingaRobot........................... 17 3.2.1 SensorsandDevices ..................... 18 3.2.2 AnExampleRobot...................... 21
3.3 BuildingOtherStuff ......................... 31
4 Writing a Configuration (.cfg) File 36 4.1 Device Addresses - key:host:robot:interface:index . . . . . . . . . 38 4.2 PuttingtheConfigurationFileTogether . . . . . . . . . . . . . . 39
5 Getting Your Simulation To Run Your Code 42
5.1 Typesofdrivers............................ 42
5.2 Connecting to the Server and Proxies With Your Code . . . . . . 45
5.2.1 SettingUpConnections: anExample. . . . . . . . . . . . 46
5.3 InteractingwithProxies ....................... 47 5.3.1 Position2dProxy ....................... 47 5.3.2 RangerProxy ......................... 49 5.3.3 BlobfinderProxy ....................... 50 5.3.4 GripperProxy......................... 51 5.3.5 SimulationProxy ....................... 52 5.3.6 GeneralUsefulCommands ................. 54
5.4 UsingProxies:ACaseStudy .................... 54 5.4.1 TheControlArchitecture .................. 55 5.4.2 BeginningtheCode ..................... 55 5.4.3 Wander ............................ 56 5.4.4 ObstacleAvoidance ..................... 58
2
DRAFT
5.4.5 MoveToItem......................... 59
5.4.6 CollectItem.......................... 61 5.5 SimulatingMultipleRobots ..................... 64
6 Useful Links 67
A Code Examples 69 A.1 GeneralStageModelofBigbob................... 69 A.2 Worldfile, Containing Robot and Items in World . . . . . . . . . 71 A.3 ConfigurationfileforBigbobWorld................. 73 A.4 Controlling Code for Bigbob Robot Simulation . . . . . . . . . . 73
￼B Change Log
82