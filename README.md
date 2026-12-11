# Лабораторная работа № 4

## Многотабличная модель данных в EF Core: Data Annotations и Fluent API (OnModelCreating)

**Дисциплина:** Разработка приложений на платформе .NET
**Тема:** Конфигурирование модели EF Core для реляционной БД с несколькими связанными таблицами
**СУБД:** PostgreSQL 16 в Docker Compose
**Объём:** 4 академических часа + 2 часа самостоятельной работы
**Форма сдачи:** форк этого репозитория и pull request

> В репозитории уже есть `.gitignore`, `.gitattributes`, `.editorconfig` — создавать их заново не нужно. Решение (`.sln` и проекты) вы создаёте сами по §6.

---

## 1. Цель и задачи

**Цель:** научиться проектировать и настраивать многотабличную модель EF Core, осознанно выбирая между атрибутами (Data Annotations) и Fluent API в `OnModelCreating`, и подтверждать результат реальной схемой PostgreSQL и поведением приложения.

**Задачи:**

1. Развернуть PostgreSQL в Docker Compose и подключить к нему EF Core.
2. Построить модель из шести сущностей **только на соглашениях** и зафиксировать, что именно EF Core «домыслил».
3. Довести модель атрибутами и определить границу их возможностей.
4. Перенести конфигурацию в Fluent API: ключи (включая составной), индексы, связи, поведение при удалении, ограничения, конвертации, фильтры, seed-данные.
5. Проверить результат: сгенерировать SQL-схему, применить миграции, выполнить проверочные SQL-запросы и сценарии поведения.
6. Сравнить два подхода и обосновать итоговый стиль конфигурации.
7. Сдать работу через форк и pull request.

---

## 2. Предметная область: онлайн-школа

Шесть таблиц, четыре типа связей.

| Сущность | Назначение | Ключевые поля |
|---|---|---|
| `Category` | Категория курсов, **иерархия** | `Id`, `Title`, `Slug`, `ParentId` (FK на `Category`) |
| `Teacher` | Преподаватель | `Id`, `FullName`, `Email`, `HiredOn`, `Address` (owned-тип) |
| `Course` | Курс | `Id`, `Code`, `Title`, `Description`, `UnitPrice`, `Status`, `IsArchived`, `TeacherId`, `CategoryId` |
| `Student` | Студент | `Id`, `FullName`, `Email`, `BirthDate` |
| `StudentProfile` | Профиль студента, **1:1** | `StudentId` (PK = FK), `Bio`, `City` |
| `Enrollment` | Запись на курс, **M:N с полезной нагрузкой** | `StudentId` + `CourseId` (**составной PK**), `EnrolledAt`, `Progress`, `FinalGrade` |

Связи: `Category 1—N Course`, самоссылка `Category 1—N Category`, `Teacher 1—N Course`, `Student 1—N Enrollment N—1 Course`, `Student 1—1 StudentProfile`.

---

## 3. Спецификация модели (R1–R16)

Именно эти пункты превращаются в конфигурацию. В отчёте по каждому пункту нужно указать, **чем он реализован**: атрибутом или Fluent API.

| № | Требование |
|---|---|
| R1 | `Title` курса ≤ 120 символов, `FullName` ≤ 120, `Email` ≤ 256, `Slug` ≤ 80, `Description` ≤ 2000. Все обязательны, кроме `Description` |
| R2 | `Email` преподавателя и `Email` студента — **уникальные** ограничения |
| R3 | `UnitPrice` — `numeric(12,4)`; `FinalGrade` — `numeric(3,2)` |
| R4 | `CourseStatus` (`Draft/Published/Archived`) хранится **строкой**, а не числом |
| R5 | PK таблицы `Enrollments` — **составной** `(StudentId, CourseId)`; повторная запись того же студента на тот же курс невозможна |
| R6 | `Category` — самоссылающаяся иерархия, `ParentId` nullable, при удалении родителя — **RESTRICT** |
| R7 | Удаление `Student` каскадно удаляет `StudentProfile` и `Enrollment`; удаление `Course` каскадно удаляет `Enrollment`; удаление `Teacher` **запрещено**, пока есть курсы (RESTRICT); удаление `Category` обнуляет `Course.CategoryId` (SET NULL) |
| R8 | Check-ограничения: `UnitPrice >= 0`; `Progress` в диапазоне 0…100; `FinalGrade` NULL или 0…5 |
| R9 | `Enrollment.EnrolledAt` по умолчанию = текущий момент времени, заполняется БД |
| R10 | Теневое свойство `CreatedAt` (`timestamptz`) в `Enrollments`, заполняется БД при вставке |
| R11 | Мягкое удаление курсов: архивные курсы **не видны** в обычных запросах, но остаются в БД |
| R12 | `Course.Code` — альтернативный ключ (например, `CS-101`), уникальный |
| R13 | Составной индекс по `(CategoryId, Status)` |
| R14 | Seed-данные: 3 категории (одна вложенная), 2 преподавателя, 3 курса, 2 студента, 2 записи |
| R15 | Колонка `Enrollment.Progress` в БД называется `progress_percent` |
| R16 | Адрес преподавателя — owned-тип (`City`, `Street`, `Zip`), разложенный в колонки `Address_*` той же таблицы |

---

## 4. Архитектура решения и назначение проектов

### 4.1 Теория: зачем делить решение на проекты

ORM — не «магия», а слой преобразования между объектной моделью и реляционной схемой. Если этот слой «прошить» в единственный проект вместе с UI и бизнес-логикой, модель предметной области начинает зависеть от инфраструктуры хранения. Любая смена ORM или провайдера затрагивает весь код, а протестировать логику без БД невозможно.

Используется **слоистая архитектура с направленными внутрь зависимостями**:

```
EfCoreLab.Console  ──►  EfCoreLab.Data  ──►  EfCoreLab.Domain
   (точка входа)        (доступ к данным)     (модель предметной области)
```

Стрелка означает «зависит от». `Domain` не зависит ни от чего — это принцип **persistence ignorance**: классы сущностей не знают, что их когда-нибудь сохранят в базу.

Практическая выгода именно для этой лабораторной: когда на этапе 2 мы добавим атрибуты EF Core в `Domain`, это станет заметным нарушением (проект потребует ссылку на EF Core). На этапе 3 нарушение устраняется — и вы увидите компромисс между удобством атрибутов и чистотой слоёв не в теории, а в `.csproj`.

### 4.2 `EfCoreLab.Domain` — модель предметной области

**Зачем нужен:** хранит классы сущностей (`Course`, `Student`, `Enrollment`), перечисление `CourseStatus`, правила, не связанные с хранением. Здесь нет ни `DbContext`, ни строк подключения, ни миграций. Проект переиспользуется в веб-API, в консольной утилите, в тестах.

**Почему так называется:** суффикс `.Domain` — принятое в .NET обозначение слоя предметной области. Альтернативы (`.Core`, `.Models`, `.Entities`) размыты: «моделью» называют и модель EF Core, и ViewModel, а `.Core` в больших решениях часто занимают инфраструктурой. `.Domain` однозначно указывает на бизнес-сущности.

**Почему `classlib`, а не `console`:** библиотека классов компилируется в `.dll`, не имеет точки входа и не запускается сама по себе. Слой не должен «уметь запускаться» — он должен быть переиспользуемым.

Полное имя сборки — `EfCoreLab.Domain.dll`, корневой namespace — `EfCoreLab.Domain`. Совпадение имени проекта, сборки и namespace делает поиск по `using` однозначным.

### 4.3 `EfCoreLab.Data` — слой доступа к данным

**Зачем нужен:** здесь живёт `AppDbContext`, конфигурации сущностей (`IEntityTypeConfiguration<T>`), папка `Migrations/`, фабрика для design-time. Всё, что связано с EF Core и PostgreSQL, локализовано в одном месте: при смене провайдера правится один `.csproj` и одна строка `UseNpgsql`.

Строка подключения не зашита в код: она читается из `appsettings.json` через `AppConfig`, поэтому один и тот же бинарник запускается на разных стендах без пересборки.

**Почему так называется:** `.Data` — общепринятое имя инфраструктурного слоя хранения (Data Access Layer). Аббревиатура `.DAL` ухудшает читаемость и плохо сочетается с соглашением об именах namespace.

**Почему отдельный проект, а не папка в `Console`:** миграции — версионируемая часть решения, которая коммитится и ревьюится отдельно от UI. Кроме того, `dotnet ef` разделяет `--project` (где `DbContext` и миграции) и `--startup-project` (где точка входа), и разделение проектов делает это явным.

### 4.4 `EfCoreLab.Console` — точка входа

**Зачем нужен:** запускает проверочные сценарии, печатает SQL-лог, демонстрирует поведение модели. Команде `dotnet ef` нужен **исполняемый** проект, из которого можно получить конфигурацию приложения, — поэтому `Console` выступает в роли `--startup-project`.

**Почему так называется:** `.Console` прямо указывает на тип приложения (`dotnet new console`) и на то, что это не production-сервис, а средство проверки. В реальном проекте на этом месте был бы `.Web` или `.Api`.

**Почему не тестовый проект:** в учебной работе важно **увидеть** SQL-лог и текст исключения провайдера. Консоль делает это нагляднее. При этом `AppDbContextFactory` создаётся всё равно, поэтому переход на xUnit в будущем не потребует переделки.

### 4.5 Почему `src/` и почему три проекта

**`src/`** — соглашение крупных .NET-репозиториев: исходный код в `src/`, тесты в `tests/`, документация в `docs/`. Это позволяет добавить `tests/` и `docs/` без перестройки структуры.

**Три проекта вместо одного** — каждый отвечает на свой вопрос: «что за данные?» (`Domain`), «как они хранятся?» (`Data`), «как это запустить и проверить?» (`Console`). В одном проекте эти вопросы смешиваются, и любое изменение схемы требует пересборки всего.

### 4.6 Итоговая структура

```
EfCoreLab/
├─ appsettings.json          конфигурация подключения
├─ docker-compose.yml
├─ global.json               фиксация версии SDK
├─ Directory.Packages.props  версии NuGet-пакетов (CPM)
├─ .gitignore                уже в репозитории
├─ .gitattributes            уже в репозитории
├─ .editorconfig             уже в репозитории
├─ README.md
├─ EfCoreLab.sln
├─ .github/workflows/ci.yml  CI: форматирование и тесты
├─ .config/dotnet-tools.json локальные инструменты (dotnet-ef)
├─ tests/
│  ├─ EfCoreLab.Tests.Unit/          unit-тесты модели
│  └─ EfCoreLab.Tests.Integration/   тесты на Testcontainers
├─ docs/
│  ├─ report.md
│  ├─ final-schema.sql
│  └─ img/
└─ src/
   ├─ EfCoreLab.Domain/      сущности
   ├─ EfCoreLab.Data/        DbContext, конфигурации, миграции
   └─ EfCoreLab.Console/     сценарии проверки
```

---

## 5. Требования к окружению

- **.NET SDK 8.0 или новее** (обязательно: `DateOnly` поддерживается EF Core 8+);
- **Docker Desktop** (Windows/macOS) или Docker Engine + Compose v2 (Linux);
- EF Core **8.0.x** и `Npgsql.EntityFrameworkCore.PostgreSQL` **8.0.x** — одной линейки;
- инструмент `dotnet-ef`;
- Git и аккаунт GitHub.

### Шаг 5.1. Проверить окружение

```powershell
dotnet --version
docker --version
docker compose version
git --version
dotnet tool list --global
```

**Ожидаемо:** SDK ≥ 8.0, Docker отвечает, `docker compose version` печатает v2.x.

### Шаг 5.2. Подготовить `dotnet-ef`

В репозитории лежит локальный манифест инструментов `.config/dotnet-tools.json`: он фиксирует версию `dotnet-ef`. После клонирования достаточно выполнить:

```powershell
dotnet tool restore
dotnet ef --version
```

