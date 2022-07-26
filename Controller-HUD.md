## Overview
The Controller HUD is a system spanning across multiple scripts. I will describe here how each of them relates to each other and explain how you can leverage it to expose in-game object parameters without having to create the UI for it.

This system solves the problem of not having to create individual HUD panels for each interactable GameObject, like stars, for which you want to expose the parameters to the user.
Hence, this system will dynamically generate a HUD panel next to the controller as the user interacts with different objects.
The HUD panel will be filled from basic UI elements for which there are premade assets called _Prefabs_ under `Resources/HUD`.

## Implementation Details
Under the `Scripts/HUD` folder you will find:
* `OcaInteractable.cs`
* `OcaControllerHUD.cs`
* `ElementBlueprint.cs`
* `GuiElementDescriptor.cs`

Oca* prefixed scripts derive from `MonoBehaviour`, meaning they are meant to be attached to GameObjects.
However the `OcaInteractable` script is special and is not meant to be attached to a GameObject, but rather derived from in your own script instead of deriving from `MonoBehaviour` (take a look at `FastRotator.cs` as an example).
This class acts as a wrapper around the `MonoBehaviour` to provide provide critical elements for the system to work.
It exposes a `HUDElementDescriptor` List and a reference to the `OcaControllerHUD` from the controller that will be holding the GameObject.

The `List<HUDElementDescriptor> HUDElementDescriptors` List is of special interest here, since this is the list that must the populated with the parameters to be exposed.

## Example

```C#
public class AwesomeStar : OcaInteractable
{
 // Public fields we want to expose
 public String name;
 [Range(.1f, 3f)] public float brighness;
 public float radius;
 public float a;
 public bool myToggle;
 ...

 void Start()
 {
  ...
  
  this.HUDElementDescriptors.Add(new HUDElementDescriptor(ElementType.Label, "name"));
  this.HUDElementDescriptors.Add(new HUDElementDescriptor(ElementType.Slider, "brightness", "Brightness"));
  this.HUDElementDescriptors.Add(new HUDElementDescriptor(ElementType.Slider, "radius", "Radius"));
  this.HUDElementDescriptors.Add(new HUDElementDescriptor(ElementType.Slider, "a", "Some Parameter"));
  this.HUDElementDescriptors.Add(new HUDElementDescriptor(ElementType.Slider, "myToggle", "Some Toggle"));


 }
}
```
Todo: Describe how to add new ElementBlueprint
