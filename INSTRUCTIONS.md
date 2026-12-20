# MetroOS — инструкции по установке и обновлению

MetroOS — прошивка на базе OpenWrt для роутеров с готовым доступом без ограничений,
веб-панелью управления, mieru (mita), sing-box, zapret и поддержкой подписок.

## Где лежат образы

- Каталог прошивок: <https://myclaude.mydata.su:8445/fw/>
- Манифест с версиями и SHA256: <https://myclaude.mydata.su:8445/fw/manifest.json>
- Портал/кабинет: <https://myclaude.mydata.su/portal/>
- Каталог роутеров: <https://myclaude.mydata.su/portal/routers>

В манифесте образы подобраны по устройству и варианту:

| Устройство | Вариант | Файл |
|---|---|---|
| AX3000T | lite (с LuCI) | openwrt-ax3000t-lite-vX.Y.Z-sysupgrade.bin |
| AX3000T | core (без LuCI) | openwrt-ax3000t-core-vX.Y.Z-sysupgrade.bin |
| AX3000T | standalone (без привязки к панели) | openwrt-ax3000t-standalone-vX.Y.Z-sysupgrade.bin |
| Cudy WR3000S v1 | lite | openwrt-cudy-wr3000s-lite-vX.Y.Z-sysupgrade.bin |
| Routerich AX3000 v1 | lite | openwrt-routerich-ax3000-lite-vX.Y.Z-sysupgrade.bin |

## Варианты прошивки

- **lite** — полный набор, есть LuCI и приложение mita.
- **core** — без LuCI, управление только через MetroOS (экономит память).
- **standalone** — без привязки к главной панели: не вшивается pairing, не
  включается panel-tunnel. Роутер полностью самостоятельный, управляется
  локально через MetroOS.

## Обновление из MetroOS

1. Откройте дашборд MetroOS (`http://<ip-роутера>/`).
2. Раздел «Обновление / восстановление» → «Проверить обновление».
3. Скачайте образ и нажмите «Установить», выбрав **сохранить настройки**.
4. Роутер перезагрузится (2–5 минут). После перезагрузки проверьте версию на
   странице «Обзор».

Образ можно загрузить и вручную: скачайте `.bin` из каталога и загрузите его в том
же разделе («Загрузить прошивку»).

## Восстановление (если роутер не отвечает)

1. **Failsafe OpenWrt**
   - выключите питание, зажмите Reset, включите питание и держите Reset, пока
     индикатор не начнёт часто мигать (≈10 с), отпустите;
   - ПК в LAN-порт, адрес ПК вручную `192.168.1.2/24`;
   - `ssh root@192.168.1.1` (пароль не нужен);
   - `mount_root`, затем `logread` — посмотреть ошибки;
   - сброс к заводским: `firstboot` и `reboot` (после сброса LAN обычно
     `192.168.11.1`).
2. **Xiaomi AX3000T**: если failsafe не поднимается, восстановление через
   штатный загрузчик Xiaomi (TFTP/MiWiFi Repair Tool на `192.168.31.1`) со стоковой
   прошивкой, затем заново установить MetroOS. Точный образ стоковой прошивки для
   вашей ревизии (MediaTek / Qualcomm RD03v2) уточняйте у поддержки.
3. **Cudy WR3000S / Routerich AX3000 / GL-MT3000**: аналогично failsafe; при
   необходимости используйте recovery-образ из каталога прошивок или
   заводскую прошивку производителя через его recovery-режим.

## Привязка к панели (pairing)

В обычной (не standalone) прошивке роутер привязывается к главной панели:

- на роутере в MetroOS есть страница привязки с кодом/строкой подключения;
- строка вставляется в панели ShopBot (админка → «Роутеры» → добавить);
- панель создаёт ключи и туннель (`router-admin-tunnel`, `panel-to-router`).

В **standalone**-прошивке привязки нет: роутер никуда не туннелируется, все
настройки хранятся локально. Веб-панель MetroOS работает по LAN-адресу.

## Отдельная установка mita на OpenWrt (без MetroOS)