`dotnet tool restore` ставит инструмент из манифеста, но версию берёт из репозитория — так у вас и в CI одна версия. Глобальная установка (`dotnet tool install --global dotnet-ef`) не нужна; подробнее — в разделе 19.

> **Теория.** `dotnet ef` — отдельная утилита, а не часть SDK. Она загружает вашу сборку, находит `DbContext`, строит модель в режиме design-time и генерирует код миграций. Поэтому ей нужны пакет `Microsoft.EntityFrameworkCore.Design` в проекте и способ создать `DbContext` без запуска приложения.

---

## 6. Работа с репозиторием: форк, ветка, подготовка окружения

### 6.1 Теория: форк, `origin`, `upstream`, pull request

У преподавателя есть **репозиторий-шаблон** — тот, который вы сейчас читаете. Прав записи в него у студента нет: проверяемый код не должен попадать в общий репозиторий в обход проверки.

**Форк** — полная копия репозитория в вашем аккаунте GitHub: своя история, свои ветки, свои права. Форк — не ветка: ветка живёт внутри одного репозитория, форк — отдельный репозиторий со ссылкой на исходный.

Два remote-адреса, которые нужно различать:

- **`origin`** — ваш форк. Сюда вы пушите, права записи полные.
- **`upstream`** — репозиторий преподавателя. Отсюда только читаете (`git fetch upstream`).

**Pull request (запрос на слияние)** — предложение слить ветку из вашего форка в ветку репозитория преподавателя. PR не копирует файлы: он ссылается на коммиты в форке. Отсюда два свойства:

1. PR — **живой объект**. Любой новый коммит в ту же ветку автоматически появляется в открытом PR. Замечания исправляются новыми коммитами, а не пересозданием PR.
2. PR — **артефакт проверки**. В нём видны diff, история коммитов и обсуждение. Поэтому сдача идёт через PR, а не архивом: видно не только результат, но и ход работы.

### Шаг 6.1. Создать форк через веб-интерфейс

1. Откройте ссылку на этот репозиторий-шаблон.
2. Войдите в GitHub **под своим** аккаунтом (не под чужим, не в режиме инкогнито).
3. Нажмите кнопку **Fork** в правом верхнем углу.
4. На странице **Create a new fork** проверьте поля:
   - **Owner** — ваш личный аккаунт (не организация);
   - **Repository name** — оставьте исходное;
   - **Description** — можно пустым;
   - флажок **Copy the `main` branch only** — оставьте включённым.
5. Нажмите **Create fork**.
6. **Проверка.** Под названием должна быть подпись `forked from <организация>/<репозиторий>`. В списке веток — только `main`. Адрес начинается с `https://github.com/<ваш-логин>/`.
7. Скопируйте URL форка: **Code** → **HTTPS** → значок копирования.

> Если кнопки **Fork** нет — вы не авторизованы или открыли не тот репозиторий. Если форк уже существует с прошлого семестра, удалите старый (**Settings** → **Delete this repository**) и создайте новый, чтобы не тащить чужую историю.

### Шаг 6.2. Клонировать форк и подключить `upstream`

```powershell
git clone https://github.com/<ваш-логин>/<репозиторий>.git
cd <репозиторий>
git remote add upstream https://github.com/<организация-преподавателя>/<репозиторий>.git
git remote -v
```

**Ожидаемо** — четыре строки: две на `origin` (ваш форк) и две на `upstream` (репозиторий преподавателя).

**Разбор ошибок:**

| Сообщение | Причина | Решение |
|---|---|---|
| `repository not found` | опечатка в URL или форк не создан | вернуться к шагу 6.1 |
| `Permission denied (publickey)` | выбран SSH-адрес, ключ не настроен | использовать HTTPS-URL |
| `remote upstream already exists` | remote добавлен ранее | `git remote set-url upstream <URL>` |

### Шаг 6.3. Создать рабочую ветку

```powershell
git switch -c lab4/<фамилия-латиницей>
git branch --show-current
```

**Ожидаемо:** `lab4/ivanov` (ваша фамилия). Нижний регистр, дефис вместо пробела, без кириллицы.

**Почему не работаем в `main`:** PR сравнивает вашу ветку с `main` репозитория преподавателя. Если коммитить прямо в `main` форка, GitHub не предложит создать PR — сравнивать будет нечего.

### Шаг 6.4. Проверить `.gitignore`

Файл уже есть в шаблоне. Убедитесь, что артефакты сборки не попадут в индекс:

```powershell
git status
```

**Ожидаемо:** в списке нет `bin/`, `obj/`, `.vs/`.

### Шаг 6.5. Создать структуру решения

```powershell
dotnet new sln -n EfCoreLab
dotnet new classlib -o src/EfCoreLab.Domain -f net8.0
dotnet new classlib -o src/EfCoreLab.Data   -f net8.0
dotnet new console  -o src/EfCoreLab.Console -f net8.0

dotnet sln add src/EfCoreLab.Domain src/EfCoreLab.Data src/EfCoreLab.Console
dotnet add src/EfCoreLab.Data reference src/EfCoreLab.Domain
dotnet add src/EfCoreLab.Console reference src/EfCoreLab.Data

dotnet sln add tests/EfCoreLab.Tests.Unit tests/EfCoreLab.Tests.Integration
```

Удалите шаблонные `Class1.cs` из обоих classlib-проектов.

Каркасы тестов уже лежат в `tests/` и ссылаются на `src/EfCoreLab.Data`, поэтому в решение они добавляются после создания src-проектов. До этого шага тестовые проекты не собираются — это ожидаемо.

### Шаг 6.6. Установить пакеты

```powershell
dotnet add src/EfCoreLab.Data package Npgsql.EntityFrameworkCore.PostgreSQL --version 8.0.*
dotnet add src/EfCoreLab.Data package Microsoft.EntityFrameworkCore.Design --version 8.0.*
dotnet add src/EfCoreLab.Data package Microsoft.Extensions.Configuration.Json --version 8.0.*
dotnet add src/EfCoreLab.Data package Microsoft.Extensions.Configuration.EnvironmentVariables --version 8.0.*
dotnet add src/EfCoreLab.Console package Microsoft.EntityFrameworkCore.Design --version 8.0.*
```

### Шаг 6.7. Централизовать версии пакетов (CPM)

К этому моменту версии заданы в четырёх `.csproj`: `Data`, `Console` и два тестовых проекта. Один и тот же `Microsoft.EntityFrameworkCore.Design` указан дважды, и версии легко рассинхронизировать. CPM (Central Package Management) переносит их в один файл.

Создайте `Directory.Packages.props` в корне решения:

```xml
<Project>
  <PropertyGroup>
    <ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>
  </PropertyGroup>

  <ItemGroup>
    <PackageVersion Include="Npgsql.EntityFrameworkCore.PostgreSQL" Version="8.0.11" />
    <PackageVersion Include="Microsoft.EntityFrameworkCore.Design" Version="8.0.11" />
    <PackageVersion Include="Microsoft.EntityFrameworkCore.Abstractions" Version="8.0.11" />
    <PackageVersion Include="Microsoft.Extensions.Configuration.Json" Version="8.0.11" />
    <PackageVersion Include="Microsoft.Extensions.Configuration.EnvironmentVariables" Version="8.0.11" />
    <PackageVersion Include="Microsoft.NET.Test.Sdk" Version="17.11.1" />
    <PackageVersion Include="xunit" Version="2.9.2" />
    <PackageVersion Include="xunit.runner.visualstudio" Version="2.8.2" />
    <PackageVersion Include="Testcontainers.PostgreSql" Version="3.10.0" />
  </ItemGroup>
</Project>
```

Уберите атрибут `Version` из всех `PackageReference`. Например, `src/EfCoreLab.Data/EfCoreLab.Data.csproj`:

```xml
<ItemGroup>
  <PackageReference Include="Npgsql.EntityFrameworkCore.PostgreSQL" />
  <PackageReference Include="Microsoft.EntityFrameworkCore.Design" />
  <PackageReference Include="Microsoft.Extensions.Configuration.Json" />
  <PackageReference Include="Microsoft.Extensions.Configuration.EnvironmentVariables" />
</ItemGroup>
```

Те же правки — в `EfCoreLab.Console.csproj`, `EfCoreLab.Tests.Unit.csproj`, `EfCoreLab.Tests.Integration.csproj`.

```powershell
dotnet restore
dotnet list package
```

**Ожидаемо:** restore проходит без NU1008, `dotnet list package` показывает версии из `Directory.Packages.props`.

> Версии в props должны совпадать с фактически установленными. Если `dotnet add package ... --version 8.0.*` поставил более новую 8.0.x, перенесите в props именно её — иначе restore выполнит понижение.

Дальнейшие правила:

- `dotnet add package X --version Y` больше не принимается: сначала добавьте `<PackageVersion>`, затем `dotnet add package X` без версии;
- обновление версии — правка одной строки в `Directory.Packages.props`;
- пакет, забытый в props, даёт ошибку NU1008 при restore — это защита от версий «по месту».

---

## 7. PostgreSQL в Docker Compose

### 7.1 Теория: зачем контейнер

СУБД в контейнере решает три учебные проблемы: **воспроизводимость** (у всех один PostgreSQL 16), **изоляцию** (локальная установка не конфликтует с другими проектами) и **чистый старт** (удалить том — получить пустую БД за секунды).

`docker-compose.yml` описывает сервисы декларативно. `docker compose up -d` создаёт контейнер, `docker compose down` останавливает и удаляет его, **сохраняя данные** в именованном томе. `docker compose down -v` удаляет и том — **необратимо**.

`ports: "5432:5432"` публикует порт контейнера на хост. `Host=localhost` в строке подключения означает хост-машину, а не контейнер.

### Шаг 7.1. Создать `docker-compose.yml` в корне репозитория

```yaml
services:
  postgres:
    image: postgres:16-alpine
    container_name: efcorelab-postgres
    environment:
      POSTGRES_DB: efcorelab
      POSTGRES_USER: lab
      POSTGRES_PASSWORD: lab
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U lab -d efcorelab"]
      interval: 5s
      timeout: 5s
      retries: 10

volumes:
  pgdata:
```

**Разбор параметров:**

- `postgres:16-alpine` — мажорная версия фиксируется: схема и функции различаются между версиями;
- `POSTGRES_DB/USER/PASSWORD` — при первом старте образ создаёт БД и роль. Пароль `lab` — **только для локальной учебной БД**;
- `pgdata` — именованный том; данные переживают `down` и удаляются только через `down -v`;
- `healthcheck` — контейнер считается готовым, когда `pg_isready` отвечает. Без него первый запуск миграции может упасть с «connection refused»: PostgreSQL поднимается дольше, чем Docker сообщает о старте.

### Шаг 7.2. Запустить и проверить

```powershell
docker compose up -d
docker compose ps
```

**Ожидаемо:** статус `Up (healthy)`. Если `starting` — подождите и повторите.

При проблемах: `docker compose logs postgres`.

### Шаг 7.3. Подключиться к БД вручную

```powershell
docker compose exec postgres psql -U lab -d efcorelab -c "SELECT version();"
```

**Ожидаемо:** строка с `PostgreSQL 16.x`.

Интерактивная сессия: `docker compose exec postgres psql -U lab -d efcorelab`, выход — `\q`.

> **Теория.** В `psql` имена объектов, созданных EF Core, **чувствительны к регистру**: EF генерирует `"Courses"`, `"Title"` в кавычках, а PostgreSQL без кавычек приводит идентификаторы к нижнему регистру. Поэтому `SELECT * FROM Courses;` завершится ошибкой «relation does not exist», а `SELECT * FROM "Courses";` — сработает.

### Шаг 7.4. Конфликт порта

Если 5432 занят, измените публикацию на `"5433:5432"` **и** значение `Port` в строке подключения в `appsettings.json`. Внутри контейнера порт остаётся 5432.

### Шаг 7.5. Остановка и очистка

