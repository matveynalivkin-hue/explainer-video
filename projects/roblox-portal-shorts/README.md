# Лео и волшебный портал — вертикальный 3D Shorts (V2)

37-секундное вертикальное видео **9:16 (1080×1920)** в мягком rounded-3D
мультстиле: все персонажи и мир — из закруглённых форм (капсулы, сферы,
RoundedBox), без единого острого угла. Герой идёт слева направо по миру,
камера крупно держит его по центру кадра.

## Сюжет

1. **0–6с · Портал** — Лео гуляет по крыше города, перед ним вспыхивает портал.
2. **6–12с · Полёт** — прыжок в портал и полёт сквозь волшебные кольца.
3. **12–17с · Щенок** — на парящем острове Лео встречает летающего щенка.
4. **17–24с · Погоня** — по парящим платформам гонится чуби-дракон с горящими глазами.
5. **24–30с · Slow-mo** — Лео хватает светящийся меч и в замедленной съёмке
   (animClock ×0.18) разрубает дракона на конфетти.
6. **30–37с · Домой** — возврат на крышу, бросок волшебного кубика и надпись
   «Продолжение следует!».

## Звук

- Русская озвучка (6 реплик, `audio/voice-1..6.mp3`) — в предпросмотре
  синхронизируется с таймером сцены по кнопке «🔊 Включить звук и голос»,
  а в MP4 зашита в общий аудиомикс (`out/audio.wav`): мягкая пентатоническая
  музыка + SFX + голос с ducking под реплики.
- Подписи — караоке-хайлайт `kinetic_pop` (текст короче голосового, чтобы
  влезать в кадр 9:16).

## Файлы

- `index.html` — вся сцена на Three.js (детерминированно от `t`, сидированный `createRng`).
- `roblox-portal-shorts.mp4` — финальный MP4 1080×1920, 30 fps, со звуком.
- `video.mp4` (корень репозитория) — лёгкое превью 720×1280 для GitHub/плеера.
- `poster.webp` — постер из кульминации.

## Предпросмотр и рендер

```bash
# превью-сервер (корень репозитория), открыть /projects/roblox-portal-shorts/?aspect=9:16
node core/render/server.mjs 4173

# QA и рендер
LD_LIBRARY_PATH=/tmp/stublibs node /tmp/shotpkg/shot.mjs 1.5,7.5,19.5,25,34
CHROME_PATH=/tmp/chromium LD_LIBRARY_PATH=/tmp/stublibs \
  node core/render/readcheck.mjs projects/roblox-portal-shorts --aspect both
PATH=/tmp/bin:$PATH CHROME_PATH=/tmp/chromium LD_LIBRARY_PATH=/tmp/stublibs \
  node core/render/render-video.mjs projects/roblox-portal-shorts \
    --aspect 9:16 --fps 30 \
    --out projects/roblox-portal-shorts/roblox-portal-shorts.mp4 \
    --audio projects/roblox-portal-shorts/out/audio.wav
```
