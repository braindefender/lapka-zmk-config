# Wellum 36 для клавиатуры Lapka

Реализация раскладки [Wellum 36](https://github.com/braindefender/wellum) для [клавиатуры Lapka](https://github.com/braindefender/lapka)

Эта версия использует в качестве центрального устройства [Prospector](https://github.com/carrefinho/prospector) — донгл на Seeed XIAO BLE с цветным экраном, и состоит из трёх частей:
- `lapka_wellum36_left` — левая половина (nice!nano v2)
- `lapka_wellum36_right` — правая половина (nice!nano v2)
- `lapka_wellum36_dongle` — донгл Prospector (XIAO BLE, скин «Operator»)

Чтобы перевести половинку в режим прошивки, нажмите кнопку Reset дважды.
Чтобы перевести Prospector в режим прошивки, замкните пины RST и GND дважды.

Если вы редактировали настройки или раскладку и хотите обновить прошивку,
существует стабильный способ обнаружения донглом двух половинок:
1. Подключите левую половинку и прошейте в неё сначала `settings_reset-nice_nano`, затем `lapka_wellum36_left`.
2. Подключите правую половинку и прошейте в неё сначала `settings_reset-nice_nano`, затем `lapka_wellum36_right`.
3. Подключите Prospector и прошейте в него сначала `settings_reset-xiao_ble`, затем `lapka_wellum36_dongle_operator`.

Донгл должен быть прошит в последнюю очередь!
Половинки должны подключаться (pairing) к донглу по очереди: сначала левая, потом правая — от этого зависит порядок индикаторов батарейки на экране.

# Wellum 36 for Lapka keyboard

This is implementation of [Wellum 36](https://github.com/braindefender/wellum) for [Lapka keyboard](https://github.com/braindefender/lapka).

This version uses a [Prospector](https://github.com/carrefinho/prospector) dongle — a Seeed XIAO BLE based central with a color LCD — and consists of three parts:
- `lapka_wellum36_left` — left half (nice!nano v2)
- `lapka_wellum36_right` — right half (nice!nano v2)
- `lapka_wellum36_dongle` — Prospector dongle (XIAO BLE, "Operator" skin)

To turn a half into bootloader mode, press the reset button twice.
To turn Prospector into bootloader mode, short the RST and GND pins twice.

If you edit layout and want to flash new firmware, there is a stable way to get both halves to pair with the dongle:
1. Connect the left half and flash `settings_reset-nice_nano` first, then `lapka_wellum36_left`.
2. Connect the right half and flash `settings_reset-nice_nano` first, then `lapka_wellum36_right`.
3. Connect the Prospector and flash `settings_reset-xiao_ble` first, then `lapka_wellum36_dongle_operator`.

So, the dongle must be flashed in the very end!
The halves must be paired to the dongle one at a time: left first, then right — this determines the order of the battery widgets on the display.
