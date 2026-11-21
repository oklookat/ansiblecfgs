# zapret2

Установка и настройка [zapret2](https://github.com/bol-van/zapret2) (anti-DPI).

Поддерживаются:

- Обычные Linux-серверы (systemd)
- OpenWrt (procd + nftables/iptables)

Роль сделана по аналогии с `xray` в ansiblecfgs v3.

## Быстрый старт

### Обычный сервер

```bash
ansible-playbook -i inventories/prod playbooks/zapret2/install.yml --limit myserver
```

### OpenWrt

```bash
ansible-playbook -i inventories/prod playbooks/zapret2/install_openwrt.yml --limit myrouter
```

Группа хостов должна называться `openwrt` или иметь `zapret_openwrt: true`.

### Только обновить конфиг

```bash
ansible-playbook -i inventories/prod playbooks/zapret2/deploy_config.yml --limit myhost
```

## Основные переменные

Смотри `roles/zapret2/defaults/main.yml`.

Самые важные:

```yaml
zapret_version: "v1.0.7"
zapret_dir: "/opt/zapret2"

# Путь к шаблону конфига (по умолчанию — встроенный config.j2)
# Можно указать свой файл:
# zapret_config_template: "mysecrets/zapret2.config.j2"
zapret_config_template: "config.j2"
```

Для OpenWrt дополнительно:

```yaml
zapret_openwrt: true
```

## Структура роли

```
roles/zapret2/
├── defaults/main.yml
├── handlers/main.yml
├── meta/main.yml
├── tasks/
│   ├── main.yml
│   ├── download.yml
│   ├── install.yml              # systemd
│   ├── install_openwrt.yml      # OpenWrt
│   ├── deploy_config.yml
│   ├── restart.yml
│   └── export_vars.yml
└── templates/
    ├── config.j2
    └── systemd/zapret2.service.j2
```

## Замечания

1. **Бинарники**. Роль скачивает **официальный релиз** с GitHub Releases (уже с бинарниками):
   - обычный Linux → `zapret2-vX.Y.Z.tar.gz`
   - OpenWrt → `zapret2-vX.Y.Z-openwrt-embedded.tar.gz` (облегчённый вариант)

   Скрипт `install_bin.sh` сам выбирает подходящий бинарник из `binaries/<arch>/`.

2. На OpenWrt после установки рекомендуется проверить:
   ```bash
   /etc/init.d/zapret2 status
   logread -e zapret
   ```

3. Стратегии (`NFQWS2_OPT`) часто приходится подстраивать под конкретного провайдера.  
   Роль позволяет легко переопределять их через group_vars / host_vars.

4. Для production лучше зафиксировать `zapret_version`.
