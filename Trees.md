# Trees
Curve based system to quickly generate trees.
[code](https://github.com/Martin-Chailloux/jour_de_vent/tree/main/Trees)

1. [Modeling](#1-modeling)
2. [Rigging](#2-rigging)
3. [Animation](#3-animation)


![trees1](https://github.com/Martin-Chailloux/jour_de_vent/assets/132166620/0f709348-24f2-4049-b4f6-b07ccd018a89)
![trees2](https://github.com/Martin-Chailloux/jour_de_vent/assets/132166620/2bbe4bb7-8a16-446b-b917-46698af93c5d)
![trees3](https://github.com/Martin-Chailloux/jour_de_vent/assets/132166620/7dd6a919-baa5-4494-9097-e899594a82e5)

![trees](https://github.com/Martin-Chailloux/jour_de_vent/assets/132166620/a730543f-b094-491d-8f58-4ce60e218c07)

### 1. Modeling 
* Place curves with a hierarchy that matches the branches of a real tree.
* Click "Generate"
* Each curve becomes a group of leaves (a branch of the tree).


![trees_modeling](https://github.com/Martin-Chailloux/jour_de_vent/assets/132166620/03402393-fa2a-4921-b40f-3408e6376ca0)


> Breakdown:
> * Each curve is subdivided based on the "amount" parameter.
> * For each point a leaf plane is created.
> * The pivot is set between the curve point and the center of the plane, so that it rotates like a real leaf.
> * Curves pivot points become the branches pivot points.
> * UVs are scatterd and randomized for leaves to be painted in Substance.

### 2. Rigging
* A name-based autorig.
* Hierarchy and names come from the modeling stage.
* Same goes for pivot points.
* Parameters let you customize the orientation of the controllers to match the asset.
* The same tool was used for the bushes ! With a corresponding branch hierarchy.

![trees_rig](https://github.com/Martin-Chailloux/jour_de_vent/assets/132166620/9b091ef3-501a-4799-b32c-304ed14897fd)

### 3. Animation
* Select a channel
* Click "Animate"
* It was intended for our vegetation, but it is actually a generic noise machine

![trees_anim](https://github.com/Martin-Chailloux/jour_de_vent/assets/132166620/12d1c5c9-0355-4b49-a273-86df3f2c4fc9)

[Back to top](#Trees)