```powershell
docker compose stop      # остановить, данные сохранить
docker compose down      # удалить контейнер, данные сохранить
docker compose down -v   # удалить контейнер И данные (необратимо)
```

---

## 8. Этап 1. Модель «на соглашениях»

### 8.1 Теория: что такое модель EF Core и откуда берутся соглашения

Классы сущностей — это ещё не модель. **Модель EF Core** — набор метаданных: типы сущностей, их свойства, ключи, индексы, навигации, внешние ключи, поведение при удалении, стратегии генерации значений. Модель строится один раз для комбинации «тип контекста + провайдер + параметры» и затем **кэшируется**. `OnModelCreating` не вызывается на каждый `new AppDbContext()`: конфигурация не может зависеть от данных, доступных только во время выполнения.

Конфигурация собирается из трёх источников, и порядок применения определяет приоритет:

1. **Соглашения** — встроенные правила EF Core: «свойство `Id` — первичный ключ», «навигация + свойство `<Имя>Id` — внешний ключ», «`string` без ограничений — `text`».
2. **Data Annotations** — атрибуты на свойствах и классах.
3. **Fluent API** — код в `OnModelCreating`, выполняется последним и **перекрывает** всё предыдущее.

После `OnModelCreating` EF Core ещё раз прогоняет **финализирующие соглашения** — например, автоматически создаёт индексы по столбцам внешних ключей. Поэтому в схеме могут появиться индексы, которые вы не объявляли: это работа соглашений.

Ключевые соглашения для PostgreSQL:

| Аспект | Соглашение |
|---|---|
| Имя таблицы | имя `DbSet`-свойства, иначе имя класса |
| Имя колонки | имя свойства (в PostgreSQL — в кавычках, с сохранением регистра) |
| Первичный ключ | свойство `Id` или `<ИмяТипа>Id` |
| Внешний ключ | `<Навигация>Id` или `<ОсновнойТип>Id` |
| Обязательность | по nullable-контексту C# (`string` без `?` → `NOT NULL`) |
| `string` | `text`, без ограничения длины |
| `decimal` | `numeric` **без** precision/scale |
| `enum` | `integer` |
| `byte` | `smallint` (в PostgreSQL нет 1-байтового целого) |
| `DateTime` | `timestamp with time zone` |
| `int` PK | `integer GENERATED BY DEFAULT AS IDENTITY` |
| Удаление, обязательная связь | `CASCADE` |
| Удаление, необязательная связь | `NO ACTION` в БД + обнуление в памяти (`ClientSetNull`) |

### Шаг 8.1. Доменный слой

`src/EfCoreLab.Domain/CourseStatus.cs`

```csharp
namespace EfCoreLab.Domain;

public enum CourseStatus
{
    Draft = 0,
    Published = 1,
    Archived = 2
}
```

`src/EfCoreLab.Domain/Entities.cs` — для компактности один файл (в реальном проекте — по файлу на сущность):

```csharp
#nullable enable
namespace EfCoreLab.Domain;

public class Category
{
    public int Id { get; set; }
    public string Title { get; set; } = null!;
    public string Slug { get; set; } = null!;
    public int? ParentId { get; set; }
    public Category? Parent { get; set; }
    public ICollection<Category> Children { get; set; } = new List<Category>();
    public ICollection<Course> Courses { get; set; } = new List<Course>();
}

public class Address
{
    public string? City { get; set; }
    public string? Street { get; set; }
    public string? Zip { get; set; }
}

public class Teacher
{
    public int Id { get; set; }
    public string FullName { get; set; } = null!;
    public string Email { get; set; } = null!;
    public DateOnly HiredOn { get; set; }
    public Address? Address { get; set; }
    public ICollection<Course> Courses { get; set; } = new List<Course>();
}

public class Course
{
    public int Id { get; set; }
    public string Code { get; set; } = null!;
    public string Title { get; set; } = null!;
    public string? Description { get; set; }
    public decimal UnitPrice { get; set; }
    public CourseStatus Status { get; set; }
    public bool IsArchived { get; set; }
    public int TeacherId { get; set; }
    public Teacher Teacher { get; set; } = null!;
    public int? CategoryId { get; set; }
    public Category? Category { get; set; }
    public ICollection<Enrollment> Enrollments { get; set; } = new List<Enrollment>();
    public string DisplayName => $"{Code} — {Title}";
}

public class Student
{
    public int Id { get; set; }
    public string FullName { get; set; } = null!;
    public string Email { get; set; } = null!;
    public DateOnly? BirthDate { get; set; }
    public StudentProfile? Profile { get; set; }
    public ICollection<Enrollment> Enrollments { get; set; } = new List<Enrollment>();
}

public class StudentProfile
{
    public int Id { get; set; }
    public int StudentId { get; set; }
    public Student Student { get; set; } = null!;
    public string? Bio { get; set; }
    public string? City { get; set; }
}

public class Enrollment
{
    public int Id { get; set; }
    public int StudentId { get; set; }
    public Student Student { get; set; } = null!;
    public int CourseId { get; set; }
    public Course Course { get; set; } = null!;
    public DateTime EnrolledAt { get; set; }
    public byte Progress { get; set; }
    public decimal? FinalGrade { get; set; }
}
```

> На этом этапе у `Enrollment` и `StudentProfile` есть суррогатный `Id`. Это позволяет модели собраться без единой настройки — ровно то, что нужно для демонстрации соглашений. Составной ключ появится на этапе 3.

### Шаг 8.2. Конфигурация подключения

`appsettings.json` в **корне решения**:

```json
{
  "ConnectionStrings": {
    "Postgres": "Host=localhost;Port=5432;Database=efcorelab;Username=lab;Password=lab"
  }
}
```

Пароль `lab` допустим **только** для локальной учебной БД. В реальном проекте строка подключения не коммитится, а переопределяется через `dotnet user-secrets` или переменную окружения `ConnectionStrings__Postgres`.

> **Теория.** Конфигурация выносится из кода по трём причинам: значение зависит от окружения, меняется без пересборки и не должно попадать в систему контроля версий в виде секрета. Порядок источников в `ConfigurationBuilder` задаёт приоритет: побеждает добавленный последним. Поэтому JSON — базовый уровень, переменные окружения — переопределение. Секция `ConnectionStrings` читается методом `GetConnectionString("Postgres")`, который обращается к ключу `ConnectionStrings:Postgres` (в переменных окружения — `ConnectionStrings__Postgres`, двоеточие заменяется двойным подчёркиванием).

`src/EfCoreLab.Data/AppConfig.cs`:

```csharp
using Microsoft.Extensions.Configuration;

namespace EfCoreLab.Data;

public static class AppConfig
{
    private static readonly Lazy<IConfigurationRoot> Configuration = new(BuildConfiguration);

    public static string ConnectionString =>
        Configuration.Value.GetConnectionString("Postgres")
        ?? throw new InvalidOperationException(
            "В appsettings.json не найдена строка подключения ConnectionStrings:Postgres");

    private static IConfigurationRoot BuildConfiguration()
    {
        var basePath = FindProjectDirectory();

        return new ConfigurationBuilder()
            .SetBasePath(basePath)
            .AddJsonFile("appsettings.json", optional: false, reloadOnChange: false)
            .AddEnvironmentVariables()
            .Build();
    }

    private static string FindProjectDirectory()
    {
        foreach (var start in new[] { Directory.GetCurrentDirectory(), AppContext.BaseDirectory })
        {
            var dir = new DirectoryInfo(start);
            while (dir is not null)
            {
                if (File.Exists(Path.Combine(dir.FullName, "appsettings.json")))
                    return dir.FullName;
                dir = dir.Parent;
            }
        }

        throw new FileNotFoundException(
            "appsettings.json не найден. Файл должен лежать в корне решения либо быть скопирован в каталог сборки.");
    }
}
```

**Почему поиск, а не просто `Directory.GetCurrentDirectory()`:** `dotnet ef` и `dotnet run` запускают сборку с разным рабочим каталогом (`AppContext.BaseDirectory` при design-time может указывать на каталог инструментов). Обход вверх от обоих стартовых каталогов делает конфигурацию независимой от того, откуда вызвана команда.

Чтобы файл из корня попадал в каталог сборки, добавьте в `src/EfCoreLab.Console/EfCoreLab.Console.csproj`:

```xml
<ItemGroup>
  <None Include="..\..\appsettings.json" Link="appsettings.json">
    <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
  </None>
</ItemGroup>
```

### Шаг 8.3. Минимальный `DbContext`

`src/EfCoreLab.Data/AppDbContext.cs`

```csharp
using EfCoreLab.Domain;
using Microsoft.EntityFrameworkCore;

namespace EfCoreLab.Data;

public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }

    public DbSet<Category> Categories => Set<Category>();
    public DbSet<Teacher> Teachers => Set<Teacher>();
    public DbSet<Course> Courses => Set<Course>();
    public DbSet<Student> Students => Set<Student>();
    public DbSet<StudentProfile> StudentProfiles => Set<StudentProfile>();
    public DbSet<Enrollment> Enrollments => Set<Enrollment>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);
        // Этап 1: конфигурации нет вообще
    }
}
```

**Почему `DbSet<T> X => Set<T>()`, а не `{ get; set; }`:** свойство только для чтения исключает случайную подмену `DbSet`, а `Set<T>()` возвращает тот же экземпляр из контекста. На соглашения это не влияет — имя таблицы берётся из имени свойства в обоих случаях.

### Шаг 8.4. Фабрика для design-time

`src/EfCoreLab.Data/AppDbContextFactory.cs`

```csharp
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Design;

namespace EfCoreLab.Data;

public sealed class AppDbContextFactory : IDesignTimeDbContextFactory<AppDbContext>
{
    public AppDbContext CreateDbContext(string[] args)
    {
        var options = new DbContextOptionsBuilder<AppDbContext>()
            .UseNpgsql(AppConfig.ConnectionString)
            .Options;
        return new AppDbContext(options);
    }
}
```

**Почему она нужна.** `dotnet ef` работает вне запуска приложения. В ASP.NET Core контекст находится через `Program.cs` и DI, а в консольном приложении искать нечего — фабрика даёт утилите явный способ создать контекст. Строку подключения фабрика не хранит: она берёт её из `AppConfig`, то есть из того же источника, что и runtime. Это гарантирует, что миграции применяются к той же БД, к которой подключается приложение.

### Шаг 8.5. Сборка и первая миграция

```powershell
dotnet build
dotnet ef migrations add Step1_Conventions --project src/EfCoreLab.Data --startup-project src/EfCoreLab.Console
dotnet ef migrations script --project src/EfCoreLab.Data --startup-project src/EfCoreLab.Console -o step1-schema.sql
```

**Ожидаемо:** в `src/EfCoreLab.Data/Migrations/` появились три файла (`<timestamp>_Step1_Conventions.cs`, `.Designer.cs`, `AppDbContextModelSnapshot.cs`), в корне — `step1-schema.sql`.

### Шаг 8.6. Заполнить таблицу расхождений

Откройте `step1-schema.sql` и заполните таблицу **фактическими** значениями из `CREATE TABLE`. Сверьтесь с ожидаемым результатом:

| Проверка | По спецификации | Фактически после соглашений |
|---|---|---|
| Строковые колонки | `character varying(n)` (R1) | `text` |
| `UnitPrice` | `numeric(12,4)` (R3) | `numeric` без ограничений |
| `FinalGrade` | `numeric(3,2)` (R3) | `numeric` без ограничений |
| `Status` | строка (R4) | `integer` |
| `Progress` | 0…100 (R8) | `smallint`, без ограничения |
| `Email` | уникальный (R2) | обычная колонка |
| `Code` | уникальный (R12) | обычная колонка |
| Индекс `(CategoryId, Status)` | есть (R13) | нет |
| PK `Enrollments` | `(StudentId, CourseId)` (R5) | `Id` |
| PK `StudentProfiles` | `StudentId` | `Id` |
| `Student → Enrollments` | CASCADE (R7) | CASCADE — совпало |
| `Course → Enrollments` | CASCADE (R7) | CASCADE — совпало |
| `Teacher → Courses` | RESTRICT (R7) | CASCADE — не то |
| `Category → Courses` | SET NULL (R7) | NO ACTION |
| `Category → Category` | RESTRICT (R6) | NO ACTION |
| Check-ограничения | 3 шт. (R8) | нет |
| `EnrolledAt` default | есть (R9) | нет |
| `CreatedAt` | есть (R10) | нет |
| Seed-данные | есть (R14) | нет |
| Фильтр архивных | есть (R11) | нет |

