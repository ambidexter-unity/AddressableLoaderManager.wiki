# Addressables Loader Manager
Предоставляет обертку над функцией загрузки ассетов через `Addressables`. Автоматически анализирует загруженные ассеты и регистрирует подходящие как звуковые настройки `IAudioManager` (см. [__AudioManager__](https://github.com/ambidexter-unity/AudioManager/wiki)), локализации `ILocaleService` (см. [__LocaleService__](https://github.com/ambidexter-unity/Locale/wiki)), окна `IWindowManager` (см. [__WindowManager__](https://github.com/ambidexter-unity/Window/wiki)) и `SpriteAsset`-ы.  
Последние автоматически возвращаются в `SpriteAtlasManager` при запросе неизвестных атласов, таким образом возможно поддерживать атласы с различными разрешениями для одних и тех же UI.

## Инстанцирование Менеджера в сцене
Библиотека содержит базовый абстрактный класс `AddressableLoaderManagerBase`. Для добавления менеджера в проект необходимо породить от него локальный класс Менеджера, который уже может содержать особенности реализации:
```c#
public class AddressableLoaderManager : AddressableLoaderManagerBase
{
#pragma warning disable 649
	[Inject] private readonly ILocaleService _localeService;
	[Inject] private readonly IWindowManager _windowManager;
	[Inject] private readonly IAudioManager _audioManager;
#pragma warning restore 649

	protected override ILocaleService LocaleService => _localeService;
	protected override IWindowManager WindowManager => _windowManager;
	protected override IAudioManager AudioManager => _audioManager;
}
```
Способ инстанцирования Менеджера в проекте зависит от конкретной реализации. Ниже приведен пример биндинга префаба в контекст проекта:
```c#
public class GameInstaller : MonoInstaller<GameInstaller>
{
	public override void InstallBindings()
	{
		. . .
		Container.Bind<IAddressableLoaderManager>().To<AddressableLoaderManager>().AsSingle();
	}
}
```

## Детали реализации
Интерфейс менеджера имеет всего один метод, который возвращает ссылку на загрузчик `IAddressableLoader`, который имеет поля, отражающие текущее состояние загрузки - флаг готовности, процент загрузки, событие окончания загрузки.  
По завершении загрузки доступ к загруженным ассетам можно получить, обратившись к списку `Assets`.

Кроме этого `IAddressableLoader` наследует `IDisposable` и `IEnumerator`. Первое позволяет выгружать загруженные ресурсы, когда необходимость в них отпадает, второе позволяет отслеживать окончание загрузки в корутине основного потока:
```c#
private IEnumerator LoadAssetRoutine(string assetName)
{
	var ldr = _addressableLoaderManager.LoadAddressable(assetName);
	yield return ldr;

	// TODO: Loading complete.
}
```
