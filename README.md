# 100 желаний — PWA для Android

Это исходный проект устанавливаемого веб-приложения. Оно рассчитано на один аккаунт, используемый на двух устройствах. Список хранится в Supabase и синхронизируется через Realtime.

## Что уже заложено
- 100 активных строк при первом запуске;
- первые 22 желания уже внесены;
- пустые строки остаются доступными;
- отметка исполнения с подтверждением;
- исполненное желание переносится в раздел «Исполнено», сохраняется с датой;
- на его месте создаётся новая пустая строка;
- автоматическое сохранение и обновление списка на втором устройстве.

## Что нужно для запуска с синхронизацией

Нужен бесплатный проект Supabase и место для публикации статического сайта (например, GitHub Pages или Netlify). Без настройки облачного проекта приложение не сможет синхронизировать данные между устройствами.

### 1. Создать проект Supabase
1. Открой https://supabase.com/ и создай проект.
2. В панели проекта открой **Project Settings → API**.
3. Скопируй **Project URL** и **anon/public key**.

### 2. Создать таблицу
В Supabase открой **SQL Editor → New query**, вставь и выполни:

```sql
create table if not exists public.wish_boards (
  user_id uuid primary key references auth.users(id) on delete cascade,
  data jsonb not null,
  updated_at timestamptz not null default now()
);

alter table public.wish_boards enable row level security;

create policy "Users can read their own board"
on public.wish_boards for select
to authenticated
using (auth.uid() = user_id);

create policy "Users can create their own board"
on public.wish_boards for insert
to authenticated
with check (auth.uid() = user_id);

create policy "Users can update their own board"
on public.wish_boards for update
to authenticated
using (auth.uid() = user_id)
with check (auth.uid() = user_id);

alter publication supabase_realtime add table public.wish_boards;
```

Если последняя строка сообщает, что таблица уже добавлена в публикацию, это не мешает работе.

### 3. Подключить ключи
Открой `index.html` и найди:

```js
const SUPABASE_URL = "YOUR_SUPABASE_URL";
const SUPABASE_ANON_KEY = "YOUR_SUPABASE_ANON_KEY";
```

Замени значения на Project URL и anon/public key из Supabase. Не вставляй `service_role` key — он секретный и не должен находиться в браузерном приложении.

### 4. Опубликовать
Загрузи содержимое папки проекта в GitHub Pages или Netlify. Сайт должен открываться по HTTPS.

### 5. Установить на оба Android-устройства
1. Открой адрес опубликованного приложения в Chrome.
2. Нажми меню ⋮ → **Установить приложение** или **Добавить на главный экран**.
3. На первом устройстве создай аккаунт по email и паролю.
4. На втором устройстве войди с теми же данными.

## Важные ограничения первой версии
- Для синхронизации нужен интернет.
- Если редактировать один и тот же пункт одновременно на двух устройствах, последняя сохранённая версия может заменить более раннюю. Для обычного последовательного использования это не должно мешать.
- До настройки Supabase и публикации это ещё не готовое приложение, доступное по ссылке.
- Перед внесением реальных данных рекомендуется проверить работу на тестовых записях.