**Точка контроля 1.** Объясните в отчёте (3–5 предложений) на конкретных примерах из вашей схемы: почему строки стали `text`, почему `decimal` потерял точность, почему `Teacher → Courses` получил CASCADE, хотя нужен RESTRICT, и откуда в схеме взялись индексы по столбцам внешних ключей, которых вы не объявляли.

---

## 9. Этап 2. Data Annotations

### 9.1 Теория: что такое атрибуты и где их предел

**Data Annotations** — атрибуты из `System.ComponentModel.DataAnnotations` и `System.ComponentModel.DataAnnotations.Schema`. Исторически они создавались для валидации моделей в ASP.NET, а EF Core переиспользовал их как декларативный способ настройки.

**Читаются EF Core** (влияют на схему): `[Key]`, `[Required]`, `[MaxLength]`/`[StringLength]`, `[Column(TypeName)]`, `[Table]`, `[Column]`, `[ForeignKey]`, `[NotMapped]`, `[InverseProperty]`, `[Timestamp]`, `[ConcurrencyCheck]`, а также EF-специфичные `[Index]`, `[Precision]`, `[Comment]` из namespace `Microsoft.EntityFrameworkCore`.

**Игнорируются EF Core** (только валидация/UI): `[Range]`, `[EmailAddress]`, `[RegularExpression]`, `[Compare]`, `[Display]`, `[DataType]`. Частая ошибка — поставить `[Range(0, 100)]` на `Progress` и ждать check-ограничения: EF Core такой атрибут не читает, ограничение в БД не появится.

**Три врождённых ограничения подхода:**

1. **Только локальные настройки.** Атрибут висит на одном свойстве или классе. Составной ключ, поведение при удалении, глобальный фильтр, seed-данные, составной индекс — выразить нечем.
2. **Нет условной логики.** Атрибуты статичны.
3. **Протечка инфраструктуры в домен.** Атрибуты EF Core требуют ссылки на EF Core из проекта `Domain`, что нарушает persistence ignorance.

Третье ограничение мы сейчас сознательно нарушим, чтобы увидеть его цену, а на этапе 3 устраним.

### Шаг 9.1. Добавить ссылку на EF Core в `Domain`

```powershell
dotnet add src/EfCoreLab.Domain package Microsoft.EntityFrameworkCore.Abstractions
```

Версия берётся из `Directory.Packages.props` (шаг 6.7): при включённом CPM флаг `--version` не принимается. Пакет `Abstractions` содержит только атрибуты и интерфейсы метаданных — без провайдера и `DbContext`. Но сам факт ссылки означает: доменный проект знает о существовании EF Core.

### Шаг 9.2. Применить атрибуты

```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
using Microsoft.EntityFrameworkCore;
```

`Category`:

```csharp
[Table("Categories")]
[Comment("Иерархический справочник категорий курсов")]
public class Category
{
    [Key]
    public int Id { get; set; }

    [Required, MaxLength(80)]
    public string Title { get; set; } = null!;

    [Required, MaxLength(80)]
    public string Slug { get; set; } = null!;

    public int? ParentId { get; set; }
    public Category? Parent { get; set; }
    public ICollection<Category> Children { get; set; } = new List<Category>();
    public ICollection<Course> Courses { get; set; } = new List<Course>();
}
```

`Teacher`:

```csharp
public class Teacher
{
    public int Id { get; set; }

    [Required, MaxLength(120)]
    public string FullName { get; set; } = null!;

    [Required, MaxLength(256)]
    [EmailAddress]                                    // валидация, EF игнорирует
    [Index(nameof(Email), IsUnique = true, Name = "UX_Teachers_Email")]
    public string Email { get; set; } = null!;

    [Column(TypeName = "date")]
    public DateOnly HiredOn { get; set; }

    public Address? Address { get; set; }
    public ICollection<Course> Courses { get; set; } = new List<Course>();
}
```

`Course`:

```csharp
public class Course
{
    public int Id { get; set; }

    [Required, MaxLength(16)]
    public string Code { get; set; } = null!;

    [Required, MaxLength(150)]
    public string Title { get; set; } = null!;

    [MaxLength(2000)]
    public string? Description { get; set; }

    [Precision(12, 4)]
    public decimal UnitPrice { get; set; }

    public CourseStatus Status { get; set; }
    public bool IsArchived { get; set; }

    public int TeacherId { get; set; }
    public Teacher Teacher { get; set; } = null!;

    public int? CategoryId { get; set; }
    public Category? Category { get; set; }

    public ICollection<Enrollment> Enrollments { get; set; } = new List<Enrollment>();

    [NotMapped]
    public string DisplayName => $"{Code} — {Title}";
}
```

`Student`:

```csharp
public class Student
{
    public int Id { get; set; }

    [Required, MaxLength(120)]
    public string FullName { get; set; } = null!;

    [Required, MaxLength(256)]
    [Index(nameof(Email), IsUnique = true, Name = "UX_Students_Email")]
    public string Email { get; set; } = null!;

    [Column(TypeName = "date")]
    public DateOnly? BirthDate { get; set; }

    public StudentProfile? Profile { get; set; }
    public ICollection<Enrollment> Enrollments { get; set; } = new List<Enrollment>();
}
```

`StudentProfile`:

```csharp
public class StudentProfile
{
    public int Id { get; set; }

    [ForeignKey(nameof(Student))]
    public int StudentId { get; set; }

    public Student Student { get; set; } = null!;

    [MaxLength(1000)] public string? Bio { get; set; }
    [MaxLength(120)]  public string? City { get; set; }
}
```

`Enrollment`:

```csharp
public class Enrollment
{
    public int Id { get; set; }

    public int StudentId { get; set; }
    public Student Student { get; set; } = null!;

    public int CourseId { get; set; }
    public Course Course { get; set; } = null!;

    public DateTime EnrolledAt { get; set; }
    public byte Progress { get; set; }

    [Precision(3, 2)]
    public decimal? FinalGrade { get; set; }
}
```

### Шаг 9.3. Миграция и сравнение

```powershell
dotnet build
dotnet ef migrations add Step2_Annotations --project src/EfCoreLab.Data --startup-project src/EfCoreLab.Console
dotnet ef migrations script Step1_Conventions Step2_Annotations --project src/EfCoreLab.Data --startup-project src/EfCoreLab.Console -o step2-diff.sql
```

Команда с двумя аргументами генерирует скрипт **разницы** между миграциями — так виднее, что именно поменял этап 2.

**Ожидаемо в diff:** `text` → `character varying(n)`, `numeric` → `numeric(12,4)` и `numeric(3,2)`, появились два уникальных индекса, колонка `DisplayName` отсутствует.

### Шаг 9.4. Зафиксировать границу возможностей

Заполните список: **какие пункты спецификации атрибутами выразить нельзя** (минимум пять). Сверьтесь с ожидаемым ответом:

- R5 составной PK — нельзя: нет способа объявить ключ из двух свойств;
- R6, R7 поведение при удалении (`RESTRICT`, `SET NULL`) — нельзя: атрибута нет;
- R8 check-ограничения — нельзя: `[Range]` EF Core игнорирует;
- R9, R10 значения по умолчанию и теневое свойство — нельзя;
- R11 глобальный фильтр — нельзя;
- R12 альтернативный ключ — нельзя;
- R13 составной индекс — нельзя: `[Index]` вешается на одно свойство;
- R14 seed-данные — нельзя;
- R16 настройка колонок owned-типа — нельзя;
- R4 конвертация enum в строку — нельзя.

**Точка контроля 2.** Вывод для отчёта: атрибуты закрывают примерно половину требований, удобны для локальных настроек свойства, но принципиально не описывают **отношения и поведение БД**.

---

## 10. Этап 3. Fluent API и `OnModelCreating`

### 10.1 Теория: как устроен Fluent API

`OnModelCreating(ModelBuilder)` — единственная точка, где конфигурация описывается кодом. Внутри доступны:

| API | Назначение |
|---|---|
| `Entity<T>()` | получить `EntityTypeBuilder<T>` |
| `ApplyConfiguration(config)` | применить одну конфигурацию |
| `ApplyConfigurationsFromAssembly(asm)` | найти и применить **все** `IEntityTypeConfiguration<T>` в сборке |
| `Owned<T>()` | зарегистрировать owned-тип |

`EntityTypeBuilder<T>` даёт полный набор операций: `ToTable`, `HasKey`, `HasAlternateKey`, `Property`, `HasIndex`, `HasOne/WithMany/HasForeignKey`, `HasQueryFilter`, `HasData`, `Ignore`, `OwnsOne`, `HasDiscriminator`.

**`IEntityTypeConfiguration<T>`** — интерфейс с единственным методом `Configure(EntityTypeBuilder<T>)`. Класс-конфигурация на сущность разгружает `OnModelCreating`, локализует настройки одной таблицы в одном файле и позволяет применять их выборочно. `ApplyConfigurationsFromAssembly` находит такие классы рефлексией — новый класс достаточно создать, регистрировать вручную не нужно.

**`ConfigureConventions`** — метод, задающий значения по умолчанию **на уровне соглашений**. Выполняется раньше `OnModelCreating`, поэтому любая явная настройка его перекрывает.

**Теневое свойство** — свойство, которого нет в C#-классе, но которое есть в модели и в таблице. Значение хранится в `ChangeTracker` и доступно через `Entry(entity).Property<T>("Имя").CurrentValue`. Применяется для служебных полей (`CreatedAt`, `UpdatedAt`, `TenantId`), которые не должны засорять доменный класс.

**Глобальный фильтр запросов (`HasQueryFilter`)** — выражение, которое EF Core автоматически добавляет в `WHERE` каждого LINQ-запроса к сущности. Данные физически остаются, но ORM их не возвращает. Отключается `IgnoreQueryFilters()`. Фильтры **не влияют** на `HasData` и на SQL, написанный вручную.

**Owned-тип** — объект-значение без собственной таблицы и идентичности. `OwnsOne` разворачивает его свойства в колонки владельца с префиксом (`Address_City`). Если owned-свойство nullable, все его колонки тоже nullable.

**Поведение при удалении:**

| `DeleteBehavior` | SQL в БД | Что делает EF в памяти |
|---|---|---|
| `Cascade` | `ON DELETE CASCADE` | удаляет зависимые |
| `Restrict` | `ON DELETE RESTRICT` | запрещает удаление |
| `SetNull` | `ON DELETE SET NULL` | обнуляет FK |
| `NoAction` | `NO ACTION` | перекладывает проверку на БД |
| `ClientCascade` | без действия | удаляет зависимые только в памяти |
| `ClientSetNull` | `NO ACTION` | обнуляет FK только в памяти (умолчание для необязательных связей) |

В PostgreSQL, в отличие от SQL Server, **нет ограничения «multiple cascade paths»**: каскадные цепочки допускаются. Поэтому `Restrict` для `Category.Parent` — требование бизнес-правила (R6), а не обход ограничения СУБД.

**`HasData`** — seed-данные, которые являются **частью модели**. Они превращаются в операции `InsertData` внутри миграции. Следствия: ключи нужно указывать явно; изменение seed-данных порождает новую миграцию; никакой логики внутри быть не может.

**Альтернативный ключ (`HasAlternateKey`)** — уникальный ключ, отличный от первичного. В PostgreSQL становится `UNIQUE`-ограничением и может служить целью внешнего ключа.

### Шаг 10.1. Чистый старт

