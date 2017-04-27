**_NOTA: this action list will soon be migrated to the "Issues" tab_**

## AP: License

Decide on the open source license for this Github omr-dataset repository. 

I initially set it to LGPL, but I think that Apache or BSD could be chosen as well since we target
the largest possible use, both from open source and commercial projects.

Who: all

## AP: Shape list

Agree on a comprehensive list of shape names and on their precise meaning.
Add graphical examples whenever possible.

Who: all

## AP: Deterioration tools

Add the tools used for image deterioration (noise, distortion, etc) into this Github project.

Java-based tools would be preferable, but well documented Python software would be OK too.

Who: Sanu

## AP: Sub-image extraction

Handle the cases where the sub-images contours go beyond the limits of the score image.
Certainly by adding white pixels.

Who: Hervé

## AP: ZHAW Deep Score

Document the current content and the building of the training set built at ZHAW.

Who: ZHAW (Lukas?)

## AP: Handling None shape

So far, there is no "None" shape within the initial set of annotations. 
Such samples will be needed for real classifier training.
We have to find a way to generate some of them 
(perhaps by selecting image areas not covered by any valid symbol?)

Who: Hervé / Werner?