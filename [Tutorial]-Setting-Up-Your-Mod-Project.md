## For Developers : Setting Up Your CS Project for Development


---
#### Part 1: General Setup

1. Download [Visual Studio 2022](https://visualstudio.microsoft.com/vs/). You may use another version of VS. However, it must support `.NET 6` as a platform/SDK target and there is no guarantee that the project will function as expected, although there should be little issue. 

2. Download the following\
 -- [Refs.zip](https://github.com/MapleWheels/ModdingToolkit/releases): This contains all references used in the project. Choose the one from the latest release.\
 -- [VSProjectSkeleton](https://github.com/MapleWheels/ModdingToolkit/releases/tag/VSProjectSkeleton_1.0): This contains the skeleton project that we will be using as the basis for this tutorial. Most things that need to setup have already been done.

3. Extract the VS Project Skeleton to a folder that you are working out of.\
 -- IMPORTANT: This folder should NOT be in your Barotrauma/Luatrama local mods folder!

4. Copy the contents of the Refs.zip to the `/Refs` folder in the VS Skeleton Project.

5. Rename the Skeleton Project folder to the name of your mod.

6. Open up the Solution file (`.sln`) from the Skeleton Project in Visual Studio. Just verify that there are not errors related to "Unable to find Reference", this means that all assemblies in `/Refs` have be found successfully.

---
#### Part 2: Setting up a debug build of LuaCsForBarotrauma

This will give us a debug build of LuaCsForBarotrauma. A debug build gives us access to many tools as well as the `DEBUG` symbol for writing test/print code that will not be run in the release version.

1. Clone the [LuaCsForBarotrauma](https://github.com/evilfactory/LuaCsForBarotrauma) repository to your local drive.

2. LuaCs uses a fork of the Moonsharp Interpreter and you need to download it separately into the library folder it uses, as described below:\
-- Clone the LuaCS [Moonsharp](https://github.com/evilfactory/moonsharp/tree/2a70d427796379c48231ccefb5b883784ef75628) fork.\
-- In the *LuaCsForBarotrauma* Project folder you cloned, navigate to the `/Libraries/moonsharp` folder.\
-- Copy in the contents from the `Moonsharp` form you just cloned earlier.

3. Open up the LuaCs Solution in your IDE based on your Operating System, one of;\
-- `WindowsSolution.sln`\
-- `MacSolution.sln`\
-- `LinuxSolution.sln`\
-- NOTE: This tutorial assumes that you are using the `WindowsSolution.sln`. For other platforms, the naming of files may be slightly different.

4. In the Project Settings for `WindowsClient` and `WindowsServer`, you want to change the `Platform Target` from `Any CPU` to `x64`. This is necessary for OpenAL code to build successfully.

5. Build the whole Solution (`Build -> Build Solution`). This will create the necessary dependencies from libraries and make sure that there are no errors at this point.

6. For both the `WindowsClient` and `WindowsServer` projects, set their output/build type to `DEBUG` (should be in a drop-down menu at the top next to a green play button). 

7. Right-click on each of them and hit `Build Project`. This will create a debug build for us to use.\
-- This debug build will now exist in `./Barotrauma/bin/DebugXXX/net6.0/` where `XXX` is your Solution choice. IE. `./Barotrauma/bin/DebugWindows/net6.0`.

8. Navigate into this folder and then into `/LocalMods`.\
 -- CREATE a folder with the name of your mod.\
 -- COPY the path to this directory (with your mod) and save it in a sticky note or .txt file. We will be using it shortly.

---
#### Part 3: Setting up MSBuild to Copy Files into Local Mods.

1. In the Visual Studio solution, rename the Solution in the `Solution Explorer` view to the name of your mod.

2. Double-click on the `ClientProject(.csproj) file`, this should bring up the XML view of the project file.

3. Locate the lines `ModDeployDir` and `RunMode`, IE:
    ```msbuild
    <PropertyGroup>
        <!-- IMPORTANT: Should point to <Barotrauma_Install>\LocalMods\<MyModName>\ -->
        <!-- IMPORTANT: ModDeplyDir Path must end with '\' -->
        <ModDeployDir>..\LUATRAMA_DEBUG_LOCALMODS_MYMODDIR\</ModDeployDir>
        <!-- RunMode = 'Standard' | 'Forced' -->
        <RunMode>Standard</RunMode>
        <AssemblyName>$(SolutionName).plugin</AssemblyName>
        <RootNamespace>$(SolutionName.Replace(" ", "_"))</RootNamespace>
        <PlatformTarget>x64</PlatformTarget>
        <GenerateDocumentationFile>False</GenerateDocumentationFile>
    </PropertyGroup>
    ```
4. Change `ModDeployDir`'s value to path to your mod's folder in the `/LocalMods` folder for LuaCsForBarotrauma. This was the line that we copied in `Part 2, Step 8`.

5. Change the `RunMode` value based on when you want the Client plugin to run (Standard = Only if Mod Enabled, Forced = Always).

6. Repeat Steps 2-5 for your `ServerProject(.csproj) file`.

7. If you do not want either the `Client` plugin or the `Server` plugin (IE. Client-side or Server-side ONLY mod), then change the `<Target Name="CopyFiles">` MSBuild task (bottom of file) from it's original to the below instead:
   ```msbuild
    <Target Name="CopyFiles" AfterTargets="Build" />
   
   ```

---
#### Final Part 4: Adding Launch Configurations for Debug-Mode Barotrauma Client and Server to the IDE.

This part makes life very easy. It'll let you start the Debug Client and the Debug Dedicated Server from your IDE and the Debug build of Baro has a fast-join-lobby button for the Localhost. 
- Use the file path location you copied earlier.
- **IMPORTANT**: You need to point this to your `Barotrauma.dll` (NOT the EXE!) for the client and `DedicatedServer.dll` for the server. Using the .dll will give you much more debugging capabilities since the assembly will be run under `dotnet watch` automatically. 

- For [Jetbrains Rider IDE](https://www.jetbrains.com/help/rider/Run_Debug_Configuration.html#envvars-progargs) (what I use).
- For [Visual Studio 2022](https://learn.microsoft.com/en-us/visualstudio/debugger/project-settings-for-csharp-debug-configurations-dotnetcore?view=vs-2022#launch-profile-net-core-net-5) IDE.