Модель меняет первичные ключи, поэтому промежуточные миграции не нужны. Это **учебная** БД:

```powershell
dotnet ef database drop --project src/EfCoreLab.Data --startup-project src/EfCoreLab.Console --force
Remove-Item -Recurse -Force src/EfCoreLab.Data/Migrations
```

Если нужно удалить и данные в томе Docker: `docker compose down -v`. Это необратимо и допустимо только для лабораторной БД.

### Шаг 10.2. Глобальные соглашения

Добавьте в `AppDbContext`:

```csharp
protected override void ConfigureConventions(ModelConfigurationBuilder configurationBuilder)
{
    configurationBuilder.Properties<string>().HaveMaxLength(200);
    configurationBuilder.Properties<decimal>().HavePrecision(18, 4);
}
```

Смысл: значение по умолчанию на весь контекст, поверх которого точечная настройка работает как переопределение.

### Шаг 10.3. Убрать атрибуты из домена

Удалите из классов атрибуты EF Core (включая `[NotMapped]`, заменив его на `Ignore`) и ссылку на EF Core из доменного проекта:

```powershell
dotnet remove src/EfCoreLab.Domain package Microsoft.EntityFrameworkCore.Abstractions
```

После этого `EfCoreLab.Domain` снова не знает об EF Core. **Это и есть архитектурный результат этапа.**

### Шаг 10.4. Конфигурации сущностей

Создайте папку `src/EfCoreLab.Data/Configurations/`.

**`CategoryConfiguration.cs`**

```csharp
using EfCoreLab.Domain;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata.Builders;

namespace EfCoreLab.Data.Configurations;

public sealed class CategoryConfiguration : IEntityTypeConfiguration<Category>
{
    public void Configure(EntityTypeBuilder<Category> b)
    {
        b.ToTable("Categories", t => t.HasComment("Иерархический справочник категорий"));

        b.HasKey(c => c.Id);

        b.Property(c => c.Title).HasMaxLength(80).IsRequired();
        b.Property(c => c.Slug).HasMaxLength(80).IsRequired();
        b.HasIndex(c => c.Slug).IsUnique().HasDatabaseName("UX_Categories_Slug");

        // R6: самоссылка, запрет каскада
        b.HasOne(c => c.Parent)
         .WithMany(c => c.Children)
         .HasForeignKey(c => c.ParentId)
         .OnDelete(DeleteBehavior.Restrict);

        b.HasData(
            new Category { Id = 1, Title = "Программирование", Slug = "dev" },
            new Category { Id = 2, Title = "Базы данных", Slug = "db", ParentId = 1 },
            new Category { Id = 3, Title = "Аналитика", Slug = "analytics" });
    }
}
```

**`TeacherConfiguration.cs`**

```csharp
public sealed class TeacherConfiguration : IEntityTypeConfiguration<Teacher>
{
    public void Configure(EntityTypeBuilder<Teacher> b)
    {
        b.ToTable("Teachers");
        b.HasKey(t => t.Id);

        b.Property(t => t.FullName).HasMaxLength(120).IsRequired();
        b.Property(t => t.Email).HasMaxLength(256).IsRequired();
        b.HasIndex(t => t.Email).IsUnique().HasDatabaseName("UX_Teachers_Email");
        b.Property(t => t.HiredOn).HasColumnType("date");

        // R16: owned-тип разворачивается в колонки той же таблицы
        b.OwnsOne(t => t.Address, a =>
        {
            a.Property(x => x.City).HasColumnName("Address_City").HasMaxLength(120);
            a.Property(x => x.Street).HasColumnName("Address_Street").HasMaxLength(200);
            a.Property(x => x.Zip).HasColumnName("Address_Zip").HasMaxLength(10);
        });

        b.HasData(
            new Teacher { Id = 1, FullName = "Иванов Иван Иванович",
                          Email = "ivanov@school.local", HiredOn = new DateOnly(2019, 9, 1) },
            new Teacher { Id = 2, FullName = "Петрова Анна Сергеевна",
                          Email = "petrova@school.local", HiredOn = new DateOnly(2021, 2, 15) });
    }
}
```

**`CourseConfiguration.cs`**

```csharp
public sealed class CourseConfiguration : IEntityTypeConfiguration<Course>
{
    public void Configure(EntityTypeBuilder<Course> b)
    {
        b.ToTable("Courses", t =>
            t.HasCheckConstraint("CK_Courses_UnitPrice", "(\"UnitPrice\") >= 0"));

        b.HasKey(c => c.Id);

        b.Property(c => c.Code).HasMaxLength(16).IsRequired();
        b.Property(c => c.Title).HasMaxLength(120).IsRequired();
        b.Property(c => c.Description).HasMaxLength(2000);
        b.Property(c => c.UnitPrice).HasPrecision(12, 4);
        b.Property(c => c.Status)
            .HasConversion<string>()          // R4
            .HasMaxLength(16)
            .IsRequired();
        b.Property(c => c.IsArchived).HasDefaultValue(false);
        b.Ignore(c => c.DisplayName);

        b.HasAlternateKey(c => c.Code).HasName("AK_Courses_Code");       // R12
        b.HasIndex(c => new { c.CategoryId, c.Status })
            .HasDatabaseName("IX_Courses_Category_Status");               // R13

        b.HasOne(c => c.Teacher)
            .WithMany(t => t.Courses)
            .HasForeignKey(c => c.TeacherId)
            .OnDelete(DeleteBehavior.Restrict);                            // R7

        b.HasOne(c => c.Category)
            .WithMany(cat => cat.Courses)
            .HasForeignKey(c => c.CategoryId)
            .OnDelete(DeleteBehavior.SetNull);                             // R7

        b.HasQueryFilter(c => !c.IsArchived);                              // R11

        b.HasData(
            new Course { Id = 1, Code = "CS-101", Title = "Основы C#",
                         UnitPrice = 12000.0000m, Status = CourseStatus.Published,
                         IsArchived = false, TeacherId = 1, CategoryId = 1 },
            new Course { Id = 2, Code = "DB-201", Title = "Проектирование БД",
                         UnitPrice = 15000.0000m, Status = CourseStatus.Published,
                         IsArchived = false, TeacherId = 1, CategoryId = 2 },
            new Course { Id = 3, Code = "AN-301", Title = "Аналитика данных",
                         UnitPrice = 18000.0000m, Status = CourseStatus.Draft,
                         IsArchived = false, TeacherId = 2, CategoryId = 3 });
    }
}
```

> Обратите внимание на кавычки внутри check-ограничения: `"UnitPrice"`. В PostgreSQL идентификаторы в двойных кавычках сохраняют регистр. Без кавычек `UnitPrice` был бы приведён к `unitprice`, и ограничение не нашло бы колонку.

**`StudentConfiguration.cs`**

```csharp
public sealed class StudentConfiguration : IEntityTypeConfiguration<Student>
{
    public void Configure(EntityTypeBuilder<Student> b)
    {
        b.ToTable("Students");
        b.HasKey(s => s.Id);

        b.Property(s => s.FullName).HasMaxLength(120).IsRequired();
        b.Property(s => s.Email).HasMaxLength(256).IsRequired();
        b.HasIndex(s => s.Email).IsUnique().HasDatabaseName("UX_Students_Email");   // R2
        b.Property(s => s.BirthDate).HasColumnType("date");

        b.HasOne(s => s.Profile)
         .WithOne(p => p.Student)
         .HasForeignKey<StudentProfile>(p => p.StudentId)
         .OnDelete(DeleteBehavior.Cascade);                                        // R7

        b.HasData(
            new Student { Id = 1, FullName = "Сидоров Пётр", Email = "sidorov@mail.local",
                          BirthDate = new DateOnly(2003, 5, 17) },
            new Student { Id = 2, FullName = "Кузнецова Мария", Email = "kuznetsova@mail.local",
                          BirthDate = new DateOnly(2001, 11, 2) });
    }
}
```

**`StudentProfileConfiguration.cs`**

```csharp
public sealed class StudentProfileConfiguration : IEntityTypeConfiguration<StudentProfile>
{
    public void Configure(EntityTypeBuilder<StudentProfile> b)
    {
        b.ToTable("StudentProfiles");
        b.HasKey(p => p.StudentId);          // PK = FK, общий ключ для 1:1
        b.Property(p => p.Bio).HasMaxLength(1000);
        b.Property(p => p.City).HasMaxLength(120);
    }
}
```

> Из класса `StudentProfile` удалите свойство `Id`. Иначе EF увидит двух кандидатов в ключ и выберет `Id`, превратив связь в 1:N.

**`EnrollmentConfiguration.cs`**

```csharp
public sealed class EnrollmentConfiguration : IEntityTypeConfiguration<Enrollment>
{
    public void Configure(EntityTypeBuilder<Enrollment> b)
    {
        b.ToTable("Enrollments", t =>
        {
            t.HasCheckConstraint("CK_Enrollments_Progress",
                "(\"progress_percent\") BETWEEN 0 AND 100");                    // R8
            t.HasCheckConstraint("CK_Enrollments_FinalGrade",
                "(\"FinalGrade\") IS NULL OR ((\"FinalGrade\") >= 0 AND (\"FinalGrade\") <= 5)");
        });

        // R5: составной первичный ключ — только Fluent API
        b.HasKey(e => new { e.StudentId, e.CourseId });

        b.Property(e => e.Progress)
            .HasColumnName("progress_percent")                                  // R15
            .IsRequired();

        b.Property(e => e.FinalGrade).HasPrecision(3, 2);                       // R3
        b.Property(e => e.EnrolledAt)
            .HasColumnType("timestamptz")
            .HasDefaultValueSql("now()")                                        // R9
            .ValueGeneratedOnAdd();

        // R10: теневое свойство, заполняется БД
        b.Property<DateTime>("CreatedAt")
            .HasColumnType("timestamptz")
            .HasDefaultValueSql("now()")
            .ValueGeneratedOnAdd();

        b.HasOne(e => e.Student)
            .WithMany(s => s.Enrollments)
            .HasForeignKey(e => e.StudentId)
            .OnDelete(DeleteBehavior.Cascade);

        b.HasOne(e => e.Course)
            .WithMany(c => c.Enrollments)
            .HasForeignKey(e => e.CourseId)
            .OnDelete(DeleteBehavior.Cascade);

        b.HasData(
            new Enrollment { StudentId = 1, CourseId = 1, Progress = 40,
                             EnrolledAt = new DateTime(2025, 9, 1, 10, 0, 0, DateTimeKind.Utc) },
            new Enrollment { StudentId = 2, CourseId = 2, Progress = 75,
                             EnrolledAt = new DateTime(2025, 9, 3, 12, 30, 0, DateTimeKind.Utc) });
    }
}
```

> Из класса `Enrollment` удалите свойство `Id`.
>
> **Почему `DateTimeKind.Utc` обязателен:** Npgsql сопоставляет `DateTime` с `timestamp with time zone`. Значение с `Kind = Unspecified` или `Local` провайдер отказывается писать и выбрасывает `InvalidOperationException`. Это защита от неявного искажения времени. Для `timestamptz` всегда используйте `DateTimeKind.Utc`.

