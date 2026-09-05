Позволяет указать собственную подпись поля в инспекторе.

```csharp
[SerializeField, Label("Alpha")] private int beta;
```

![Демонстрация работы атрибута Label](https://github.com/user-attachments/assets/b33b5047-3e86-449d-a49e-3deb21d5910b)

**Ещё больше кастомизации**

Так как UI Toolkit из коробки поддерживает форматирование с помощью тегов, вы можете изменить начертание, цвет и многое что ещё. Ниже представлен простой пример, как сделать подпись красной и жирной.

```csharp
[SerializeField, Label("<b><color=\"red\">Alpha")] private int beta;
```

![Демонстрация кастомизации подписи атрибута Label](https://github.com/user-attachments/assets/a208073c-ace0-4f91-bd33-795e425b1bfb)

Подробнее о тегах форматирования текста можно узнать [здесь](https://docs.unity3d.com/6000.3/Documentation/Manual/UIE-rich-text-tags.html).

**См. также:**

Для того, чтобы убрать подпись, используйте отдельный атрибут [WithoutAttribte](https://github.com/Post-Enot/EditorExtensions/wiki/Without-Label-Attribute).