## When to choose a custom editor vs. property drawer

### mambo_2
[from forum.unity.com](https://forum.unity.com/threads/when-to-choose-a-custom-editor-vs-property-drawer.333306/#post-2159902)

custom inspectors draw how a class fields should look.
property drawers draw how a property should look.

so if you have a property you want to customize and only that property then just go with property drawers, less work since you only have to tag that property with your custom attribute, without having to create a new editor class every time, for sake of simplicity property drawers are generic meaning they deal with the type, so if you create a property drawer for a string type you can choose to implement it for every string field you define or not using attributes, custom inspectors will draw your class no matter and you will have a hard time referencing a property everytime.

### TonyLi
[from forum.unity.com](https://forum.unity.com/threads/when-to-choose-a-custom-editor-vs-property-drawer.333306/#post-2161879)

In practical terms, opt for property drawers whenever you can, which is along the same lines @mambo_2 suggested. Even if you have a class with several different variables with their own property drawers, it's usually better than a custom editor, especially when you add in other attribute tags such as [Space], [Header], etc. You'll almost certainly end up using at least some of those property drawers elsewhere. This avoids duplicate code. And, if you add a new variable, you don't need to update a custom editor to be able to see it in the inspector(...)

### BMayne
[from forum.unity.com](https://forum.unity.com/threads/when-to-choose-a-custom-editor-vs-property-drawer.333306/#post-2302232)

Custom Editor: Used for drawing a UnityEngine.Object class in full.
Property Drawer: Used from drawing a nested class, struct, or Attribute inside of a UnityEngine.Object
**Note.** You can also mix and match Editors and Property Drawers if you are using SerializedProperties.

**Here is a few other comparisons**

* Property Drawers work only with Serialized Properties ⇒ Editor Windows can get the instance.*

If you have a custom Property Drawer for a class that is not a MonoBehavior or ScriptableObject there is not an easy way to get the instance of the class you are currently editing. With SerializedProperties you can only get the objectReferenceValue back as a UnityEngine.Object which your class will not be.

* They also expose the FieldInfo where you can get the instance but it's not pretty and not everyone likes using reflection.

Editor Windows can't easily be reused ⇒ Property Drawers can
As people were saying property drawers can be reused all over you code. Editor windows can't easily be reused since they have to target a class type that inherits from UnityEngine.Object. Property Drawers can target a Attribute or any class.

* Property Drawers can't use the GUILayout system ⇒ Editor Windows can

For performance reasons the Property Drawer can not use the GUILayout system. You are sent a Rect and you have to layout the editor yourself. An Editor Window can take full advantage of this system (which can save time).

* You can't really save local variables with Property Drawers ⇒ Custom Editor you can

When you see your Custom Editor you are looking at an instance that Unity creates for you. You can modify this and save variables but once you look away from the Editor it's disposed.

Property Drawers work a little bit differently. Lets say you have four public variables that have a custom Property Drawer. Unity creates one instance to draw all of them, it just reuses the same instance (this is why you are sent the serialized property with both it's functions). This means if you set a variable it's shared with all of the property drawers. This can be a very big limitation if you are trying to be fancy.