### Шаг 10.5. Собрать конфигурации

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    base.OnModelCreating(modelBuilder);
    modelBuilder.ApplyConfigurationsFromAssembly(typeof(AppDbContext).Assembly);
}
```

**Что записать в отчёт для защиты:** чем этот вариант отличается от `ApplyConfiguration(new CourseConfiguration())` (явная регистрация: предсказуемо, но требует правки `OnModelCreating` при добавлении сущности) и от инлайн-настройки `modelBuilder.Entity<Course>(b => {...})` (компактно для двух свойств, но превращает `OnModelCreating` в свалку при десяти сущностях).

### Шаг 10.6. Миграция итоговой схемы

```powershell
dotnet build
dotnet ef migrations add FinalSchema --project src/EfCoreLab.Data --startup-project src/EfCoreLab.Console
dotnet ef database update      --project src/EfCoreLab.Data --startup-project src/EfCoreLab.Console
dotnet ef migrations script    --project src/EfCoreLab.Data --startup-project src/EfCoreLab.Console -o docs/final-schema.sql
dotnet ef migrations has-pending-model-changes --project src/EfCoreLab.Data --startup-project src/EfCoreLab.Console
```

**Ожидаемо:** последняя команда печатает `No changes have been made to the model since the last migration.` Если она сообщает об изменениях — модель и миграция разошлись; разберитесь, а не создавайте новую миграцию вслепую.

### Шаг 10.7. Дополнительное задание (выбрать одно)

1. **TPH-наследование:** `Course` → `VideoCourse` (`DurationMinutes`) и `OfflineCourse` (`RoomNumber`); настроить `HasDiscriminator<string>("CourseType")`, добавить в seed по одному курсу каждого типа, проверить, что таблица одна.
2. **Вычисляемая колонка:** `TitleUpper` = `upper("Title")` через `HasComputedColumnSql("upper(\"Title\")", stored: true)`; проверить, что EF не пытается её вставлять.
3. **Конкурентность:** `xmin` как token конкурентности (`IsRowVersion()`) на `Course`; воспроизвести `DbUpdateConcurrencyException` двумя контекстами.

---

## 11. Этап 4. Миграции и проверка схемы

### 11.1 Теория: как устроены миграции

**Миграция** — сгенерированный C#-код перехода между двумя состояниями модели. В папке `Migrations/` три вида файлов:

- `<timestamp>_<Name>.cs` — методы `Up` (применить) и `Down` (откатить);
- `<timestamp>_<Name>.Designer.cs` — снимок модели на момент миграции;
- `AppDbContextModelSnapshot.cs` — снимок **текущей** модели.

При `migrations add` EF сравнивает модель с `ModelSnapshot` и генерирует разницу. При `database update` EF создаёт таблицу `__EFMigrationsHistory`, смотрит, какие миграции применены, и выполняет недостающие по порядку.

Практические правила:

- **Миграции коммитятся в репозиторий** — это часть исходного кода.
- **Применённую миграцию нельзя редактировать.** Она вошла в историю; изменение приведёт к расхождению схемы. Ошибку исправляют **новой** миграцией.
- **`ModelSnapshot` — частая точка конфликтов** при параллельной работе. Конфликт решается перегенерацией миграции, а не ручным слиянием снимка.
- **`migrations script`** генерирует SQL — его можно приложить к отчёту как документацию схемы.

### Шаг 11.1. Проверить схему через `information_schema` и `pg_catalog`

```powershell
docker compose exec postgres psql -U lab -d efcorelab
```

**4.1. Колонки и типы (R1, R3, R4, R15)**

```sql
SELECT table_name, column_name, data_type,
       character_maximum_length AS max_len,
       numeric_precision, numeric_scale,
       is_nullable, column_default, is_identity
FROM information_schema.columns
WHERE table_schema = 'public'
ORDER BY table_name, ordinal_position;
```

**Ожидаемо:** `"Courses"."Title"` → `character varying`, 120; `"UnitPrice"` → `numeric`, precision 12, scale 4; `"Status"` → `character varying`, 16; `"Enrollments"."progress_percent"` → `smallint`; `"CreatedAt"` → `timestamp with time zone` с `default now()`; `"EnrolledAt"` — тоже.

**4.2. Первичные ключи (R5)**

```sql
SELECT tc.table_name, tc.constraint_name, kcu.column_name, kcu.ordinal_position
FROM information_schema.table_constraints tc
JOIN information_schema.key_column_usage kcu
     ON kcu.constraint_name = tc.constraint_name
    AND kcu.constraint_schema = tc.constraint_schema
WHERE tc.constraint_type = 'PRIMARY KEY'
  AND tc.table_schema = 'public'
ORDER BY tc.table_name, kcu.ordinal_position;
```

**Ожидаемо:** у `"Enrollments"` **две строки** — `StudentId` (ordinal 1) и `CourseId` (ordinal 2); у `"StudentProfiles"` PK — `StudentId`.

**4.3. Индексы и уникальные ограничения (R2, R12, R13)**

```sql
SELECT tablename, indexname, indexdef
FROM pg_indexes
WHERE schemaname = 'public'
ORDER BY tablename, indexname;
```

**Ожидаемо:** `UX_Teachers_Email`, `UX_Students_Email`, `UX_Categories_Slug`, `IX_Courses_Category_Status` (две колонки), уникальный индекс по `"Courses"."Code"` от альтернативного ключа, а также автоматические индексы по столбцам внешних ключей.

**4.4. Внешние ключи и поведение при удалении (R6, R7)**

```sql
SELECT con.conname AS fk_name,
       src.relname AS child_table,
       tgt.relname AS parent_table,
       CASE con.confdeltype
           WHEN 'a' THEN 'NO ACTION'
           WHEN 'r' THEN 'RESTRICT'
           WHEN 'c' THEN 'CASCADE'
           WHEN 'n' THEN 'SET NULL'
           WHEN 'd' THEN 'SET DEFAULT'
       END AS on_delete,
       pg_get_constraintdef(con.oid) AS definition
FROM pg_constraint con
JOIN pg_class src ON src.oid = con.conrelid
JOIN pg_class tgt ON tgt.oid = con.confrelid
WHERE con.contype = 'f'
ORDER BY child_table, fk_name;
```

**Ожидаемо:** `Teachers→Courses` = `RESTRICT`, `Categories→Courses` = `SET NULL`, `Categories→Categories` = `RESTRICT`, `Students→Enrollments` и `Courses→Enrollments` = `CASCADE`, `Students→StudentProfiles` = `CASCADE`.

**4.5. Check-ограничения (R8)**

```sql
SELECT conname, pg_get_constraintdef(oid) AS definition
FROM pg_constraint
WHERE contype = 'c'
ORDER BY conname;
```

**Ожидаемо:** `CK_Courses_UnitPrice`, `CK_Enrollments_Progress`, `CK_Enrollments_FinalGrade`.

**4.6. Полный дамп структуры таблицы**

```sql
\d+ "Enrollments"
```

**Ожидаемо:** составной PK, оба внешних ключа с `ON DELETE CASCADE`, check-ограничения, `default now()`, тип `timestamptz`. Без кавычек `\d+ Enrollments` не сработает — регистр имеет значение.

**Точка контроля 3.** Все 16 требований из §3 должны находиться в схеме. Если чего-то нет — правьте конфигурацию и создавайте новую миграцию, а не правьте SQL вручную.

---

## 12. Этап 5. Проверка поведения

### 12.1 Теория: исключения провайдера и коды SQLSTATE

Когда `SaveChanges` нарушает ограничение БД, EF Core заворачивает ошибку провайдера в `DbUpdateException`. Исходное исключение лежит в `InnerException` — это `Npgsql.PostgresException` со свойством `SqlState`.

| Код | Значение | Когда возникает в нашей модели |
|---|---|---|
| `23505` | `unique_violation` | дубль `Email`, дубль `Code`, повторная запись на курс |
| `23514` | `check_violation` | `Progress = 150`, `UnitPrice < 0`, `FinalGrade = 7` |
| `23503` | `foreign_key_violation` | удаление преподавателя с курсами |

EF Core **не** проверяет эти правила в памяти: ограничения живут в PostgreSQL, поэтому исключение приходит после отправки SQL и отката транзакции. После неудачного `SaveChanges` контекст остаётся изменённым, поэтому трекер нужно очищать (`ChangeTracker.Clear()`), иначе следующее сохранение повторит ту же операцию.

### Шаг 12.1. Каркас проверочного приложения

`src/EfCoreLab.Console/Program.cs`

```csharp
using EfCoreLab.Data;
using EfCoreLab.Domain;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Diagnostics;
using Npgsql;

var options = new DbContextOptionsBuilder<AppDbContext>()
    .UseNpgsql(AppConfig.ConnectionString)
    .LogTo(Console.WriteLine, new[] { RelationalEventId.CommandExecuted })
    .Options;

using var db = new AppDbContext(options);

await Run("S1. Уникальность Email", async d =>
{
    d.Students.Add(new Student { FullName = "Дубль", Email = "sidorov@mail.local" });
    await d.SaveChangesAsync();
}, db);

await Run("S2. Check: Progress = 150", async d =>
{
    var e = await d.Enrollments.FirstAsync();
    e.Progress = 150;
    await d.SaveChangesAsync();
}, db);

await Run("S3. Составной PK: повторная запись", async d =>
{
    d.Enrollments.Add(new Enrollment { StudentId = 1, CourseId = 1, Progress = 0 });
    await d.SaveChangesAsync();
}, db);

await Run("S4. RESTRICT: удаление преподавателя", async d =>
{
    var t = await d.Teachers.Include(x => x.Courses).FirstAsync();
    d.Teachers.Remove(t);
    await d.SaveChangesAsync();
}, db);

await Run("S5. Query filter: архивный курс", async d =>
{
    var c = await d.Courses.IgnoreQueryFilters().FirstAsync();
    c.IsArchived = true;
    await d.SaveChangesAsync();

    Console.WriteLine($"  Без фильтра: {await d.Courses.CountAsync()}");
    Console.WriteLine($"  С IgnoreQueryFilters: {await d.Courses.IgnoreQueryFilters().CountAsync()}");

    c.IsArchived = false;
    await d.SaveChangesAsync();
    Console.WriteLine("  Состояние восстановлено");
}, db);

await Run("S6. Теневое свойство CreatedAt", async d =>
{
    var e = await d.Enrollments.FirstAsync();
    var createdAt = d.Entry(e).Property<DateTime>("CreatedAt").CurrentValue;
    Console.WriteLine($"  CreatedAt = {createdAt:O}");
}, db);

await Run("S7. Точность numeric(12,4)", async d =>
{
    var c = await d.Courses.FirstAsync();
    c.UnitPrice = 1234.56789m;
    await d.SaveChangesAsync();
    d.ChangeTracker.Clear();
    Console.WriteLine($"  В БД: {(await d.Courses.FirstAsync()).UnitPrice}");
}, db);

static async Task Run(string title, Func<AppDbContext, Task> action, AppDbContext db)
{
    Console.WriteLine($"\n=== {title} ===");
    try
    {
        await action(db);
        Console.WriteLine("  OK");
    }
    catch (DbUpdateException ex) when (ex.InnerException is PostgresException pe)
    {
        Console.WriteLine($"  PostgresException {pe.SqlState}: {pe.MessageText}");
    }
    catch (Exception ex)
    {
        Console.WriteLine($"  {ex.GetType().Name}: {ex.Message.Split('\n')[0]}");
    }
    finally
    {
        db.ChangeTracker.Clear();
    }
}
```

### Шаг 12.2. Запустить и сверить с ожидаемым

```powershell
dotnet run --project src/EfCoreLab.Console
```

| Сценарий | Ожидаемый результат | Что доказывает |
|---|---|---|
| S1 | `PostgresException 23505`, в тексте — `UX_Students_Email` | R2 |
| S2 | `PostgresException 23514`, в тексте — `CK_Enrollments_Progress` | R8 |
| S3 | `PostgresException 23505` по PK `Enrollments` | R5 |
| S4 | `PostgresException 23503` по FK `Courses → Teachers` | R7 |
| S5 | без фильтра на 1 меньше; с `IgnoreQueryFilters` — все | R11 |
| S6 | корректная дата, не `0001-01-01` | R10 |
| S7 | `1234.5679` (округление до 4 знаков) | R3 |

### Шаг 12.3. Проверить каскадное удаление (R7)

Добавьте сценарий: создать студента с профилем и записью, затем `d.Students.Remove(...)`, сохранить и вывести `await d.StudentProfiles.CountAsync()` и `await d.Enrollments.CountAsync()`. **Ожидаемо:** обе строки исчезли — `ON DELETE CASCADE` работает на стороне PostgreSQL.

### Шаг 12.4. Проверить значение по умолчанию (R9)

```csharp
var enrollment = new Enrollment { StudentId = 1, CourseId = 2, Progress = 0 };
db.Enrollments.Add(enrollment);
await db.SaveChangesAsync();
Console.WriteLine($"EnrolledAt = {enrollment.EnrolledAt:O}");
```

**Ожидаемо:** близкое к текущему время, заполненное функцией `now()`, а не `0001-01-01`. Это доказывает, что `ValueGeneratedOnAdd` заставил EF прочитать сгенерированное значение обратно (`INSERT ... RETURNING`).

### Шаг 12.5. Проверить загрузку связей

```csharp
var courses = await db.Courses
    .Include(c => c.Teacher)
    .Include(c => c.Category).ThenInclude(cat => cat!.Parent)
    .AsNoTracking()
    .ToListAsync();

