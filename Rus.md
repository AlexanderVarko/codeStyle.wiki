# Кодстайл

## Поля и переменные

1. Всегда прописываем уровни доступа.

```csharp
private int _myPrivateVar;

public int MyPublicVar;
```

1. Имя переменной описывает уровень доступа
    1. Приватные поля с нижнего подчеркивания
    2. Защищенные поля с нижнего подчеркивания
    3. Публичные поля с большой
    4. Свойства (property) с большой

```csharp
private int _myPrivateVar;

protected int _myProtectedVar;

public int MyPublicVar;

public int MyPublicProperty
	=> 0;
```

1. Нейминг констант –  SCREAMING_SNAKE_CASE

```csharp
public const string BEST_RUSSIAN_MC = "Oxxxymiron";
```

1. После аттрибутов начинаем новую строку.
    
    Много атрибутов можно через и через запятую, и в несколько групп. 
    Группировать лучше по назначению.
    

```csharp
[SerializeField]
private int _mySerializedVar;

[SerializeField, AssetsOnly, Required]
private int _myDetailedSerializedVar;

[SerializeField, AssetsOnly, Required]
[OnValueChange(nameof(MyChangeEventHandler))]
private int _myDetailedSerializedVar;
```

1. Имена полей и переменных пишем полностью, без сокращений. Буквы бесплатные, а другим разработчикам понятнее будет.

```csharp
private int _bombCounterWithExceptions;
```

<aside>
😈 **Исключения:**
- Названия счетчиков (например, в итерируемых структурах)

</aside>

## Методы (и иногда свойства)

1. Лямбда-выражения (`=>`), если это поле и метод, разделяются новой строкой (перед стрелочкой)

```csharp
private bool CheckIsChestOpened()
    => Random.Range(0, 100) <= _successfulOpenChance;
```

## Классы

1. Нейминг - PascalCase

```csharp
public class RollingStoneMagazine
{

}
```

<aside>
😈 Исключения:
- Классы с версионированием (`NewsNight_v2`)

</aside>

1. Имена классов пишем подробно, чтобы по ним было понятно, что класс делает

```csharp
public class MyBombFactoryProvider<TBomb>
{

}
```

1. У всех классов должен быть неймспейс. Хотя бы `Toc`. Это необходимо, чтобы в случае чего тонко настраивать линкинг в IL2CPP.

```csharp
namespace Toc.Location
{
	public class MyBombFactoryProvider<TBomb>
	{

	}
}
```

1. В одном файле – один класс, структура или Enum

<aside>
😈 Исключения:
- [опционально] CustomDrawer’ы из Odin’а

</aside>