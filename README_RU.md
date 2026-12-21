<div align="center">

# Aurora Desktop Profile

**Профиль рабочего стола для Aurora: эквалайзер под звук, подсказки сочетаний, частицы, подсветка нажатий и спокойное дыхание фона.**

[![License](https://img.shields.io/github/license/timoncool/aurora-desktop-profile?style=flat-square)](LICENSE)
[![Stars](https://img.shields.io/github/stars/timoncool/aurora-desktop-profile?style=flat-square)](https://github.com/timoncool/aurora-desktop-profile/stargazers)
[![Last Commit](https://img.shields.io/github/last-commit/timoncool/aurora-desktop-profile?style=flat-square)](https://github.com/timoncool/aurora-desktop-profile/commits)

**[English](README.md)** · **[Русский](README_RU.md)**

</div>

Профиль рабочего стола для [Aurora](https://github.com/Aurora-RGB/Aurora) — программы RGB-подсветки клавиатур и мышей. Клавиатура слушает звук, подсказывает сочетания клавиш и мягко дышит, когда ничего не происходит. Профиль вычищен: никаких отключённых слоёв-хвостов и сломанных слоёв. Проверено на Aurora v384, полноразмерной клавиатуре Razer DeathStalker V2 Pro и Windows 11.

## Что внутри

Слои сверху вниз:

- **Key fade** — нажатая клавиша вспыхивает белым и гаснет
- **Particles** — светлые частицы медленно плывут по клавиатуре
- **Ctrl / Win / Alt Shortcuts** — зажали модификатор: фон гаснет, светятся клавиши известных сочетаний (Ctrl — красным, Win — синим, Alt — жёлтым)
- **Equalizer** — 18 полос от 50 Гц до 10 кГц на основном блоке, громкость системы учитывается
- **Equalizer - numpad** — весь цифровой блок превращается в свой эквалайзер, пока играет звук
- **Caps Lock blink** — буквы мигают, пока включён Caps Lock
- **Num Lock off** — клавиша Num Lock мигает оранжевым, пока Num Lock выключен
- **Mic muted** — Print Screen, Scroll Lock и Pause мигают красным, пока заглушён микрофон, за которым следит Aurora (по умолчанию — устройство записи Windows по умолчанию; если это виртуальный микшер, выберите настоящий микрофон в настройках Aurora, пункт устройства записи)
- **Sound muted** — верхний ряд цифрового блока (под колесом громкости) мигает оранжевым, пока звук системы заглушён
- **Scroll Lock on** — клавиша Scroll Lock мигает синим, пока Scroll Lock включён
- **CPU Usage** — загрузка процессора полосой на F1–F12 (работает, если мониторинг железа в Aurora видит процессор)
- **Edge breathing / Main breathing** — две зоны фона медленно дышат случайными цветами
- **Volume Overlay** — полоса громкости на F1–F12 на 3 секунды после клавиш громкости

## Установка

1. **Закройте Aurora** (иконка в трее → выход), иначе при выходе она перезапишет папку профилей.
2. **Положите `nerual-desktop.json`** в `%APPDATA%\Aurora\Profiles\desktop\`.
3. **Запустите Aurora** и выберите профиль «Nerual Desktop» в профилях рабочего стола.

## Профиль для mpv

В папке [`mpv`](mpv) лежит профиль для плеера mpv: клавиатура гаснет, светятся только клавиши управления — пауза (пробел, P) зелёным, перемотка (стрелки, PgUp/PgDn, `,` `.`) синим, громкость (9, 0, M, `/` `*` на цифровом блоке) оранжевым, вид (F, Esc, O, I, T) белым, субтитры и звук (J, V, Z, X, 3) фиолетовым, скорость (`[` `]` Backspace) жёлтым, скриншот (S) бирюзовым, выход (Q) красным.

Как поставить: закройте Aurora, создайте папку `%APPDATA%\Aurora\AdditionalProfiles\mpv.exe\`, положите туда `mpv/default.json` и файл `settings.json` с содержимым `{"IsEnabled": true, "SelectedProfile": "default"}`, запустите Aurora.

## Вместе с Nexus Fast

Если вентиляторы, помпа, память и материнка у вас под [Nexus Fast](https://github.com/timoncool/nexus-service), отдайте клавиатуру и мышь Aurora в меню карточки подсветки («Отдать Aurora (RGB.NET)»). Aurora будет видеть и вести только их, Nexus — всё остальное, и цвета никто не перебивает.

## Другие проекты [@timoncool](https://github.com/timoncool)

| Проект | Описание |
|---|---|
| [Nexus Fast](https://github.com/timoncool/nexus-service) | Сборка Nexus для подсветки, экранов и охлаждения ПК |
| [ScreenSavy.com](https://github.com/timoncool/ScreenSavy.com) | Генератор эмбиент-экранов |
| [Bulka](https://github.com/timoncool/Bulka) | Платформа лайв-кодинга музыки |
| [ACE-Step Studio](https://github.com/timoncool/ACE-Step-Studio) | AI-студия музыки — песни, вокал, каверы, клипы |
| [telegram-api-mcp](https://github.com/timoncool/telegram-api-mcp) | Telegram Bot API как MCP-сервер |

## Авторы

- **Nerual Dreming** — [Telegram](https://t.me/nerual_dreming) | [neuro-cartel.com](https://neuro-cartel.com) | [ArtGeneration.me](https://artgeneration.me)

## Поддержать автора

Я создаю опенсорс софт и занимаюсь исследованиями в области ИИ. Большая часть всего, что я делаю, находится в открытом доступе. Ваши пожертвования позволяют мне создавать и исследовать больше, не отвлекаясь на поиск еды для продолжения существования =)

<!-- donate:start -->
<p>
<a href="https://app.lava.top/products/b2b5622d-76aa-4f3f-a551-863974877dc5/46fa7e6f-7a34-4c7c-b171-fab47d03eae0?currency=USD"><img src=".github/donate/ru-lava-button-0bfddc4f.svg" alt="Из любой страны, в том числе из Китая. Разовый донат · Ежемесячная поддержка. Visa · Mastercard · Apple Pay · PayPal · JCB · Diners Club · Discover · PIX · SEPA · iDEAL / Wero · Bancontact · MB WAY · «Мир» · СБП" width="450"></a>&nbsp;&nbsp;<a href="https://boosty.to/neuro_art"><img src=".github/donate/ru-boosty-button-48d10290.svg" alt="Из России, Беларуси и СНГ. Ежемесячная подписка. Visa / Mastercard из любой страны (USD, EUR) · карты РФ («Мир») · СБП · SberPay" width="370"></a>
</p>
<p>
<a href="DONATE.ru.md"><b>Все способы поддержки с инструкциями</b></a> · <a href="https://timoncool.github.io/YuE2-Studio/donate.html">на сайте</a>
</p>
<!-- donate:end -->

## Star History

<a href="https://github.com/timoncool/aurora-desktop-profile/stargazers">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="docs/stars-dark.svg" />
   <source media="(prefers-color-scheme: light)" srcset="docs/stars-light.svg" />
   <img alt="Star History Chart" src="docs/stars-light.svg" />
 </picture>
</a>

## Лицензия

[MIT](LICENSE)
