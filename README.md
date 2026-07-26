Vector-role
=========

Для установки и настройки Vector — агента для сбора и пересылки логов.

Требования
------------

- Ansible >= 2.9
- Целевые хосты: Ubuntu/Debian
- Доступ к репозиторию с пакетом `vector`

Переменные роли
--------------

Эти переменные можно переопределять в playbook, inventory или через `-e`.

| Переменная             | Описание                                      | По умолчанию         |
|------------------------|-----------------------------------------------|----------------------|
| `vector_log_level`     | Уровень логирования Vector                    | `info`               |
| `vector_data_dir`      | Директория для данных Vector                  | `/var/lib/vector`    |
| `vector_listen_port`   | Порт, используемый для внутренних нужд        | `9000`               |
| `vector_sources`       | Список источников (sources) логов             | см. `defaults/main.yml` |
| `vector_sinks`         | Список приёмников (sinks) для отправки логов  | см. `defaults/main.yml` |


Пример использования
----------------

Минимальный пример:

```yaml
- hosts: log_collectors
  roles:
    - vector_role
```

Пример с настройкой отправки логов в ClickHouse:

```yaml
- hosts: log_collectors
  roles:
    - vector_role
  vars:
    vector_sinks:
      - name: clickhouse
        type: clickhouse
        inputs:
          - app_logs
        host: "{{ hostvars['clickhouse-server']['ansible_host'] | default('clickhouse') }}"
        port: 9000
        table: logs
        database: default
```

License
-------

Free

Author Information
------------------

Доготер Егор Юрьевич для задания
