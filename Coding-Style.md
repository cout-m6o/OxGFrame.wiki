## 表明參考 ([Indicate Reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/this?redirectedfrom=MSDN))
- this: **this**.memberValue
```C#
public class Employee
{
    private string _name;
    private string _alias;

    public Employee(string name, string alias)
    {
        this._name = name;
        this._alias = alias;
    }
}
```

## 存取修飾符 ([Access Modifier](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/access-modifiers))

### 屬於 [變量] 類 (Variables)

- public: **Lower Camel-Case**
```C#
public int yourValue = 10;
```

- internal: **Lower Camel-Case**
```C#
internal int yourValue = 10;
```

- protected internal: **_ + Lower Camel-Case** (Start with "_")
```C#
protected internal int _yourValue = 10;
```

- protected: **_ + Lower Camel-Case** (Start with "_")
```C#
protected int _yourValue = 10;
```

- protected private: **_ + Lower Camel-Case** (Start with "_")
```C#
protected private int _yourValue = 10;
```

- private: **_ + Lower Camel-Case** (Start with "_")
```C#
private int _yourValue = 10;
```

### 屬於 [方法] 類 (Methods)

- public: **Upper Camel-Case**
```C#
public void YourMethod() {}
```

- internal: **Upper Camel-Case**
```C#
internal void YourMethod() {}
```

- protected internal: **Upper Camel-Case**
```C#
protected internal void YourMethod() {}
```

- protected: **Upper Camel-Case**
```C#
protected void YourMethod() {}
```

- protected private: **Upper Camel-Case**
```C#
protected private void YourMethod() {}
```

- private: **_ + Upper Camel-Case** (Start with "_")
```C#
private void _YourMethod() {}
```

| **變量與方法的命名將會依照以上的存取修飾符規則進行套用。** |
|:-:|

---

## 類別 (Class)
- class name: **Upper Camel-Case**
```C#
public class Student
{
    public string name;
    public int id;
}
```

---

## 接口 (Interface)
- interface name: **I + Upper Camel-Case** (Start with I)
```C#
public interface INetTip {}
```

---

## 成員變量 (Member Variable)
- public: **Lower Camel-Case**
```C#
public string name = "MyName";
public int id = 66;
```

- internal: **Lower Camel-Case**
```C#
internal string name = "MyName";
internal int id = 66;
```

- protected internal: **_ + Lower Camel-Case** (Start with "_")
```C#
protected internal string _name = "MyName";
protected internal int _id = 66;
```

- protected: **_ + Lower Camel-Case** (Start with "_")
```C#
protected string _name = "MyName";
protected int _id = 66;
```

- protected private: **_ + Lower Camel-Case** (Start with "_")
```C#
protected private string _name = "MyName";
protected private int _id = 66;
```

- private: **_ + Lower Camel-Case** (Start with "_")
```C#
private string _name = "MyName";
private int _id = 66;
```

---

## 靜態變量 (Static Variable)
- public: **Lower Camel-Case**
```C#
public static string name = "MyName";
public static int id = 66;
```

- internal: **Lower Camel-Case**
```C#
internal static string name = "MyName";
internal static int id = 66;
```

- protected internal: **_ + Lower Camel-Case** (Start with "_")
```C#
protected internal static string _name = "MyName";
protected internal static int _id = 66;
```

- protected: **_ + Lower Camel-Case** (Start with "_")
```C#
protected static string _name = "MyName";
protected static int _id = 66;
```

- protected private: **_ + Lower Camel-Case** (Start with "_")
```C#
protected private static string _name = "MyName";
protected private static int _id = 66;
```

- private: **_ + Lower Camel-Case** (Start with "_")
```C#
private static string _name = "MyName";
private static int _id = 66;
```

---

## 常量變量 (Const Variable)
- public const: **All-Upper Snake-Case**
```C#
public const int MAX_COUNT = 64;
```

- internal const: **All-Upper Snake-Case**
```C#
internal const int MAX_COUNT = 64;
```

- protected internal: **_ + All-Upper Snake-Case** (Start with "_")
```C#
protected internal const int _MAX_COUNT = 64;
```

- protected: **_ + All-Upper Snake-Case** (Start with "_")
```C#
protected const int _MAX_COUNT = 64;
```

- protected private: **_ + All-Upper Snake-Case** (Start with "_")
```C#
protected private const int _MAX_COUNT = 64;
```

- private: **_ + All-Upper Snake-Case** (Start with "_")
```C#
private const int _MAX_COUNT = 64;
```

---

## 方法 (Method)
- public: **Upper Camel-Case**
```C#
public int Add(int a, int b) 
{
    return a + b;
}
```

- internal: **Upper Camel-Case**
```C#
internal int Add(int a, int b) 
{
    return a + b;
}
```

- protected internal: **Upper Camel-Case**
```C#
protected internal int Add(int a, int b) 
{
    return a + b;
}
```

- protected: **Upper Camel-Case**
```C#
protected int Add(int a, int b) 
{
    return a + b;
}
```

- protected private: **Upper Camel-Case**
```C#
protected private int Add(int a, int b) 
{
    return a + b;
}
```

- private: **_ + Upper Camel-Case** (Start with "_")
```C#
private int _Add(int a, int b) 
{
    return a + b;
}
```

---

## 靜態方法 (Static Method)
- public: **Upper Camel-Case**
```C#
public static int Add(int a, int b) 
{
    return a + b;
}
```

- internal: **Upper Camel-Case**
```C#
internal static int Add(int a, int b) 
{
    return a + b;
}
```

- protected internal: **Upper Camel-Case**
```C#
protected internal static int Add(int a, int b) 
{
    return a + b;
}
```

- protected: **Upper Camel-Case**
```C#
protected static int Add(int a, int b) 
{
    return a + b;
}
```

- protected private: **Upper Camel-Case**
```C#
protected private static int Add(int a, int b) 
{
    return a + b;
}
```

- private: **_ + Upper Camel-Case** (Start with "_")
```C#
private static int _Add(int a, int b) 
{
    return a + b;
}
```

---

## 枚舉 (Enum)
- enum name: **Upper Camel-Case**
```C#
public enum LoginStep 
{
}
```

### 屬於 [選項] 類 (Options)
- enum value name: **Upper Camel-Case**
```C#
public enum SoundType
{
    Sole,
    SoundEffect
}

public enum PlayMode
{
    EditorSimulateMode,
    OfflineMode,
    HostMode,
    WebGLMode
}
```

### 屬於 [步驟或狀態] 類 (Steps or Statuses)
- enum value name: **All-Upper Snake-Case**
```C#
public enum PatchStep
{
    PATCH_PREPARE,
    CHECK_VERSION,
    UPDATE_MANIFEST,
    BEGIN_DOWNLOAD,
    DOWNLOAD_OVER,
    PATCH_DONE
}

public enum NetStatus 
{
    CONNECTING,
    CONNECTED,
    CONNECTION_ERROR,
    DISCONNECTED,
    RECONNECTING
}
```