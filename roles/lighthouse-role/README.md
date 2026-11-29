# lighthouse-role

Роль устанавливает и настраивает агент сбора логов **Vector** и отправляет логи в ClickHouse.

## Требования
Ubuntu/Debian (используется модуль `apt`), systemd.

## Переменные (defaults)
| Переменная | Описание | По умолчанию |
|---|---|---|
| `vector_version` | Версия Vector | `0.34.1` |
| `vector_bin_path` | Куда положить бинарник | `/usr/local/bin/vector` |
| `vector_config_dir` | Директория конфига | `/etc/vector` |
| `clickhouse_host` | Хост ClickHouse для sink | `127.0.0.1` |
| `clickhouse_port` | Порт ClickHouse | `8123` |
| `clickhouse_database` | База | `logs` |
| `clickhouse_table` | Таблица | `logs` |

## Пример
```yaml
- hosts: vector
  roles:
    - role: vector-role
      clickhouse_host: "10.0.0.5"S

