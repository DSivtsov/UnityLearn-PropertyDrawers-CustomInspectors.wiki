Class in UnityEditor\
Inherits from:ScriptableObject\
Implemented in:UnityEditorLeave feedback

[See full documentation](https://docs.unity3d.com/ScriptReference/Editor.html)

## Description
Derive from this base class to create a custom inspector or editor for your custom object.

You can attach the Editor to a custom component by using the CustomEditor attribute.

There are multiple ways to design custom Editors. If you want the Editor to support multi-object editing, you can use the CanEditMultipleObjects attribute. Instead of modifying script variables directly, it's advantageous to use the SerializedObject and SerializedProperty system to edit them, since this automatically handles multi-object editing, undo, and Prefab overrides. If this approach is used a user can select multiple assets in the hierarchy window and change the values for all of them at once.

You can either use UIElements to build your custom UI or you can use IMGUI. To create a custom inspector using UIElements, you have to override the Editor.CreateInspectorGUI on the Editor class. To create a custom inspector using IMGUI, you have to override the Editor.OnInspectorGUI on the Editor class. If you use UIElements and have Editor.CreateInspectorGUI overwritten, any existing IMGUI implementation using Editor.OnInspectorGUI on the same Editor will be ignored.

## Properties
Property | Description
--- | ---
serializedObject | SerializedObject representing the object or objects being inspected.
target | The object being inspected.
targets | An array of all the object being inspected.

In case of use the **SerializedObject & SerializedProperty** you must get the reference to corresponding property by
```cs
    public void OnEnable()
    {
        this.positionProperty = this.serializedObject.FindProperty("m_LocalPosition");
        this.rotationProperty = this.serializedObject.FindProperty("m_LocalRotation");
        this.scaleProperty = this.serializedObject.FindProperty("m_LocalScale");
    }
```
or by casting **taget** to demanding type
```cs
    public void OnEnable()
    {
        Transform transform = (Transform)this.target;
    }
```