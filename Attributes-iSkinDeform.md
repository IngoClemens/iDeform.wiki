### Strength ###
General multiplier for the deformation effect.
### Radius ###
Defines the distance to the control object in which vertices are effected by the deformer.
### Falloff ###
Controls the strength of the deformation within the deformer radius.
### Attractor ###
Let's you choose between the type of attractor. Choices are **Point** (transforms) or **Curve**.
### Pinch ###
Controls if the affected vertices are moved along their normals or towards the influence object.
### Negative Clamp ###
This option disables any movement of vertices opposite their normal direction. This feature is beta only as it can lead to unexpected results dependent on the affected area. Must only be used with care.
### Curve Falloff ###
Controls the amount of influence in U direction when using a curve as a control object.
### Sliding ###
Switches from the **Attraction** mode of the deformer to **Slide** mode.
### Method ###
Defines how the position of the moved vertices is calculated. **Raycast** is more accurate but can lead to more overlapping effects when using more extreme positions of the influence object, **ClosestPoint** has less overlapping effects but can be less accurate.