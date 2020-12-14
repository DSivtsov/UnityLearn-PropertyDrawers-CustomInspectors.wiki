# Welcome to the UnityLearn-PropertyDrawers-CustomInspectors wiki!

Info regarding creation different Editor customizations. 

[Editing Custom editor vs Property drawer](https://github.com/DSivtsov/UnityLearn-PropertyDrawers-CustomInspectors/wiki/Custom-editor-vs-Property-drawer/_edit)

[Unity-GUIStyles-list](https://gist.github.com/DSivtsov/8284d3f43f84c141f4d99f19a930eb73)

## AssetPostprocessor
Example - Test\Assets\Scripts\Editor updated MakeUIImage.cs\
Run code on Event
- OnPreprocessTexture() - when some texture file importing in Unity Project folder (copied to folder) with running Unity Editor
- OnPostprocessTexture(Texture2D texture)

## Editor
Example - Test/Assets/Scripts/Editor/ChangeScaleBySlider.cs\
Example - Test/Assets/Scripts/Editor/TransformInspector.cs

Run code for every GameObject contain Transform component (typeof(Transform)) when it selected in Editor (showing in Inspector)
The Examples are differ only by outer view:
-  TransformInspector (showing the rotation property in classic form - euler rotation format) 
-  ChangeScaleBySlider (showing the rotation property in internal store format - Quaternion (X,Y,Z,W))