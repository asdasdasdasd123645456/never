# Полная документация Lua API (123_optimized.dll)

Базовый Lua API в библиотеке **на 100% соответствует официальному стандарту Neverlose CS2 API (`docs.neverlose.cc`)**. В дополнение к официальному стандарту в бинарник встроен расширенный **Lineup & Grenade Subsystem**.

Ниже приведён полный перечень доступных модулей, структур, колбэков и методов.

---

## 1. Глобальные типы данных

### 1.1. `vector(x, y, z)`
Класс 3D вектора / углов.
- **Конструктор**: `vector(x, y, z)` (или `vector()`)
- **Операторы**: `+`, `-`, `*`, `/`, `-` (унарный минус), `==`, `tostring`
- **Методы**:
  - `v:length() -> number` — длина вектора.
  - `v:length_sqr() -> number` — квадрат длины.
  - `v:length2d() -> number` — горизонтальная длина (XY).
  - `v:dist(other) -> number` — 3D расстояние до другого вектора.
  - `v:dist2d(other) -> number` — 2D расстояние на плоскости XY.
  - `v:dot(other) -> number` — скалярное произведение.
  - `v:cross(other) -> vector` — векторное произведение.
  - `v:normalized() -> vector` — нормализованный единичный вектор.
  - `v:angles() -> vector` — вычисление углов взгляда `vector(pitch, yaw, 0)` из вектора направления.
  - `v:forward() -> vector` — вектор «вперёд» из углов взгляда.
  - `v:angle_vectors() -> forward, right, up` — получение 3 базисных векторов.
  - `v:lerp(other, t) -> vector` — линейная интерполяция.
  - `v:unpack() -> x, y, z`
  - `v:is_zero() -> boolean`
  - `v:clone() -> vector`

### 1.2. `color(r, g, b, [a])`
Класс цвета с альфа-каналом.
- **Конструкторы**: `color(r, g, b, [a])`, `color('#RRGGBB[AA]')`, `color_hsv(h, s, v, [a])`, `color_percent(p, [a])`
- **Методы**:
  - `c:alpha(a) -> color` — изменение прозрачности.
  - `c:unpack() -> r, g, b, a`
  - `c:hex() -> string` — цвет в шестнадцатеричной строке.
  - `c:hsv() -> h, s, v`
  - `c:darken(factor) -> color`
  - `c:lighten(factor) -> color`
  - `c:gray() -> color`
  - `c:lerp(other, t) -> color`

### 1.3. `json`
- `json.encode(table) -> string`
- `json.decode(string) -> table, error_msg`
- `json.null`

### 1.4. Математические расширения (`math.*`)
- `math.clamp(val, min, max)`
- `math.lerp(a, b, t)`
- `math.round(val)`
- `math.remap(val, in_min, in_max, out_min, out_max)`
- `math.normalize_angle(angle)`
- `math.calc_angle(from, to)`

---

## 2. Модуль `ui` (Интерфейс и элементы управления)

Полностью повторяет API `ui.*` из `docs.neverlose.cc`:
- `ui.create(tab_name, group_name) -> group_object`
- `ui.sidebar(name, icon)` — добавление кастомной вкладки в боковое меню.

### Методы группы (`group`):
- `group:switch(name, [default=false]) -> control` — чекбокс.
- `group:slider(name, min, max, [default=min], [step=1], [format="%d"]) -> control` — слайдер.
- `group:combo(name, items_table, [default=1]) -> control` — выпадающий список (одиночный).
- `group:selectable(name, items_table) -> control` — мультиселект (multi-combo).
- `group:color_picker(name, [default=color(255,255,255)]) -> control` — выбор цвета.
- `group:button(name, callback)` — кнопка.
- `group:hotkey(name, [default=0]) -> control` — бинд клавиши.
- `group:label(text) -> control` — текстовая метка.

