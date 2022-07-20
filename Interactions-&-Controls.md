## Brief Overview

There are several parts to how the interactions work. There is a combination of Unity's XR Interactions package and our custom implementation.
Custom implementation scripts will have the Oca* prefix.

The important parts are **XRRayInteractor** (Unity's XR Interactions package)
and the **OcaRayInteractor**.

The former handles UI interactions and the latter deals with physical interactions.

![](https://github.com/nitnerolf/ocaVR/blob/dev_adlan/DocumentationAssets/Screenshot%202022-07-20%20132332.png?raw=true)

![](https://github.com/nitnerolf/ocaVR/blob/dev_adlan/DocumentationAssets/lefthand.png)

## Making a GameObject interactable

The **OcaRayInteractor** script will pickup any GameObject that has the *Interactable* tag attached to it.

![](https://github.com/nitnerolf/ocaVR/blob/dev_adlan/DocumentationAssets/Screenshot%202022-07-20%20132542.png)

See [**Controller HUD**](https://github.com/nitnerolf/ocaVR/wiki/Controller-HUD) if you need your GameObject to expose in-game editable parameters.

