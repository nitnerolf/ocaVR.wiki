There are several parts to how the interactions work. There is a combination of Unity's XR Interactions package and our custom implementation.
Custom implementation scripts will have the Oca* prefix.

The important parts are **XRRayInteractor** (Unity's XR Interactions package)
and the **OcaRayInteractor**.

The former handles UI interactions and the latter deals with physical interactions.

## Making a GameObject interactable

The OcaRayInteractor will pickup any GameObject that has the *Interactable* tag attached to it.

See [**Controller HUD**](LINK) if you need your GameObject to expose in-game editable parameters.
