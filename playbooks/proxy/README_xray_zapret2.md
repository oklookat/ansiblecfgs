# Xray + zapret2 (OpenWrt)

Комбинированный сетап:

- **Xray** — прозрачный прокси (TPROXY) + FakeDNS + маршрутизация
- **nfqws2** — анти-DPI **только** для Xray `direct-out`

## Как это работает

| Поток              | SO_MARK | Что происходит                          |
|--------------------|---------|-----------------------------------------|
| Xray direct-out    | `2`     | → NFQUEUE → nfqws2                      |
| Xray proxy-out     | `3`     | в очередь **не** попадает               |
| Остальной трафик   | `0xff`  | TPROXY → Xray                           |

## Конфиг nfqws2

nfqws2 **не читает** shell-файл `/opt/zapret2/config`.  
Он читает **нативный файл опций** через `@file`:

```sh
nfqws2 @/opt/zapret2/nfqws2.args
```

Формат `nfqws2.args` — **только чистые CLI-опции, без `#`-комментариев** (nfqws2 после `\n`→пробел кормит строку в `wordexp`; `#` ломает парсинг → `failed to split command line options from file`).

Формат `nfqws2.args` — те же CLI-опции, что и в командной строке  
(см. [manual](https://github.com/bol-van/zapret2/blob/master/docs/manual.md)).

Шаблон по умолчанию: `roles/xray_zapret2/templates/nfqws2.args.j2`  
Путь на устройстве: `xray_zapret2_nfqws2_args` → `/opt/zapret2/nfqws2.args`

После правок стратегии:

```bash
/etc/init.d/xray restart
```

## Требования к конфигу Xray

```json
// direct outbound
"streamSettings": { "sockopt": { "mark": 2 } }

// proxy outbound
"streamSettings": { "sockopt": { "mark": 3 } }
```

Inbound TPROXY на порту `3000` (или `xray_zapret2_tproxy_port`).  
FakeDNS пулы должны совпадать с `xray_zapret2_fake_v4` / `xray_zapret2_fake_v6`.

## Запуск на OpenWrt

Комбинированный init = **`/etc/init.d/xray`**:

```bash
/etc/init.d/xray start|stop|restart|status
```

Внутри procd два инстанса: `xray` и (опционально) `nfqws2`.

## Playbooks

```bash
# полный цикл: xray + zapret2 binaries + special init + nfqws2.args
ansible-playbook -i inventories/prod playbooks/proxy/xray_zapret2.yml --limit myrouter

# только init + nfqws2.args
ansible-playbook -i inventories/prod playbooks/proxy/xray_zapret2.yml --limit myrouter --tags init

# задеплоить конфиги и перезапустить
ansible-playbook -i inventories/prod playbooks/proxy/deploy_configs_xray_zapret2.yml --limit myrouter
```

Inventory:

```yaml
xray_config_template: "templates/my_xray.json.j2"
xray_zapret2_nfqws2_args_template: "templates/my_nfqws2.args.j2"  # optional override
# zapret_config_template: "..."  # only if you still need shell config for something else
```

## Переменные роли

Пути **не дублируются**: playbooks вызывают `export_vars` из ролей `xray` и `zapret2`,
затем `set_fact` выставляет `xray_zapret2_*` из `xray_install_openwrt.*` / `zapret_dir`.


См. `roles/xray_zapret2/defaults/main.yml`.

```yaml
xray_zapret2_xray_bin: "/opt/xray/xray"
xray_zapret2_xray_config: "/opt/xray/config.json"
xray_zapret2_zapret_dir: "/opt/zapret2"
xray_zapret2_nfqws2_bin: "/opt/zapret2/nfq2/nfqws2"
xray_zapret2_nfqws2_args: "/opt/zapret2/nfqws2.args"

xray_zapret2_direct_mark: 2
xray_zapret2_proxy_mark: 3
xray_zapret2_tproxy_port: 3000
xray_zapret2_qnum: 200
xray_zapret2_zapret_enabled: true
```

## Hostlists

Списки — обычные `.txt` на control node. Пути задаёшь сам:

```yaml
zapret_hostlist_files:
  - /home/me/lists/youtube.txt
  - /home/me/lists/discord.txt
  - /home/me/lists/exclude.txt
zapret_hostlists_dir: "/opt/zapret2/ipset"   # на устройстве
zapret_hostlists_sync: true                  # удалять лишние файлы на устройстве
```

Деплой (OpenWrt: только raw + scp):

```bash
ansible-playbook -i inventories/prod playbooks/proxy/deploy_hostlists.yml --limit myrouter
```

В `nfqws2.args` ссылаешься на задеплоенные файлы:

```text
--hostlist=/opt/zapret2/ipset/youtube.txt
--hostlist-exclude=/opt/zapret2/ipset/exclude.txt
```

После заливки — `SIGHUP` в nfqws2 (без полного рестарта), если процесс жив.
