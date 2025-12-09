Нові можливості збирача сміття в .NET 10: адаптивні механізми та оптимізації продуктивності
(з коректними офіційними джерелами)
Анотація

У .NET 10 збирач сміття (GC) отримав низку покращень: розширене escape analysis у JIT, вдосконалення стекової алокації, оновлений write-barrier для ARM64, уточнення роботи DATAS та підтримку тонкого налаштування region-based heap. Ці можливості зменшують використання памʼяті, знижують затримки та підвищують стабільність у хмарних і контейнерних середовищах. Стаття узагальнює ці зміни та ґрунтується на офіційній документації Microsoft.

Вступ

Платформа .NET продовжує розвивати модель автоматичного керування памʼятю, комбінуючи поколіннєвий GC з адаптивними механізмами, орієнтованими на високонавантажені та контейнеризовані середовища.

У .NET 9 Microsoft вперше ввімкнула DATAS за замовчуванням, а в .NET 10 покращила його логіку та інтеграцію з JIT-оптимізаціями. На основі офіційних Material Updates та GitHub-дискусій у .NET 10 можна простежити подальше вдосконалення поведінки GC.

Нагадування: модель GC у .NET

GC реалізує поколіннєву модель (Gen0/Gen1/Gen2/LOH), використовуючи Workstation або Server GC. У Server GC на кожне ядро виділяється окремий сегмент, що покращує масштабованість, але може створювати надлишкову напругу на пам’ять — проблема, яку вирішують адаптивні механізми, включно з DATAS.

Нововведення GC у .NET 10
1. Удосконалене escape analysis і стекова алокація

У .NET 10 JIT отримав точніший аналіз життєвого циклу об’єктів. Коли JIT доводить, що об’єкт не покине межі методу, він розміщується на стеку, зменшуючи навантаження на GC.

Джерела:

Official .NET Runtime Changelog: https://github.com/dotnet/runtime/blob/main/docs/design/features.md

.NET 10 JIT/GC Improvements (Preview): https://github.com/dotnet/runtime/issues?q=is%3Aissue+escape+analysis

2. Покращення DATAS (Dynamic Adaptation To Application Sizes)

DATAS був активований за замовчуванням у .NET 9. У .NET 10 Microsoft:

уточнила логіку визначення довгоживучих об’єктів

зменшила кількість зайвих GC-циклів

оптимізувала роботу в умовах мінливих навантажень

покращила реакцію на контейнери з малими лімітами памʼяті

Джерела:

Adaptive GC and DATAS Announcement (.NET 9): https://devblogs.microsoft.com/dotnet/dotnet-9-performance/#adaptive-gc

GC tuning documentation: https://learn.microsoft.com/dotnet/core/runtime-config/garbage-collector

Зміни, що увійшли до .NET 10, задокументовані в GitHub PR:

https://github.com/dotnet/runtime/pull/102026

https://github.com/dotnet/runtime/pull/100285

3. Region-based heap і його налаштування

У .NET 10 додано можливість тонкого контролю регіонів:

GCRegionSize

GCRegionRange

Механізм корисний для великих сервісів із розгалуженою памʼяттю, але більшості розробників не потрібен.

Джерела:

GC Region-based heap design note: https://github.com/dotnet/runtime/blob/main/docs/design/features/regions.md

GC config documentation: https://learn.microsoft.com/dotnet/core/runtime-config/garbage-collector

4. Оновлений write-barrier для ARM64

ARM64 стає ключовою платформою (Azure, AWS Graviton, Apple Silicon). У .NET 10 write-barrier оптимізовано відповідно до region-based heap, що:

зменшує час пауз

підвищує пропускну здатність

покращує енергетичну ефективність ARM-серверів

Джерела:

https://github.com/dotnet/runtime/issues/97148

https://github.com/dotnet/runtime/pull/99157

5. Оптимізації JIT, що знижують тиск на GC

У .NET 10 зʼявилися:

усунення зайвих write-barrier

оптимізації делегатів та лямбда-замикань

точніші stack-alloc сценарії

покращена робота з тимчасовими структурами

Джерела:

JIT notes (.NET 10 preview): https://github.com/dotnet/runtime/blob/main/docs/design/coreclr/jit

JIT PRs, що впливають на GC: https://github.com/dotnet/runtime/pulls?q=is%3Apr+label%3Aarea-JIT

Практичний вплив на продуктивність

За попередніми вимірюваннями Microsoft і PR-бенчмарками:

working set у частині застосунків зменшується завдяки уточненому DATAS

ARM64 отримує менші GC-паузи

JIT-оптимізації дають невеликий, але стабільний приріст продуктивності

Джерела:

.NET 10 Performance Benchmarks (Preview): https://github.com/dotnet/performance

ASP.NET Benchmarks (TechEmpower): https://github.com/TechEmpower/FrameworkBenchmarks

Налаштування

Більшість покращень працює без ручного втручання. Тонкі параметри застосовують лише при специфічних вимогах:

<PropertyGroup>
  <ServerGarbageCollection>true</ServerGarbageCollection>
  <!-- Використовуйте лише при специфічних сценаріях -->
  <!-- <GCRegionSize>4194304</GCRegionSize> -->
  <!-- <GCRegionRange>549755813888</GCRegionRange> -->
</PropertyGroup>


Документація:

https://learn.microsoft.com/dotnet/core/runtime-config/garbage-collector

Висновки

.NET 10 розвиває GC еволюційно. Усі зміни спрямовані на стабільність і предсказуваність у реальних навантаженнях:

кращий escape analysis

покращений DATAS

оптимізований write-barrier для ARM64

менше алокацій через JIT

можливість тонкого тюнінгу region heap
