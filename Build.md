사용 환경을 Unix 계열 OS에서 사용한다고 가정하고, Mono가 아닌 dotnet으로 실행하는 것을 가정.

# 사전 준비
* .NET 6.0

설치는 이 [링크](https://dotnet.microsoft.com/ko-kr/download/dotnet/6.0)에서 가능하다.

* libgdiplus

```console
apt-get update && apt-get install -y apt-utils libgdiplus libc6-dev
```

# 빌드
## prebuild
```console
foo@bar:opensim$ ./runprebuild.sh
Prebuild v2.1.0w
Copyright (c) 2004-2010
Matthew Holmes (matthew@wildfiregames.com),
Dan Moorehead (dan05a@gmail.com),
David Hudson (jendave@yahoo.com),
Rob Loach (http://www.robloach.net),
C.J. Adams-Collier (cjac@colliertech.org),
John Hurliman (john.hurliman@intel.com),
WhiteCore build 2015 (greythane@gmail.com),
OpenSimulator build 2017 Ubit Umarov,

See 'prebuild /usage' for help

[!] Match path does not exist: Resources
[!] Match in project OpenSim.Data.MySQL returned no files: Resources/*.sql
[!] Match in project OpenSim.Data.MySQL returned no files: Resources/*.addin.xml
[!] Match in project OpenSim.Data.PGSQL returned no files: Resources/*.addin.xml
[!] Match in project OpenSim.Data.SQLite returned no files: Resources/*.addin.xml
[!] Match path does not exist: Resources
[!] Match path does not exist: Resources
[!] Match path does not exist: Resources
[!] Match path does not exist: Resources
[!] Match path does not exist: Resources
[!] Match path does not exist: Resources
[!] Match path does not exist: Resources
[!] Match path does not exist: Resources
Creating Visual Studio Version 17 solution and project files
...Creating project: OpenSim
...Creating project: OpenSim.Addons.Groups
...Creating project: OpenSim.Addons.OfflineIM
...Creating project: OpenSim.ApplicationPlugins.LoadRegions
...Creating project: OpenSim.ApplicationPlugins.RegionModulesController
...Creating project: OpenSim.ApplicationPlugins.RemoteController
...Creating project: OpenSim.Capabilities
...Creating project: OpenSim.Capabilities.Handlers
...Creating project: OpenSim.ConsoleClient
...Creating project: OpenSim.Data
...Creating project: OpenSim.Data.MySQL
...Creating project: OpenSim.Data.Null
...Creating project: OpenSim.Data.PGSQL
...Creating project: OpenSim.Data.SQLite
...Creating project: OpenSim.Framework
...Creating project: OpenSim.Framework.AssetLoader.Filesystem
...Creating project: OpenSim.Framework.Console
...Creating project: OpenSim.Framework.Monitoring
...Creating project: OpenSim.Framework.Serialization
...Creating project: OpenSim.Framework.Servers
...Creating project: OpenSim.Framework.Servers.HttpServer
...Creating project: OpenSim.Region.ClientStack.LindenCaps
...Creating project: OpenSim.Region.ClientStack.LindenUDP
...Creating project: OpenSim.Region.CoreModules
...Creating project: OpenSim.Region.Framework
...Creating project: OpenSim.Region.OptionalModules
...Creating project: OpenSim.Region.PhysicsModule.BasicPhysics
...Creating project: OpenSim.Region.PhysicsModule.BulletS
...Creating project: OpenSim.Region.PhysicsModule.Meshing
...Creating project: OpenSim.Region.PhysicsModule.POS
...Creating project: OpenSim.Region.PhysicsModule.ubOde
...Creating project: OpenSim.Region.PhysicsModule.ubOdeMeshing
...Creating project: OpenSim.Region.PhysicsModules.ConvexDecompositionDotNet
...Creating project: OpenSim.Region.PhysicsModules.SharedBase
...Creating project: OpenSim.Region.ScriptEngine.Shared
...Creating project: OpenSim.Region.ScriptEngine.Shared.Api
...Creating project: OpenSim.Region.ScriptEngine.Shared.Api.Runtime
...Creating project: OpenSim.Region.ScriptEngine.YEngine
...Creating project: OpenSim.Server.Base
...Creating project: OpenSim.Server.Handlers
...Creating project: OpenSim.Services.AssetService
...Creating project: OpenSim.Services.AuthenticationService
...Creating project: OpenSim.Services.AuthorizationService
...Creating project: OpenSim.Services.AvatarService
...Creating project: OpenSim.Services.Base
...Creating project: OpenSim.Services.Connectors
...Creating project: OpenSim.Services.EstateService
...Creating project: OpenSim.Services.FreeswitchService
...Creating project: OpenSim.Services.FriendsService
...Creating project: OpenSim.Services.FSAssetService
...Creating project: OpenSim.Services.GridService
...Creating project: OpenSim.Services.HypergridService
...Creating project: OpenSim.Services.Interfaces
...Creating project: OpenSim.Services.InventoryService
...Creating project: OpenSim.Services.LLLoginService
...Creating project: OpenSim.Services.MapImageService
...Creating project: OpenSim.Services.MuteListService
...Creating project: OpenSim.Services.PresenceService
...Creating project: OpenSim.Services.SimulationService
...Creating project: OpenSim.Services.UserAccountService
...Creating project: OpenSim.Services.UserProfilesService
...Creating project: OpenSim.Tools.Configger
...Creating project: pCampBot
...Creating project: Robust
...Creating project: SmartThreadPool
```

## compile
```console
foo@bar:opensim$ ./compile.sh
MSBuild version 17.3.2+561848881 for .NET
  복원할 프로젝트를 확인하는 중...
  복원할 모든 프로젝트가 최신 상태입니다.
  SmartThreadPool -> /opt/opensim/bin/SmartThreadPool.dll
  OpenSim.Framework -> /opt/opensim/bin/OpenSim.Framework.dll
  OpenSim.Data -> /opt/opensim/bin/OpenSim.Data.dll
  OpenSim.Framework.Monitoring -> /opt/opensim/bin/OpenSim.Framework.Monitoring.dll
  OpenSim.Tools.Configger -> /opt/opensim/bin/OpenSim.Tools.Configger.dll
  OpenSim.Region.PhysicsModules.ConvexDecompositionDotNet -> /opt/opensim/bin/OpenSim.Region.PhysicsModules.ConvexDecompositionDotNet.dll
  OpenSim.Framework.Servers.HttpServer -> /opt/opensim/bin/OpenSim.Framework.Servers.HttpServer.dll
  OpenSim.Framework.Console -> /opt/opensim/bin/OpenSim.Framework.Console.dll
  OpenSim.Framework.AssetLoader.Filesystem -> /opt/opensim/bin/OpenSim.Framework.AssetLoader.Filesystem.dll
  OpenSim.Services.Interfaces -> /opt/opensim/bin/OpenSim.Services.Interfaces.dll
  OpenSim.Framework.Servers -> /opt/opensim/bin/OpenSim.Framework.Servers.dll
  OpenSim.Services.Base -> /opt/opensim/bin/OpenSim.Services.Base.dll
  pCampBot -> /opt/opensim/bin/pCampBot.dll
  OpenSim.Framework.Serialization -> /opt/opensim/bin/OpenSim.Framework.Serialization.dll
  OpenSim.Server.Base -> /opt/opensim/bin/OpenSim.Server.Base.dll
  OpenSim.Capabilities -> /opt/opensim/bin/OpenSim.Capabilities.dll
  OpenSim.Services.MuteListService -> /opt/opensim/bin/OpenSim.Services.MuteListService.dll
  OpenSim.Region.PhysicsModules.SharedBase -> /opt/opensim/bin/OpenSim.Region.PhysicsModules.SharedBase.dll
  OpenSim.Services.EstateService -> /opt/opensim/bin/OpenSim.Services.EstateService.dll
  OpenSim.Services.UserAccountService -> /opt/opensim/bin/OpenSim.Services.UserAccountService.dll
  OpenSim.Services.FriendsService -> /opt/opensim/bin/OpenSim.Services.FriendsService.dll
  OpenSim.Services.MapImageService -> /opt/opensim/bin/OpenSim.Services.MapImageService.dll
  OpenSim.ConsoleClient -> /opt/opensim/bin/OpenSim.ConsoleClient.dll
  OpenSim.Server.Handlers -> /opt/opensim/bin/OpenSim.Server.Handlers.dll
  OpenSim.Capabilities.Handlers -> /opt/opensim/bin/OpenSim.Capabilities.Handlers.dll
  Robust -> /opt/opensim/bin/Robust.dll
  OpenSim.Region.Framework -> /opt/opensim/bin/OpenSim.Region.Framework.dll
  OpenSim.Services.SimulationService -> /opt/opensim/bin/OpenSim.Services.SimulationService.dll
  OpenSim.Region.PhysicsModule.POS -> /opt/opensim/bin/OpenSim.Region.PhysicsModule.POS.dll
  OpenSim.Data.Null -> /opt/opensim/bin/OpenSim.Data.Null.dll
  OpenSim.Services.Connectors -> /opt/opensim/bin/OpenSim.Services.Connectors.dll
  OpenSim.Region.PhysicsModule.Meshing -> /opt/opensim/bin/OpenSim.Region.PhysicsModule.Meshing.dll
  OpenSim.Data.MySQL -> /opt/opensim/bin/OpenSim.Data.MySQL.dll
  OpenSim.Region.PhysicsModule.ubOde -> /opt/opensim/bin/OpenSim.Region.PhysicsModule.ubOde.dll
  OpenSim.Data.PGSQL -> /opt/opensim/bin/OpenSim.Data.PGSQL.dll
  OpenSim.Data.SQLite -> /opt/opensim/bin/OpenSim.Data.SQLite.dll
  OpenSim.Region.PhysicsModule.BasicPhysics -> /opt/opensim/bin/OpenSim.Region.PhysicsModule.BasicPhysics.dll
  OpenSim.Region.ClientStack.LindenCaps -> /opt/opensim/bin/OpenSim.Region.ClientStack.LindenCaps.dll
  OpenSim.Region.PhysicsModule.ubOdeMeshing -> /opt/opensim/bin/OpenSim.Region.PhysicsModule.ubOdeMeshing.dll
  OpenSim.Services.FreeswitchService -> /opt/opensim/bin/OpenSim.Services.FreeswitchService.dll
  OpenSim.Addons.Groups -> /opt/opensim/bin/OpenSim.Addons.Groups.dll
  OpenSim.Services.FSAssetService -> /opt/opensim/bin/OpenSim.Services.FSAssetService.dll
  OpenSim.Services.UserProfilesService -> /opt/opensim/bin/OpenSim.Services.UserProfilesService.dll
  OpenSim.Services.LLLoginService -> /opt/opensim/bin/OpenSim.Services.LLLoginService.dll
  OpenSim.Services.InventoryService -> /opt/opensim/bin/OpenSim.Services.InventoryService.dll
  OpenSim.Services.AuthenticationService -> /opt/opensim/bin/OpenSim.Services.AuthenticationService.dll
  OpenSim.Services.PresenceService -> /opt/opensim/bin/OpenSim.Services.PresenceService.dll
  OpenSim.Services.AuthorizationService -> /opt/opensim/bin/OpenSim.Services.AuthorizationService.dll
  OpenSim.Services.AssetService -> /opt/opensim/bin/OpenSim.Services.AssetService.dll
  OpenSim.Services.AvatarService -> /opt/opensim/bin/OpenSim.Services.AvatarService.dll
  OpenSim.Region.ClientStack.LindenUDP -> /opt/opensim/bin/OpenSim.Region.ClientStack.LindenUDP.dll
  OpenSim.Addons.OfflineIM -> /opt/opensim/bin/OpenSim.Addons.OfflineIM.dll
  OpenSim.Services.GridService -> /opt/opensim/bin/OpenSim.Services.GridService.dll
  OpenSim.Region.PhysicsModule.BulletS -> /opt/opensim/bin/OpenSim.Region.PhysicsModule.BulletS.dll
  OpenSim.Services.HypergridService -> /opt/opensim/bin/OpenSim.Services.HypergridService.dll
  OpenSim.Region.CoreModules -> /opt/opensim/bin/OpenSim.Region.CoreModules.dll
  OpenSim -> /opt/opensim/bin/OpenSim.dll
  OpenSim.ApplicationPlugins.LoadRegions -> /opt/opensim/bin/OpenSim.ApplicationPlugins.LoadRegions.dll
  OpenSim.Region.OptionalModules -> /opt/opensim/bin/OpenSim.Region.OptionalModules.dll
  OpenSim.ApplicationPlugins.RegionModulesController -> /opt/opensim/bin/OpenSim.ApplicationPlugins.RegionModulesController.dll
  OpenSim.ApplicationPlugins.RemoteController -> /opt/opensim/bin/OpenSim.ApplicationPlugins.RemoteController.dll
  OpenSim.Region.ScriptEngine.Shared -> /opt/opensim/bin/OpenSim.Region.ScriptEngine.Shared.dll
  OpenSim.Region.ScriptEngine.Shared.Api.Runtime -> /opt/opensim/bin/OpenSim.Region.ScriptEngine.Shared.Api.Runtime.dll
  OpenSim.Region.ScriptEngine.Shared.Api -> /opt/opensim/bin/OpenSim.Region.ScriptEngine.Shared.Api.dll
  OpenSim.Region.ScriptEngine.YEngine -> /opt/opensim/bin/OpenSim.Region.ScriptEngine.YEngine.dll

빌드했습니다.
    경고 0개
    오류 0개

경과 시간: 00:00:10.93
```

# 머니모듈

```console
foo@bar:opensim$ git clone https://github.com/heuguchon/opensim.currency
foo@bar:opensim$ cd opensim.currency
foo@bar:opensim.currency$ ./runprebuild.dotnet.sh
foo@bar:opensim.currency$ ./build.dotnet.sh
```

