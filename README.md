# Ansible Playbook для развёртывания стека ClickHouse + Vector + Lighthouse

## Описание
Плейбук автоматически разворачивает:
- **ClickHouse** — колоночная база данных
- **Vector** — агент сбора и доставки логов
- **Lighthouse** — веб-интерфейс для ClickHouse

## Требования
- Ansible >= 2.9
- Python 3
- SSH-доступ к целевым хостам

## Установка ролей
```bash
ansible-galaxy install -r requirements.yml -p roles/
