
# Helpers.hpp Example Usage

This file provides a set of helper functions for working with Unity's IL2CPP system. Below are examples of how to use the functions defined in `Helpers.hpp`.

## Function: GetMonoBehaviour

```cpp
Unity::CComponent *GetMonoBehaviour();
```

**Description**: Retrieves the first MonoBehaviour component found in the active game objects.

**Example**:
```cpp
Unity::CComponent *monoBehaviour = IL2CPP::Helper::GetMonoBehaviour();
```

## Function: HookStaticMethod

```cpp
template <typename Ret, typename... Args>
void HookStaticMethod(const std::string &className, const std::string &methodName, int argsCount, Ret (*hookedFunction)(Args...), Ret (*originalFunction)(Args...));
```

**Description**: Hooks a static method of a class.

**Example**:
```cpp
void MyHookedFunction();
void MyOriginalFunction();

IL2CPP::Helper::HookStaticMethod("MyClass", "MyMethod", 2, MyHookedFunction, MyOriginalFunction);
```

## Function: InvokeStaticMethod

```cpp
template <typename Ret, typename... Args>
Ret InvokeStaticMethod(const std::string &className, const std::string &methodName, Args... args);
```

**Description**: Invokes a static method of a class and returns the result.

**Example**:
```cpp
int result = IL2CPP::Helper::InvokeStaticMethod<int>("MyClass", "MyStaticMethod", arg1, arg2);
```

## Function: GetStaticFieldValue

```cpp
template <typename T>
T GetStaticFieldValue(const std::string &className, const std::string &fieldName);
```

**Description**: Retrieves the value of a static field from a class.

**Example**:
```cpp
int value = IL2CPP::Helper::GetStaticFieldValue<int>("MyClass", "myStaticField");
```

## Function: SetStaticFieldValue

```cpp
template <typename T>
void SetStaticFieldValue(const std::string &className, const std::string &fieldName, const T &value);
```

**Description**: Sets the value of a static field in a class.

**Example**:
```cpp
IL2CPP::Helper::SetStaticFieldValue<int>("MyClass", "myStaticField", 42);
```

## Function: CloneGameObject

```cpp
Unity::CGameObject *CloneGameObject(Unity::CGameObject *obj, const Unity::Vector3 &position);
```

**Description**: Clones a game object and sets its position.

**Example**:
```cpp
Unity::CGameObject *clonedObj = IL2CPP::Helper::CloneGameObject(originalObj, Unity::Vector3(1.0f, 2.0f, 3.0f));
```

## Function: FindGameObjectByName

```cpp
Unity::CGameObject *FindGameObjectByName(const std::string &name);
```

**Description**: Finds a game object by its name.

**Example**:
```cpp
Unity::CGameObject *obj = IL2CPP::Helper::FindGameObjectByName("MyObject");
```

## Function: GetComponent

```cpp
template <typename T>
T *GetComponent(Unity::CGameObject *obj, const std::string &componentName);
```

**Description**: Retrieves a component of a specific type from a game object.

**Example**:
```cpp
MyComponent *component = IL2CPP::Helper::GetComponent<MyComponent>(myGameObject, "MyComponentName");
```

## Function: SetGameObjectPosition

```cpp
void SetGameObjectPosition(Unity::CGameObject *obj, const Unity::Vector3 &position);
```

**Description**: Sets the position of a game object.

**Example**:
```cpp
IL2CPP::Helper::SetGameObjectPosition(myGameObject, Unity::Vector3(0.0f, 1.0f, 0.0f));
```

## Function: GetGameObjectPosition

```cpp
Unity::Vector3 GetGameObjectPosition(Unity::CGameObject *obj);
```

**Description**: Gets the position of a game object.

**Example**:
```cpp
Unity::Vector3 position = IL2CPP::Helper::GetGameObjectPosition(myGameObject);
```

## Conclusion

The functions in `Helpers.hpp` provide a variety of tools for interacting with Unity objects and methods. Use them to simplify your development workflow when working with IL2CPP.