### Методы контрола (`control`):
- `ctrl:get() -> value` — текущее значение.
- `ctrl:set(value)` — программная установка значения.
- `ctrl:set_callback(function(ctrl) ... end)` — колбэк при изменении.
- `ctrl:visible(boolean)` — отображение/скрытие элемента.
- `ctrl:override(value)` — временное переопределение.

---

## 3. Модуль `render` (Отрисовка в Direct3D)

Синхронизирован с `docs.neverlose.cc`:
- `render.screen_size() -> vector` — размер экрана в пикселях.
- `render.world_to_screen(world_pos) -> vector, is_on_screen` — проекция 3D -> 2D.
- `render.line(from, to, color, [thickness=1])`
- `render.rect(from, to, color, [rounding=0], [thickness=1])`
- `render.rect_filled(from, to, color, [rounding=0])`
- `render.circle(center, radius, color, [segments=32], [thickness=1])`
- `render.circle_filled(center, radius, color, [segments=32])`
- `render.text(font, text, pos, color, [flags])`
- `render.text_size(font, text, [flags]) -> vector`
- `render.load_font(font_name, size, [flags]) -> font_object`
- `render.poly(points_table, color, [filled=false])`
- `render.blur(from, to, strength, [rounding=0])`
- `render.texture(tex_id, from, to, [color])`

---

## 4. Модуль `entity` (Сущности игры)

- `entity.players([enemies_only=false], [include_dead=false]) -> table` — список структур `[ { controller, pawn }, ... ]`.
- `entity.local_pawn() -> pawn_object` — текущий локальный персонаж.
- `entity.local_controller() -> controller_object` — контроллер локального игрока.
- `entity.get_pawn(index) -> pawn_object`
- `entity.get_controller(index) -> controller_object`
- `entity.entity_list() -> table` — все активные энтити в игровом мире.

### Методы `pawn_object`:
- `pawn:is_alive() -> boolean`
- `pawn:is_enemy() -> boolean`
- `pawn:health() -> number`
- `pawn:armor() -> number`
- `pawn:team() -> number`
- `pawn:origin() -> vector`
- `pawn:eye_position() -> vector`
- `pawn:eye_angles() -> vector`
- `pawn:velocity() -> vector`
- `pawn:aim_punch() -> vector`
- `pawn:scoped() -> boolean`
- `pawn:on_ground() -> boolean`
- `pawn:bone(bone_id) -> vector` — координаты кости скелета.
- `pawn:hitbox(hitbox_id) -> vector` — координаты хитбокса.
- `pawn:hitboxes() -> table` — список всех хитбоксов.
- `pawn:weapon() -> weapon_object` — текущее активное оружие.
- `pawn:weapons() -> table` — всё снаряжение персонажа.
- `pawn:class_name() -> string`

### Методы `controller_object`:
- `ctrl:name() -> string` — никнейм игрока.
- `ctrl:ping() -> number`
- `ctrl:money() -> number`
- `ctrl:steam_id() -> number`
- `ctrl:steam_id64() -> string`

---

## 5. Модуль `events` (Игровые колбэки)

Подписка на события через `events.<event_name>(callback)`:
- `events.render(function() ... end)` — фаза отрисовки кадра (вызовы `render.*`).
- `events.createmove(function(cmd) ... end)` — обработка тика ввода `UserCmd`:
  - `cmd.view_angles: vector` — углы взгляда.
  - `cmd.forwardmove: number` — движение вперёд/назад.
  - `cmd.sidemove: number` — движение вбок.
  - `cmd:press(button)` / `cmd:release(button)`
  - `cmd:add_subtick(event_table)`
  - `cmd:subticks() -> table`
  - `cmd:clear_subticks()`
- `events.override_view(function(view) ... end)` — переопределение камеры (`view.fov`, `view.origin`, `view.angles`).
- `events.bullet_impact(function(e) ... end)` — попадание пули (`e.x`, `e.y`, `e.z`, `e.entity`).
- `events.player_death(function(e) ... end)` — смерть игрока (`e.userid`, `e.attacker`, `e.headshot`).
- `events.round_start(function(e) ... end)` / `events.round_end(function(e) ... end)`

