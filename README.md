<div align="center">
  <img src="auralis-mark.png" alt="AURALIS" width="92" />
  <h1>AURALIS</h1>
  <p><strong>Быстрый настольный музыкальный плеер и стриминг-агрегатор для Windows (x64)</strong></p>

  <p>
    <a href="https://github.com/Pojd05/auralis-releases/releases/latest">
      <img src="https://img.shields.io/badge/version-v3.0.0-7c9cff?style=for-the-badge" alt="Версия v3.0.0" />
    </a>
    <img src="https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20x64-181a24?style=for-the-badge&logo=windows" alt="Windows x64" />
    <img src="https://img.shields.io/badge/updater-Signed%20(Minisign)-3ba55d?style=for-the-badge" alt="Signed Updater" />
  </p>

  <p>
    <a href="https://github.com/Pojd05/auralis-releases/releases/latest/download/AURALIS-Setup-x64.exe">
      <img src="https://img.shields.io/badge/Скачать_установщик-AURALIS--Setup--x64.exe-5865F2?style=for-the-badge" alt="Скачать AURALIS v3.0.0" />
    </a>
    &nbsp;
    <a href="../../releases">Все релизы</a>
    &nbsp;·&nbsp;
    <a href="CHANGELOG.md">История версий</a>
    &nbsp;·&nbsp;
    <a href="SECURITY.md">Безопасность</a>
  </p>
</div>

---

> Репозиторий предназначен для распространения официальных сборок **AURALIS** и манифестов автообновления (`latest.json`). Исходный код разрабатывается в закрытом репозитории.

---

## Быстрая установка

1. Скачайте актуальный установщик [**AURALIS-Setup-x64.exe**](https://github.com/Pojd05/auralis-releases/releases/latest/download/AURALIS-Setup-x64.exe) со страницы [**Releases**](../../releases/latest).
2. Запустите установку — на Windows 10 / 11 (x64) среда WebView2 уже встроена.
3. Последующие версии устанавливаются **автоматически внутри приложения** с проверкой криптографической подписи.

---

## Возможности AURALIS 3.0

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Музыка и «Моя волна»</h3>
      <ul>
        <li>Единый поиск и стриминг с YouTube Music, SoundCloud, Яндекс Музыки, VK Музыки, импорт из Spotify и локальные FLAC/MP3/WAV.</li>
        <li>Персональная <strong>Волна</strong> с учётом лайков, пропусков, избранных артистов и настроения.</li>
        <li>Быстрый старт с потоковым кешированием в RAM и автоматическим контролем места на диске.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>Звук, DSP и тексты</h3>
      <ul>
        <li>10-полосный эквалайзер, пресеты под наушники (AutoEQ), Slowed + Reverb, 8D Audio, эхо и режим «Караоке».</li>
        <li>Нормализация громкости (LUFS / ReplayGain), ночной режим, crossfade и gapless-переходы.</li>
        <li>Синхронизированные тексты песен (LRC / ELRC по словам / TTML) с подстройкой тайминга и карточками для экспорта.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Комнаты и профили</h3>
      <ul>
        <li>Публичные и приватные комнаты совместного прослушивания в реальном времени с общим чатом и предложением треков.</li>
        <li>Друзья, личные сообщения, статусы «что сейчас играет», недельные лидеры и кастомизация профилей (обложки, рамки, значки).</li>
        <li>Плавающий док-карточка с адаптивной подсветкой от обложки, мини-плеер, оверлей «Капсула эфира» и виджет для OBS.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>Сеть и автономность</h3>
      <ul>
        <li>Гибкие режимы подключения: встроенный прокси с фрагментацией ClientHello, системный прокси, Zapret, Cloudflare WARP, sing-box (<code>vless</code>/<code>ss</code>/<code>trojan</code>) и PAC-маршрутизация.</li>
        <li>Глобальные горячие клавиши, Discord Rich Presence и импорт музыки из Telegram.</li>
        <li>Локальная база без обязательного облака или полная синхронизация между устройствами.</li>
      </ul>
    </td>
  </tr>
</table>

---

## Проверка целостности (`v3.0.0`)

Перед запуском установщика вы можете сверить контрольную сумму **SHA-256** в PowerShell:

```powershell
Get-FileHash .\AURALIS-Setup-x64.exe -Algorithm SHA256
```

Актуальное значение для **v3.0.0**:

| Файл | Размер | SHA-256 |
| --- | --- | --- |
| `AURALIS-Setup-x64.exe` | `31 209 033` байт (`29.76 МБ`) | `047421B25F0CD23E07E7658356ADEAFDC23E010AB2BE53DDAE8A2B024D86855C` |

Обновления внутри клиента дополнительно проверяются Minisign-подписью (`AURALIS-Setup-x64.exe.sig`). Подробности — в [SECURITY.md](SECURITY.md).

---

## Частые вопросы

<details>
<summary><strong>Windows SmartScreen предупреждает при первом запуске установщика</strong></summary>

Поскольку установщик пока не подписан платным коммерческим сертификатом Authenticode EV, Windows Defender SmartScreen может показать предупреждение «Система Windows защитила ваш компьютер» для нового релиза. Нажмите **Подробнее → Выполнить в любом случае**, предварительно сверив SHA-256 из таблицы выше.

</details>

<details>
<summary><strong>Как обновить уже установленный AURALIS?</strong></summary>

Откройте **Настройки → О приложении** и нажмите **Проверить обновления** — приложение само скачает новую версию `v3.0.0`, проверит цифровую подпись `.sig` и предложит перезапуск. Также можно просто запустить новый `AURALIS-Setup-x64.exe` поверх установленной версии (медиатека, настройки и кеш сохраняются).

</details>

<details>
<summary><strong>Где сообщить об ошибке или предложить функцию?</strong></summary>

Откройте вкладку [**Issues**](../../issues/new/choose) и выберите нужный шаблон.

</details>
