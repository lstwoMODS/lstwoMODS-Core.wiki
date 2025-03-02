# Creating a New Mod

To create a simple mod, create a new class that extends the `BaseHack` class:

```c#
public class MyMod : BaseHack
{
    public override void ConstructUI(GameObject root)
    {
        // Use this to create the ui
    }

    public override void Update()
    {
        // Gets called every frame for if you ever need it
    }

    public override void RefreshUI()
    {
        // Gets called when the ui / tab / mod gets opened. Use this to refresh your ui elements
    }

    public override string Name => "My Mod";
    public override string Description => "";
    public override HacksTab HacksTab => Plugin.MyTab;
}
```

To create the ui set up your `ConstructUI` method with a `HacksUIHelper`

```c#
public override void ConstructUI(GameObject root)
{
    var ui = new HacksUIHelper(root);

    ui.AddSpacer(6);

    // Add UI elements here

    ui.AddSpacer(6);
}
```

There you can use the many methods provided by the `HacksUIHelper` class.

> [!IMPORTANT]
> Always fill out the name parameters with a unique name as they are used as a unique id for keybinds and may override keybinds.
> Also always have your mod class in a namespace as namespaces and class names are also used for the ids.

# Example 1: Setting a Float

This is an example mod to set and refresh a float value:

```c#
public class MyMod : BaseHack
{
    public override void ConstructUI(GameObject root)
    {
        var ui = new HacksUIHelper(root);
        
        ui.AddSpacer(6);

        floatLIB = ui.CreateLIBTrio("Example Input", "ExampleInput", "1.0");
        floatLIB.Input.Component.characterValidation = InputField.CharacterValidation.Decimal;
        floatLIB.Button.OnClick = () => Float = float.Parse(floatLIB.Input.Text);
        
        ui.AddSpacer(6);
    }

    public override void Update()
    {
        
    }

    public override void RefreshUI()
    {
        floatLIB.Input.Text = Float.ToString();
    }

    public static float Float;
    
    public override string Name => "My Mod";
    public override string Description => "";
    public override HacksTab HacksTab => Plugin.MyTab;

    private HacksUIHelper.LIBTrio floatLIB;
}
```