---

## 6. Вспомогательные модули

### 6.1. `cvar` (Консольные переменные)
- `cvar.find(name) -> cvar_object`
- `cvar_obj:get_int() -> number` / `cvar_obj:set_int(val)`
- `cvar_obj:get_float() -> number` / `cvar_obj:set_float(val)`
- `cvar_obj:get_string() -> string` / `cvar_obj:set_string(val)`
- `cvar_obj:get_bool() -> boolean` / `cvar_obj:set_bool(val)`

### 6.2. `files` (Файловая система)
- `files.read(path) -> string`
- `files.write(path, data) -> boolean`
- `files.exists(path) -> boolean`

### 6.3. `globals` (Глобальные переменные движка)
- `globals.curtime() -> number`
- `globals.realtime() -> number`
- `globals.tickcount() -> number`
- `globals.interval() -> number` (интервал тика, 0.015625 для 64-tick)

### 6.4. `panorama`
- `panorama.eval(js_code)` — выполнение JavaScript в интерфейсе Panorama.
- `panorama.panel(name) -> panel_object`

---

## 7. Lineup & Grenade Subsystem (Специализированное расширение)

Дополнительный слой, отсутствующий в базовом API `docs.neverlose.cc` и встроенный напрямую:

### 7.1. `lineup.*`
- `lineup.capabilities() -> table`
- `lineup.motion_state(cmd) -> table` — текущий origin, velocity, ground, duck, eye position.
- `lineup.snapshot(cmd) -> table` — контекст оружия, замаха и пина.
- `lineup.conditions(motion_state, spec, [opt]) -> bool, reasons, metrics` — проверка условий для лайнапа.
- `lineup.validate(spec) -> bool, err`
- `lineup.set_angles(cmd, angles, [opt]) -> bool` — установка углов с субтиковой синхронизацией.
- `lineup.move(cmd, world_yaw, speed, [basis], [opt]) -> bool, result` — расчёт и применение субтикового WASD-движения.
- `lineup.clear_movement(cmd) -> bool` — сброс движения без сброса кнопок броска.
- `lineup.buttons(cmd, states_table, [when]) -> bool` — управление кнопками субтиков.
- `lineup.schedule(start_cmd, run_ticks, delay_ticks) -> table` — расчёт тиков для jumpthrow/walkthrow.
- `lineup.prepare(cmd, target_angles, strength, [opt]) -> bool` — зажатие чеки с силой `0.0`, `0.5`, `1.0`.
- `lineup.release(cmd, target_angles, [opt]) -> bool` — бросок в нужный субтик.
- `lineup.apply(cmd, options_table) -> bool` — комплексное применение параметров шага лайнапа.
- `lineup.new_tracker(spec, [opt]) -> tracker_object` — автомат состояний исполнения лайнапа.

### 7.2. `grenade.*`
- `grenade.capabilities() -> table`
- `grenade.physics() -> table` — гравитация, сопротивление, упругость.
- `grenade.predict(cmd, [opt]) -> trajectory_table` — расчёт траектории гранаты в руках.
- `grenade.forecast(cmd, spec) -> trajectory_table` — предикция для гипотетических углов.
- `grenade.trace(cmd, from, to, [opt]) -> trace_result` — трассировка столкновений с картой.
- `grenade.projectiles() -> table` — летящие гранаты на сервере.
- `grenade.draw_path(trajectory, [opt])` — отрисовка траектории.

### 7.3. `ui` расширения для пикеров гранат:
- `ui.multi_picker_bind(elem, cb)`
- `ui.multi_picker_poll(elem)`
- `ui.multi_picker_category(elem, name)`
- `ui.gear_new_state(...)` / `ui.gear_create(...)`
