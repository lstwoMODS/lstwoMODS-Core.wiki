# Creating Simple Mod Tabs

Creating mod tabs is very simple. All you need is this line of code:

```c#
public static HacksTab MyTab = new("Mods");
```

## Creating Mod Tabs with Icons

Using icons can get a bit more complicated.

1. Find / make a good icon. For this you can use websites such as [Google Fonts](https://fonts.google.com/icons) (I usually use default settings with rounded style). Once you found one download it as a png.

2. Create a new Unity project using your games Unity version. You can find this version by right-clicking the `.exe` file and looking in properties. It should look something like this: `2020.3.44f1`. You can then find this version on the [Unity archive](https://unity.com/releases/editor/archive) and install it using Unity hub. (You CAN also use older Unity version as asset bundles are forward compatible but using an asset bundle built with NEWER Unity versions than the game was made with will NOT work)

3. In the assets folder create a new folder called `Editor`. In there create a new C# script called `BuildAssetBundles` and add the following code:

```c#
using System.Collections;
using System.Collections.Generic;
using System.IO;
using UnityEditor;
using UnityEngine;

public class BuildAssetBundles : MonoBehaviour {

    [MenuItem("Assets/Build AssetBundles")]
    static void BuildAllAssetBundles()
    {
        string assetBundleDirectory = "Assets/AssetBundles";

        if (!Directory.Exists(assetBundleDirectory))
        {
            Directory.CreateDirectory(assetBundleDirectory);
        }

        BuildPipeline.BuildAssetBundles(assetBundleDirectory, BuildAssetBundleOptions.None, BuildTarget.StandaloneWindows);

        Debug.Log("AssetBundles built successfully!");
    }
}
```

4. Add your image to your assets folder and mark it as a `Sprite` in the inspector. At the bottom of the inspector drag open the preview and where it says Asset Bundle, click the dropdown, select new, and call it whatever you want, for example: `my_mod_pack.bundle`.

5. At the top click `Assets > Build AssetBundles` and wait for your asset bundle to appear in the `AssetBundles` folder.

6. Copy the one file with the same name you gave and nothing else and place it somewhere in your plugin solution. (eg. `<your plugin>/Resources/my_mod_pack.bundle`) Then right-click the file in your IDE (Visual Studio / Rider), click Properties and there under `Build action` mark it as an `EmbeddedResource`. If you can't do this you can also edit the `.csproj` file and add the following (while replacing the path):

```csproj
<ItemGroup>
  <EmbeddedResource Include="path\to\your\asset.bundle"/>
</ItemGroup>
```

7. Now you can load the asset bundle in your plugin's awake method and create a new tab there:

```c#
public class Plugin : BaseUnityPlugin
{
    public static AssetBundle AssetBundle;
    public static HacksTab MyTab;

    private void Awake()
    {
        // Replace with your info
        // If your asset bundle is placed at Resources/asset.bundle and your assembly name is MyModPack.dll use "MyModPack.Resources.asset.bundle"
        AssetBundle = new UnitySpecificAssetBundle("Assembly_Name.path.to.your.asset.bundle", null).Load(GetType().Assembly);
        
        // Here add your icons file name without extension, so if it was "Icon.png" use "Icon"
        // Replace "Mods" with whatever name you want on the tab button
        MyTab = new(AssetBundle.LoadAsset<Sprite>("YourIconName"), "Mods");
    }
}
```

# Creating Custom Tabs

If you want your tab to have a special purpose, or extend on the tabs functionality (like adding a player dropdown), you can create custom tabs.

To create one create a new class that extends `BaseTab` (no tab icon) / `TabWithIcon` (with tab icon) (or `HacksTab` if you want to use that one as a base):

```c#
public class MyCustomTab : TabWithIcon
{
    // You can remove the "Sprite icon" if you are using BaseTab
    public MyCustomTab(Sprite icon) : base(icon)
    {
        Name = "My Custom Tab";
    }

    public override void ConstructUI(GameObject root)
    {
        base.ConstructUI(root);

        // Create your UI here either using UIFactory (custom and without keybinds) or the "ui" (HacksUIHelper) field (premade and with keybinds)
        // Root game object is the "root" field
    }

    public override void UpdateUI()
    {
        // just leave this empty
    }

    public override void RefreshUI()
    {
        // Refresh UI elements here when the tab is opened
    }
}
```

Here you can add your own content as you wish. If you want to change how the tab button looks you can also override the `ConstructTabButton` method and if you need any custom logic for toggling the tab, override the `SetTabActive` method.