```sh
sh mita-standalone-install.sh /path/to/mieru
# или
MITA_URL="https://example/mieru" sh mita-standalone-install.sh
```

Скрипт ставит `/usr/bin/mieru`, создаёт пользователя `mita`, каталоги
`/etc/mita` и `/var/run/mita`, init-скрипт `/etc/init.d/mita`, шаблон
`/etc/mieru_client_config.json` (впишите серверы, логин и пароль) и запускает
сервис. SOCKS-вход: `127.0.0.1:1080`.

## Модели

### Xiaomi AX3000T
- Платформа: MediaTek Filogic 820 или Qualcomm IPQ5018 (зависит от партии).
- Профиль сборки OpenWrt: `xiaomi_mi-router-ax3000t`.
- LAN после установки: `192.168.11.1`.
- Пароль root по умолчанию (образы MetroOS): `toor` — смените после установки.

### Cudy WR3000S v1
- Профиль: `cudy_wr3000s-v1`.
- Образ: `openwrt-cudy-wr3000s-lite-*.bin`.

### Routerich AX3000 v1
- Профиль: `routerich_ax3000-v1`.
- Образ: `openwrt-routerich-ax3000-lite-*.bin`.

### GL.iNet GL-MT3000 (Beryl AX)
- Профиль: `glinet_gl-mt3000`.

### GL.iNet Mango 2 (GL-MG1300)
- Образ для слабого железа: вариант `lite` с одним выходом.

## Полезное в MetroOS

- «Сеть»: WAN (DHCP/Static/PPPoE/L2TP/PPTP), режим моста, Wi-Fi вкл/выкл,
  DHCP-сервер, DNS, проброс портов.
- «Индикаторы»: простые режимы LED (Выкл/Вкл/Работа/VPN/Простой).
- «Mita»: подписки mieru, переключение профилей.
- «Автоматизация»: failover выходов и расписания.
- «Обновление / восстановление»: обновление прошивки и резервные копии.

## Проверка версии и целостности

```sh
cat /etc/metro-version
sha256sum openwrt-*.bin   # сверить с manifest.json
```

## Xiaomi AX3000T RD03v2 (Qualcomm)

Это ревизия AX3000T на Qualcomm IPQ5018. Официального sysupgrade-образа MetroOS
для неё нет (в ImageBuilder OpenWrt эта модель не поддерживается в target
qualcommax/ipq50xx), поэтому MetroOS ставится набором файлов (kit) поверх уже
установленного community OpenWrt.

Установка (на роутере, по SSH от root):

```sh
wget -q -O /tmp/qualcomm-deploy.sh https://myclaude.mydata.su:8445/fw/qualcomm-deploy.sh
sh /tmp/qualcomm-deploy.sh
```

Что делает скрипт:
- скачивает `https://myclaude.mydata.su:8445/fw/qualcomm-kit.tgz` и распаковывает в `/`;
- создаёт пользователя `mita`, каталоги `/etc/mita`, `/var/run/mita`;
- выставляет права, включает и запускает mita, sing-box, metro-led;
- собирает crontab автоматизации (`metro-schedule apply`);
- проверяет mita (socks 1080), прокси (2080) и веб-интерфейс.

Проверка после установки:
- веб-панель: `http://<ip-роутера>/metro/index.html`
- статус API: `curl -s http://127.0.0.1/cgi-bin/api?action=status`
- версия: `cat /etc/metro-version`

Обновление: просто повторить деплой (kit в каталоге обновляется).

Восстановление: failsafe OpenWrt (`192.168.1.1`), при необходимости `firstboot`.

Важно: kit не содержит ключей панели и ничего не туннелирует наружу.
Привязка к панели (pairing) делается отдельно, если нужна.

## Заметки / план

- **xhttp как резерв для клиентов HAPP/Karing**: по одному xhttp-инбаунду на каждом
  3x-ui сервере (TLS через CDN), узел добавляется в конец ВСЕХ подписок — действующих
  и новых. На роутерах пока НЕ реализовывать (мало памяти у слабых моделей), держать
  только как резерв в заметках. На роутерах основной стек: mieru (mita) + sing-box,
  Xray — только при необходимости xhttp.
