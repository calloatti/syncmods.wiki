`<Project Sdk="Microsoft.NET.Sdk">`

  `<PropertyGroup>`
    `<TargetFramework>netstandard2.1</TargetFramework>`
    `<AssemblyName>storagetweaks</AssemblyName>`
    `<RootNamespace>Calloatti.StorageTweaks</RootNamespace>`
    `<Platforms>AnyCPU</Platforms>`
    `<AppendTargetFrameworkToOutputPath>false</AppendTargetFrameworkToOutputPath>`
    
    `<TimberbornPath>C:\Program Files (x86)\Steam\steamapps\common\Timberborn\Timberborn_Data\Managed</TimberbornPath>`
  `</PropertyGroup>`

`  <ItemGroup>`
    `<Reference Include="$(TimberbornPath)\*.dll" Exclude="$(TimberbornPath)\System.*.dll;$(TimberbornPath)\mscorlib.dll;$(TimberbornPath)\netstandard.dll;$(TimberbornPath)\Microsoft.*.dll">`
      `<Private>False</Private>`
    `</Reference>`
  `</ItemGroup>`
  
`<ItemGroup>`
    `<Reference Include="System.Collections.Immutable">`
      `<HintPath>$(TimberbornPath)\System.Collections.Immutable.dll</HintPath>`
      `<Private>False</Private>`
    `</Reference>`
    `<Reference Include="System.Runtime.CompilerServices.Unsafe">`
      `<HintPath>$(TimberbornPath)\System.Runtime.CompilerServices.Unsafe.dll</HintPath>`
      `<Private>False</Private>`
    `</Reference>`
    `<Reference Include="System.Memory">`
      `<HintPath>$(TimberbornPath)\System.Memory.dll</HintPath>`
      `<Private>False</Private>`
    `</Reference>`
    `<Reference Include="Newtonsoft.Json">`
      `<HintPath>$(TimberbornPath)\Newtonsoft.Json.dll</HintPath>`
      `<Private>False</Private>`
    `</Reference>`
    `<Reference Include="Unity.Mathematics">`
      `<HintPath>$(TimberbornPath)\Unity.Mathematics.dll</HintPath>`
      `<Private>False</Private>`
    `</Reference>`
  `</ItemGroup>`
  
    `<ItemGroup>`
    `<Reference Include="0Harmony">`
      `<HintPath>C:\Program Files (x86)\Steam\steamapps\workshop\content\1062090\3284904751\0Harmony.dll</HintPath>`
      `<Private>False</Private>`
    `</Reference>`
  `</ItemGroup>`

  `<ItemGroup>`
    `<None Update="Localizations\enUS.csv"><CopyToOutputDirectory>Always</CopyToOutputDirectory></None>`
    `<None Update="manifest.json"><CopyToOutputDirectory>Always</CopyToOutputDirectory></None>`
    `<None Update="thumbnail.png"><CopyToOutputDirectory>Always</CopyToOutputDirectory></None>`
  `</ItemGroup>`

  `<Target Name="PostBuild" AfterTargets="PostBuildEvent">`
    `<Exec Command="xcopy /Y /S /I &quot;$(TargetDir)*.*&quot; &quot;$(USERPROFILE)\Documents\Timberborn\Mods\$(ProjectName)\&quot;" />`
  `</Target>`

`</Project>`