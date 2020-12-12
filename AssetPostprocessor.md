Class in UnityEditor\
Implemented in:UnityEditor

[See full documentation](https://docs.unity3d.com/ScriptReference/AssetPostprocessor.html)

## Description
AssetPostprocessor lets you hook into the import pipeline and run scripts prior or after importing assets.

During model import the functions are called in the the following order:
- OnPreprocessModel is called at the very beginning and you can override ModelImporter settings that are used for the whole model import process.
- After Meshes and Materials are imported, the GameObjects hierarchy is created from the imported nodes. Use OnPostprocessMeshHierarchy to change the hierarchy. Every GameObject that represents an imported node is given a corresponding MeshFilter, MeshRenderer, and MeshCollider component. Before assigning a Material to the MeshRenderer, the OnAssignMaterialModel function is invoked.
- After GameObject has initialized MeshRenderers and "userdata" exists OnPostprocessGameObjectWithUserProperties is called. That happens before children GameObjects are generated.
- If animation generation was not disabled at previous stages (see ModelImporter.generateAnimations), then SkinnedMesh and Animations are generated. If possible Avatar is also created and GameObjecs hierarchy is optimized. After that OnPostprocessModel is called for the root GameObject.

## Messages
Event| Description
--- | ---
OnAssignMaterialModel	|	Feeds a source material.
OnPostprocessAllAssets	|	This is called after importing of any number of assets is complete (when the Assets progress bar has reached the end).
OnPostprocessAnimation	|	This function is called when an AnimationClip has finished importing.
OnPostprocessAssetbundleNameChanged	|	Handler called when asset is assigned to a different asset bundle.
OnPostprocessAudio	|	Add this function to a subclass to get a notification when an audio clip has completed importing.
OnPostprocessCubemap	|	Add this function to a subclass to get a notification just before a cubemap texture has completed importing.
OnPostprocessGameObjectWithAnimatedUserProperties	|	This function is called when the animation curves for a custom property are finished importing.
OnPostprocessGameObjectWithUserProperties	|	Gets called for each GameObject that had at least one user property attached to it in the imported file.
OnPostprocessMaterial	|	Add this function to a subclass to get a notification when a Material asset has completed importing.
OnPostprocessMeshHierarchy	|	This function is called when a new transform hierarchy has finished importing.
OnPostprocessModel	|	Add this function to a subclass to get a notification when a model has completed importing.
OnPostprocessSpeedTree	|	Add this function to a subclass to get a notification when a SpeedTree asset has completed importing.
OnPostprocessSprites	|	Add this function to a subclass to get a notification when an texture of sprite(s) has completed importing.
OnPostprocessTexture	|	Add this function to a subclass to get a notification when a texture has completed importing just before.
OnPreprocessAnimation	|	Add this function to a subclass to get a notification just before animation from a model (.fbx, .mb file etc.) is imported.
OnPreprocessAsset	|	Add this function to a subclass to get a notification just before any Asset is imported.
OnPreprocessAudio	|	Add this function to a subclass to get a notification just before an audio clip is being imported.
OnPreprocessMaterialDescription	|	Add this function to a subclass to recieve a notification when a material is imported from a Model Importer.
OnPreprocessModel	|	Add this function to a subclass to get a notification just before a model (.fbx, .mb file etc.) is imported.
OnPreprocessSpeedTree	|	Add this function to a subclass to get a notification just before a SpeedTree asset (.spm file) is imported.
OnPreprocessTexture	|	Add this function to a subclass to get a notification just before the texture importer is run.
