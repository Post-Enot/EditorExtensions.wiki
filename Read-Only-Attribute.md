Делает поле доступным только для чтения.

```csharp
[SerializeField, ReadOnly] private string text = "Hello World!";
```

![Демонстрация работы атрибута ReadOnly](https://github.com/user-attachments/assets/4321d84a-7ae5-4b37-8de6-45ececc0e26a)

**См. также:**

- Для того, чтобы сделать поле доступным только для чтения в режиме редактора или режиме игры, используйте [Read Only In Editor Mode Attribute](https://github.com/Post-Enot/EditorExtensions/wiki/Read-Only-In-Editor-Mode-Attribute) и [Read Only In Play Mode](https://github.com/Post-Enot/EditorExtensions/wiki/Read-Only-In-Play-Mode-Attribute).
