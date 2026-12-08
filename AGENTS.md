# AGENTS.md

Руководство для ИИ-агентов, работающих в этом репозитории.

## О проекте

**Cubes Explosion** — учебная/прототипная 3D-игра на Unity: игрок кликает по кубам,
куб либо раскалывается на несколько кубов меньшего размера, либо взрывается и
расталкивает соседние кубы физикой. Размер кубов уменьшается при каждом делении,
шанс деления тоже падает.

## Технологии и окружение

- **Unity**: 6000.6.12f1 (Unity 6.6)
- **Render Pipeline**: URP 17.6.0 (`com.unity.render-pipelines.universal`)
- **Язык**: C# (без asmdef — все скрипты в Assembly-CSharp)
- **Платформа сборки**: Standalone (Windows/Linux), см. `ProjectSettings/BurstAotSettings_StandaloneWindows.json`
- **Сцена**: `Assets/Scenes/SampleScene.unity` (единственная)

## Структура проекта

```
Assets/
  Scripts/            # вся игровая логика (см. ниже)
  Prefabs/Cube.prefab  # префаб куба: MeshRenderer, BoxCollider, Rigidbody, слой Cube
  Scenes/SampleScene.unity
  Settings/            # URP-ассеты (Balanced/Performant/HighFidelity + SampleSceneProfile)
  TutorialInfo/        # стандартный шаблонный Readme от Unity (не игровая логика)
```

## Архитектура

Композиция выполняется вручную через `GameBootstrapper` (composition root), без DI-фреймворка.
Все зависимости связываются в `GameBootstrapper.Start()`.

### Компоненты сцены (`SampleScene.unity`)

- `GameBootstrapper` — точка входа, связывает все сервисы, создаёт стартовые кубы.
- `CubeHitHandler` — подписывается на `CubeHit`, решает: делить куб или взорвать.
- `Raycaster` — луч из камеры по клику, отсекает по слою `Cube`, шлёт `CubeHit`.
- `InputReader` — читает `Input.GetMouseButtonDown(0)`, шлёт событие `Clicked`.
- `Spawner` — активация/спавн/уничтожение кубов (корутина с задержкой).
- `Splitter` — делит куб на `Random.Range(2, 6)` кубов с уменьшенным масштабом.
- `Exploder` — взрывная сила (`AddExplosionForce` / `AddForce`).
- `ColorChanger` — (пустое имя в сцене, назначение уточнить).
- `Walls` — `BackWall`, `FrontWall`, `LeftWall`, `RightWall`, `Ceiling`.
- `Plane`, `Main Camera`, `Directional Light`.

### Скрипты (`Assets/Scripts/`)

| Файл | Роль |
|------|------|
| `GameBootstrapper.cs` | Composition root: создаёт `CubeFactory`, вызывает `Initialize` у сервисов, спавнит стартовые кубы |
| `Cube.cs` | Модель куба (MonoBehaviour). Хранит `Position`, `Scale`, `SplitChance`, даёт доступ к `Rigidbody`. `[RequireComponent(Renderer, Rigidbody)]` |
| `CubeFactory.cs` | Фабрика кубов: `Instantiate` префаба, `SetActive(false)`, `Initialize(...)` |
| `InputReader.cs` | Событие `Clicked` на левый клик мыши |
| `Raycaster.cs` | Событие `CubeHit`; рейкаст по слою `Cube` |
| `CubeHitHandler.cs` | Логика попадания: `Random <= SplitChance` → `Splitter.Split` + взрыв; иначе взрыв после уничтожения |
| `Splitter.cs` | Делит куб: масштаб `/2`, шанс `/2`, кол-во `Random.Range(2, 7)` |
| `Spawner.cs` | `SpawnForStartGame` (корутина с `WaitForSeconds(0.4f)`), `Spawn`, `DestroyCube` |
| `Shifter.cs` | Позиционирование кубов: стартовый разброс и сетка 3×N при делении |
| `Exploder.cs` | `ExplodeAfterSplitCubes` (толчок от центра), `ExplodeAfterDestroyCube` (`AddExplosionForce`, сила/радиус зависят от масштаба) |

### Поток данных (клик → эффект)

1. `InputReader` ловит клик → событие `Clicked`.
2. `Raycaster` делает `Physics.Raycast` по слою `Cube` → событие `CubeHit(cube)`.
3. `CubeHitHandler.TrySplitCube` уничтожает куб через `Spawner`, затем:
   - если рандом <= `cube.SplitChance` → `Splitter.Split` → `Spawner.Spawn` → `Exploder.ExplodeAfterSplitCubes`;
   - иначе → `Exploder.ExplodeAfterDestroyCube`.

### Ключевые соглашения / особенности кода

- **Слой `Cube`** (индекс 3) задаётся в префабе `Cube.prefab`, а не в коде; рейкаст отсекается по нему (`LayerMask _cubeLayer`).
- События подписываются в `Initialize`, отписываются в `OnDestroy` (важно — не забывать).
- `Random.ColorHSV()` для цвета куба; `Random.Range` — случайность без сида.
- В коде есть опечатки (например, `UnSubcribeCubeHit`, `explosionRadiudByScle`, `decreaseChanse`) — при рефакторинге допустимо исправить, но аккуратно.

## Сборка и запуск

- Открыть проект в Unity 6.6 (6000.6.12f1), сцена `SampleScene` — `Play`.
- Игра готова к запуску из редактора; отдельная сборка/билд-настройки в `EditorBuildSettings.asset` (сцена должна быть в списке Build Settings).

## Git

- Коммиты пишутся на русском, в стиле conventional commits (`feat:`, `fix:`, `refact:`, `refact:`).
- `.gitignore` — стандартный Unity (игнорирует `Library/`, `Temp/`, `Logs/`, `UserSettings/` и т.д.).
