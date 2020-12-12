# Welcome to the UnityLearn-PropertyDrawers-CustomInspectors wiki!

Info regarding creation different Editor customizations. 

### AssetPostprocessor
Example - Test\Assets\Scripts\Editor updated MakeUIImage.cs\
Run code on Event
- OnPreprocessTexture() - when some texture file importing in Unity Project folder (copied to folder) with running Unity Editor
- OnPostprocessTexture(Texture2D texture)