foreach (var c in courses)
    Console.WriteLine($"{c.Code}: {c.Teacher.FullName} / {c.Category?.Title} / {c.Category?.Parent?.Title}");
```

**Ожидаемо:** у курса `DB-201` в третьем поле — «Программирование» (работает самоссылка). По логу `CommandExecuted` посчитайте, сколько SQL-запросов ушло, и объясните, почему это не N+1.

---

## 13. Этап 6. Сравнение подходов

Заполните итоговую таблицу, указав для каждого требования реально использованный механизм:

| Требование | Атрибут | Fluent API | Что выбрали и почему |
|---|---|---|---|
| R1 длины строк | `[MaxLength]` | `HasMaxLength` | |
| R2 уникальный Email | `[Index(IsUnique)]` | `HasIndex().IsUnique()` | |
| R3 точность decimal | `[Precision]` | `HasPrecision` | |
| R4 enum → строка | — | `HasConversion<string>()` | |
| R5 составной PK | — | `HasKey(e => new { ... })` | |
| R6 самоссылка | — | `HasOne/WithMany` + `OnDelete` | |
| R7 delete behavior | — | `OnDelete(...)` | |
| R8 check-ограничения | — | `HasCheckConstraint` | |
| R9 default value | — | `HasDefaultValueSql` | |
| R10 теневое свойство | — | `Property<DateTime>("CreatedAt")` | |
| R11 query filter | — | `HasQueryFilter` | |
| R12 альтернативный ключ | — | `HasAlternateKey` | |
| R13 составной индекс | — | `HasIndex(a, b)` | |
| R14 seed | — | `HasData` | |
| R16 owned-тип | `[Owned]` (без деталей) | `OwnsOne` | |

**Обязательный вывод (3–5 предложений):** какой стиль вы выбрали основным для проекта и почему; в каком случае атрибуты всё-таки уместны; что дала архитектурная развязка `Domain` и `Data`.

---

## 14. Контрольные вопросы

1. В каком порядке EF Core применяет соглашения, атрибуты и Fluent API? Что победит при конфликте и почему?
2. Почему модель EF Core строится один раз и кэшируется? Какие следствия это имеет для конфигурации?
3. Почему для `Category.Parent` выбрано `Restrict`? Отличается ли причина от аналогичного решения в SQL Server?
4. Чем `Restrict` отличается от `NoAction`, и что происходит в PostgreSQL для каждого варианта?
5. Чем `HasKey` для `Enrollment` отличается от суррогатного `Id` + `HasIndex(IsUnique)`? Плюсы и минусы обоих вариантов.
6. Почему `StudentProfile` не может иметь одновременно `Id` и `StudentId` в качестве PK? Как задаётся 1:1 с общим ключом?
7. Что произойдёт, если в `HasData` не указать явные значения ключей?
8. Почему seed-данные — часть модели, а не рантайм-код? Какие ограничения из этого следуют?
9. Как `HasQueryFilter` влияет на `Include` и на обязательные навигации? Какое предупреждение вы получили и почему?
10. Почему `ConfigureConventions` не может перекрыть настройку из `OnModelCreating`?
11. Почему `DateTime` с `Kind = Unspecified` нельзя записать в `timestamptz`? Как это связано с R9 и R10?
12. Как прочитать значение теневого свойства и почему его не видно в классе сущности?
13. Зачем нужен `IDesignTimeDbContextFactory`, если контекст всё равно создаётся через `DbContextOptionsBuilder`?
14. Почему применённую миграцию нельзя редактировать? Что делать при ошибке в ней?

---

## 15. Сдача работы: запрос на слияние (pull request)

### 15.1 Что проверяет преподаватель

| Вкладка PR | Что показывает | Что проверяется |
|---|---|---|
| **Conversation** | описание, обсуждение, история событий | заполнено ли описание, есть ли ответы на замечания |
| **Commits** | список коммитов ветки | осмысленность сообщений, атомарность |
| **Checks** | результаты CI (если настроен) | сборка проходит |
| **Files changed** | полный diff | нет мусора, все требования реализованы |

Вывод: PR должен быть **читаемым**. Один коммит «сделал всё» и diff на 4000 строк с `bin/` внутри — плохая сдача, даже если код работает.

### 15.2 Требования к коммитам

- Сообщения на русском или английском, в императиве, до 72 символов.
- Рекомендуемый формат — [Conventional Commits 1.0.0](https://www.conventionalcommits.org/ru/v1.0.0/): `feat(model): настроить составной ключ Enrollment`, `docs(report): добавить скриншоты схемы`, `fix(config): исправить имя колонки progress_percent`.
- Один коммит — одно логическое изменение: конфигурация отдельно, миграция отдельно, отчёт отдельно.
- **Не коммитьте** `bin/`, `obj/`, `.vs/`, `*.user`, локальные файлы с реальными паролями.

### Шаг 15.1. Финальная проверка «с нуля»

```powershell
docker compose down -v
docker compose up -d
dotnet build
dotnet ef database update --project src/EfCoreLab.Data --startup-project src/EfCoreLab.Console
dotnet run --project src/EfCoreLab.Console
```

**Ожидаемо:** БД создаётся с нуля, миграции применяются, сценарии выдают результаты из §12.2. Если у вас это не работает «с чистого листа» — у преподавателя не заработает тоже.

### Шаг 15.2. Просмотреть, что попадёт в коммит

```powershell
git status
git diff --stat
git log --oneline
```

**Проверьте по `git status`:**

- нет `bin/`, `obj/`, `.vs/`;
- нет файлов, созданных «для себя» (черновики, дампы БД, скриншоты вне `docs/img/`);
- `appsettings.json` **есть** (он часть сдачи), файлы с личными паролями — **нет**.

### Шаг 15.3. Сделать коммиты

Дробите работу по смыслу:

```powershell
git add src/EfCoreLab.Domain
git commit -m "feat(domain): добавить сущности онлайн-школы"

git add src/EfCoreLab.Data/AppConfig.cs src/EfCoreLab.Data/AppDbContext.cs src/EfCoreLab.Data/AppDbContextFactory.cs src/EfCoreLab.Data/Configurations
git commit -m "feat(data): настроить модель во Fluent API и подключение к PostgreSQL"

git add src/EfCoreLab.Data/Migrations docs/final-schema.sql
git commit -m "feat(data): добавить миграцию FinalSchema"

git add src/EfCoreLab.Console docker-compose.yml appsettings.json
git commit -m "feat(infra): добавить сценарии проверки и конфигурацию запуска"

git add docs README.md
git commit -m "docs(report): заполнить отчёт по лабораторной"
```

Проверка:

```powershell
git log --oneline
git status
```

**Ожидаемо:** 4–6 коммитов с осмысленными сообщениями, рабочее дерево чистое.

### Шаг 15.4. Отправить ветку в свой форк

```powershell
git push -u origin lab4/<фамилия-латиницей>
```

**Ожидаемо:**

```
remote:
remote: Create a pull request for 'lab4/ivanov' on GitHub by visiting:
remote:      https://github.com/ivanov/<репозиторий>/pull/new/lab4/ivanov
remote:
To https://github.com/ivanov/<репозиторий>.git
 * [new branch]      lab4/ivanov -> lab4/ivanov
branch 'lab4/ivanov' set up to track 'origin/lab4/ivanov'.
```

Флаг `-u` связывает локальную ветку с удалённой: дальше достаточно `git push`.

> Push идёт **в `origin`**, то есть в ваш форк. `git push upstream ...` завершится отказом в доступе — так и должно быть.

### Шаг 15.5. Открыть pull request

**Путь А — по баннеру.** Сразу после push откройте страницу своего форка. Вверху появится баннер «`lab4/ivanov` had recent pushes» с кнопкой **Compare & pull request**. Нажмите её.

**Путь Б — вручную.** На странице форка нажмите **Contribute** → **Open pull request** и выберите ветку `lab4/<фамилия-латиницей>` как `compare`.

Проверьте **четыре поля** — это самая частая точка ошибок:

| Поле | Требуемое значение |
|---|---|
| **base repository** | `<организация-преподавателя>/<репозиторий>` |
| **base** | `main` (или ветка, указанная в задании) |
| **head repository** | `<ваш-логин>/<репозиторий>` |
| **compare** | `lab4/<фамилия-латиницей>` |

Ниже GitHub покажет **Able to merge** и счётчики вида «5 commits · 42 files changed».

- **There isn't anything to compare** — вы сравниваете `main` с `main`; вернитесь к шагу 15.4.
- **Can't automatically merge** — в `upstream/main` появились изменения: `git fetch upstream`, `git merge upstream/main`, разрешить конфликты, push.

### Шаг 15.6. Заполнить заголовок и описание

**Заголовок:**

```
Лабораторная 4: Иванов Иван, группа ИС-21
```

**Описание:**

```markdown
## Что сделано
- PostgreSQL 16 в Docker Compose, строка подключения в appsettings.json
- Модель из 6 сущностей: соглашения → Data Annotations → Fluent API
- Все 16 требований спецификации реализованы
- Миграция FinalSchema, скрипт схемы в docs/final-schema.sql
- Проверочные сценарии S1–S7 в консольном приложении

## Как проверить
1. `docker compose up -d`
2. `dotnet ef database update --project src/EfCoreLab.Data --startup-project src/EfCoreLab.Console`
3. `dotnet run --project src/EfCoreLab.Console`

## Чек-лист
- [ ] `dotnet build` без ошибок
- [ ] `has-pending-model-changes` не находит изменений
- [ ] Все 16 пунктов спецификации подтверждены SQL-проверками (скриншоты в docs/img)
- [ ] Сценарии S1–S7 воспроизводятся, коды SQLSTATE совпадают с ожидаемыми
- [ ] Отчёт заполнен: docs/report.md
- [ ] Дополнительное задание: <номер и название>

