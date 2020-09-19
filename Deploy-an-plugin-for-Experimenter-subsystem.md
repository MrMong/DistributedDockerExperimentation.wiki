### Naming of plugin class

The class, which is loaded and called by Experimenter subsystem as plugin, must be have the prefix "ExecutorPlugin". This is necessary to find and match available plugins in the program directory Experimenter. 

For example:\
Is your experiment software called as "MyProgram", so it is recommended your plugin class has a name like "ExecutorPluginMyProgram".

### Include the plugin api

To deploy a plugin for Experimenter subsystem, the plugin api must be include in your C#-project. For this purpose the compiled libraries

&nbsp;&nbsp;&nbsp;&nbsp;`DataModel.dll`\
&nbsp;&nbsp;&nbsp;&nbsp;`Experimenter.ExecutorPlugin.dll`

must be include in a C# project file as follows:
```
<ItemGroup>
  <Reference Include="DistributedExperimentation.DataModel">
    <HintPath>./Experimenter.PluginAPI/DataModel.dll</HintPath>
  </Reference>
  <Reference Include="DistributedExperimentation.Experimenter.ExecutorPlugin">
    <HintPath>./Experimenter.PluginAPI/Experimenter.ExecutorPlugin.dll</HintPath>
  </Reference>
</ItemGroup>
```
After that, using directives must be include in your plugin class:
```csharp
using DistributedExperimentation.DataModel;
using DistributedExperimentation.Experimenter.ExecutorPlugin
```

The following example shows a minimal plugin class:
```csharp
using System;
using DistributedExperimentation.DataModel;
using DistributedExperimentation.Experimenter.ExecutorPlugin;

namespace MyProgram.Plugin
{
  public class ExecutorPluginMyProgram: IExecutorPlugin
  {
    public void execute(IExperimentSeries eSeries)
    {
    }
  }
}
```

Now you can start to develop your individual application logic for the interaction to your experiment software.

### Program to the plugin api

The plugin api require to implement at least following method:

&nbsp;&nbsp;&nbsp;&nbsp;`public void execute(IExperimentSeries eSeries)`