## Вопросы преподавателю
<если есть; иначе «нет»>
```

Если работа не завершена, выберите **Create draft pull request**; когда готово — **Ready for review**. Для сдачи используйте обычную кнопку **Create pull request**.

### Шаг 15.7. Проверить сам PR

- **Conversation** — заголовок и описание отображаются, чек-лист читается;
- **Commits** — ровно те коммиты, что вы делали;
- **Checks** — если настроен CI, дождитесь зелёной галочки;
- **Files changed** — **нет** `bin/`, `obj/`, `.vs/`, `*.user`; есть `docker-compose.yml`, `appsettings.json`, `Migrations/`, `docs/final-schema.sql`, `docs/report.md`.

Если в **Files changed** попал мусор, удалите его из индекса отдельным коммитом:

```powershell
git rm -r --cached bin obj .vs
git commit -m "chore: убрать артефакты сборки из репозитория"
git push
```

PR обновится автоматически.

### Шаг 15.8. Что происходит после открытия PR

1. **Ревью.** Преподаватель оставляет замечания к строкам кода (**Files changed** → «+» у строки → **Start a review**) и общий комментарий.
2. **Исправление.** Правки вносятся **новыми коммитами** в ту же ветку:

```powershell
git add .
git commit -m "fix(model): задать Category.Parent поведение RESTRICT"
git push
```

   Ничего открывать заново не нужно: коммиты появятся в PR.
3. **Ответ на замечания.** Под комментарием напишите, что сделано, и нажмите **Resolve conversation**. Если замечание непонятно — задайте вопрос там же, а не в личных сообщениях.
4. **Повторное ревью.** Нажмите **Re-request review**.
5. **Слияние.** Выполняет преподаватель кнопкой **Merge pull request**. Самостоятельно сливать свой PR не нужно.

### 15.9. Правила, которые нельзя нарушать

- **Не** пушьте в `upstream` и **не** создавайте ветки в репозитории преподавателя.
- **Не** коммитьте в `main` своего форка — работа идёт только в ветке `lab4/...`.
- **Не** делайте `git push --force` после открытия PR: комментарии ревью теряют привязку к строкам.
- **Не** делайте `git commit --amend` для коммитов, которые уже отправлены в PR.
- **Не** удаляйте ветку и форк до окончания проверки.
- Если в `upstream` появились изменения: `git fetch upstream` → `git merge upstream/main` → push.
- Один PR — одна лабораторная.

### 15.10. Частые ошибки при сдаче через PR

| Симптом | Причина | Как исправить |
|---|---|---|
| PR открыт в свой форк | в **base repository** выбран ваш репозиторий | **Edit** рядом с заголовком → сменить base repository |
| «There isn't anything to compare» | PR из `main` в `main` или ветка не запушена | проверить `compare branch`, выполнить `git push -u origin lab4/...` |
| В PR сотни файлов | не настроен `.gitignore` | `git rm -r --cached bin obj .vs`, коммит, push |
| «Can't automatically merge» | изменения в `upstream/main` | `git fetch upstream && git merge upstream/main` |
| После force push пропали комментарии ревью | нарушено правило 15.9 | не исправляется; впредь только новые коммиты |
| Коммиты есть в форке, но не в PR | работа велась в `main` | перенести: `git switch lab4/...` → `git cherry-pick <хэш>` → push |
| CI падает на сборке | не собирается «с нуля» | воспроизвести локально по шагу 15.1 |

---

## 16. Содержание отчёта

Отчёт — файл `docs/report.md` в репозитории, скриншоты — в `docs/img/`, схема — `docs/final-schema.sql`.

1. Цель и задачи.
2. Схема слоёв и обоснование границ проектов (§4) — коротко, своими словами.
3. Таблица расхождений этапа 1 с фрагментами `step1-schema.sql`.
4. Список того, что нельзя выразить атрибутами, с указанием пунктов спецификации.
5. Итоговый код конфигураций (все шесть классов).
6. SQL-проверки этапа 4 со скриншотами.
7. Вывод консольного приложения со сценариями S1–S7 и пояснением каждого исключения.
8. Заполненная таблица этапа 6 и вывод.
9. Ответы на контрольные вопросы.
10. Выполненное дополнительное задание.
11. Раздел «Что было сложнее всего» — 3–5 предложений.

---

## 17. Типичные ошибки

- Docker не запущен → `docker compose up -d` падает с «cannot connect to the Docker daemon».
- Порт 5432 занят → смените публикацию на `5433:5432` **и** `Port` в `appsettings.json`.
- `connection refused` при первом запуске → контейнер не прошёл healthcheck; подождите и проверьте `docker compose ps`.
- Старая схема в томе → `docker compose down -v` (необратимо, только для лабораторной БД).
- `Cannot write DateTime with Kind=Unspecified to PostgreSQL type 'timestamp with time zone'` → используйте `DateTimeKind.Utc`.
- `relation "courses" does not exist` в `psql` → EF создаёт регистрозависимые имена; пишите `"Courses"` в кавычках.
- `FileNotFoundException: appsettings.json не найден` → файл не в корне решения или не скопирован в output (нет `CopyToOutputDirectory`).
- `InvalidOperationException: не найдена строка подключения ConnectionStrings:Postgres` → опечатка в имени секции или ключа.
- `dotnet ef` без `--project`/`--startup-project` → «No DbContext was found».
- Нет пакета `Microsoft.EntityFrameworkCore.Design` в `Console` → утилита не стартует.
- Версии `Npgsql.EntityFrameworkCore.PostgreSQL` и EF Core не совпадают → несовместимость сборок.
- `HasData` без явных `Id` → исключение при создании миграции.
- Правка модели после `migrations add` без новой миграции → `has-pending-model-changes` это покажет.
- Редактирование применённой миграции → расхождение схемы; исправляйте новой миграцией.
- `OwnsOne` без `HasColumnName` → неожиданные имена колонок.
- В `StudentProfile` остался `Id` → EF строит 1:N вместо 1:1.
- Check-ограничение ссылается на `Progress`, а колонка переименована в `progress_percent` → ошибка применения миграции.
- Идентификаторы в check-ограничениях без двойных кавычек → PostgreSQL приводит их к нижнему регистру.
- `byte` в PostgreSQL → `smallint`; `tinyint` в PostgreSQL не существует.
- Сценарий S5 оставил курс архивным → последующие проверки «теряют» данные.
- Забыли `ChangeTracker.Clear()` после исключения → следующее `SaveChanges` повторяет неудачную операцию.

---

## 18. Тесты и CI

### 18.1 Зачем тестировать модель

Конфигурация EF Core почти не проверяется компилятором: забытый `HasPrecision` или неверный `OnDelete` собираются без ошибок и проявляются только в схеме или в рантайме. Поэтому проверки делятся на два уровня:

- **unit-тесты** читают метаданные модели без подключения к БД: длина, точность, тип ключа, имя колонки, конвертация;
- **интеграционные тесты** поднимают настоящий PostgreSQL и проверяют ограничения: уникальность, check, каскады, коды SQLSTATE.

Каркасы обоих проектов уже лежат в `tests/`.

### 18.2 Unit-тесты

`tests/EfCoreLab.Tests.Unit` не обращается к серверу: контекст создаётся с любым валидным адресом, а `db.Model` строится локально.

```csharp
[Fact]
public void Enrollment_has_composite_primary_key()
{
    using var db = CreateContext();
    var key = db.Model.FindEntityType(typeof(Enrollment))!.FindPrimaryKey()!;

    Assert.Equal(
        new[] { nameof(Enrollment.StudentId), nameof(Enrollment.CourseId) },
        key.Properties.Select(p => p.Name).ToArray());
}
```

```powershell
dotnet test tests/EfCoreLab.Tests.Unit
```

### 18.3 Интеграционные тесты на Testcontainers

`tests/EfCoreLab.Tests.Integration` использует `Testcontainers.PostgreSql`: контейнер `postgres:16-alpine` поднимается один раз на всю коллекцию тестов, миграции применяются в фикстуре, после прогона контейнер удаляется.

```csharp
public sealed class PostgresFixture : IAsyncLifetime
{
    private readonly PostgreSqlContainer _container = new PostgreSqlBuilder()
        .WithImage("postgres:16-alpine")
        .Build();

    public async Task InitializeAsync()
    {
        await _container.StartAsync();

        Options = new DbContextOptionsBuilder<AppDbContext>()
            .UseNpgsql(_container.GetConnectionString())
            .Options;

        await using var db = new AppDbContext(Options);
        await db.Database.MigrateAsync();
    }
}
```

```powershell
dotnet test tests/EfCoreLab.Tests.Integration
```

Локальный контейнер из `docker-compose.yml` этим тестам не нужен: Testcontainers поднимает свой. Требуется только запущенный Docker; первый запуск скачивает образ.

Тесты проверяют `SqlState`: `23505` (уникальность), `23514` (check), `23503` (внешний ключ).

Каркасные тесты опираются на seed-данные из раздела 10 (записи `1/1` и `2/2`); если вы изменили seed — поправьте тесты.

### 18.4 Проверки в GitHub Actions

Файл `.github/workflows/ci.yml` запускается на `pull_request` в `main` и на `push` в `main`:

| Задача | Что делает |
|---|---|
| `detect` | проверяет, что в корне есть `EfCoreLab.sln`; если нет — остальные задачи пропускаются с пояснением |
| `format` | `dotnet format EfCoreLab.sln --verify-no-changes` |
| `test` | сборка решения, unit-тесты, интеграционные тесты |

Результат виден во вкладке **Checks** pull request. Если включена защита ветки, красный статус блокирует слияние.

Повторить проверки локально:

```powershell
dotnet format EfCoreLab.sln --verify-no-changes
dotnet test tests/EfCoreLab.Tests.Unit
dotnet test tests/EfCoreLab.Tests.Integration
```

Требования к структуре: `EfCoreLab.sln` в корне, тестовые проекты по путям `tests/EfCoreLab.Tests.Unit` и `tests/EfCoreLab.Tests.Integration`, оба добавлены в решение (шаг 6.5). `global.json` фиксирует версию SDK, чтобы `dotnet format` не менял поведение между прогонами; CI ставит `8.0.x`.

---

## Как сдать работу

1. Форк этого репозитория (**Fork**).
2. Клон форка, ветка `lab4/<фамилия>`, `upstream` на этот репозиторий (§6).
3. Выполнить этапы 1–6, заполнить `docs/report.md`.
4. Коммиты по смыслу, push в свой форк.
5. **Pull request** в этот репозиторий, ветка `main` (§15): заголовок с ФИО и группой, заполненное описание, чек-лист.

---

## 19. Локальные инструменты и централизованное управление версиями

### 19.1 `dotnet-tools.json`

Глобальный `dotnet tool install -g dotnet-ef` ставит инструмент в профиль пользователя: версия у каждого своя и в репозитории не видна. Локальный манифест фиксирует её в коде и делает окружение воспроизводимым.

Файл уже есть в репозитории: `.config/dotnet-tools.json`.

```json
{
  "version": 1,
  "isRoot": true,
  "tools": {
    "dotnet-ef": {
      "version": "8.0.11",
      "commands": ["dotnet-ef"]
    }
  }
}
```

```powershell
dotnet tool restore           # после клонирования
dotnet ef --version           # версия из манифеста
dotnet tool update dotnet-ef  # осознанное обновление
```

Создать манифест с нуля:

```powershell
dotnet new tool-manifest
dotnet tool install dotnet-ef --version 8.0.*
```

Так локальная машина и CI используют одну версию `dotnet-ef`; после `dotnet tool restore` глобальная установка не нужна.

### 19.2 CPM: `Directory.Packages.props`

По умолчанию версия пакета указывается в каждом `.csproj`. При шести проектах это шесть мест, и `Npgsql` легко получить двух версий. CPM (Central Package Management) переносит версии в один файл.

```xml
<Project>
  <PropertyGroup>
    <ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>
  </PropertyGroup>
  <ItemGroup>
    <PackageVersion Include="Npgsql.EntityFrameworkCore.PostgreSQL" Version="8.0.11" />
    <PackageVersion Include="Microsoft.EntityFrameworkCore.Design" Version="8.0.11" />
    <PackageVersion Include="xunit" Version="2.9.2" />
    <PackageVersion Include="Testcontainers.PostgreSql" Version="3.10.0" />
  </ItemGroup>
</Project>
```

В проектах версия убирается:

```xml
<PackageReference Include="Npgsql.EntityFrameworkCore.PostgreSQL" />
```

Что меняется:

- `dotnet add package X --version Y` перестаёт приниматься: версия задаётся только в `Directory.Packages.props`;
- повышение версии — одна строка вместо правки всех проектов;
- транзитивные зависимости по-прежнему разрешаются NuGet.

В этой лабораторной CPM включается шагом 6.7: сначала студент ставит пакеты с явными версиями (шаг 6.6) и видит, откуда берётся каждая зависимость, затем переносит версии в `Directory.Packages.props`. После включения `dotnet add package X --version Y` перестаёт работать — версия задаётся только в props, а шаг 9.1 уже учитывает это правило. В командном проекте CPM окупается на третьем-четвёртом проекте; в одиночном маленьком репозитории достаточно обычных `PackageReference`.

