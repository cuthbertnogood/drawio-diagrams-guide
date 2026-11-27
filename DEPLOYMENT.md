# Развёртывание draw.io + MCP на Windows

Отдельная инструкция по развёртыванию. Skill `drawio-diagrams-windows` содержит только правила для ИИ, как правильно рисовать схемы.

## Предварительные требования

- Windows 10/11
- VS Code
- Node.js (для локального MCP) или Docker (опционально)

## Шаг 1. Установка расширения

В PowerShell:

```powershell
code --install-extension hediet.vscode-drawio
```

Проверка: откройте любой `.drawio` файл — должен открыться визуальный редактор.

## Шаг 2. Настройка MCP

### Вариант A — Хостед (рекомендуется)

Создайте `.vscode/mcp.json` (или добавьте в пользовательскую конфигурацию MCP):

```json
{
  "servers": {
    "drawio": {
      "type": "http",
      "url": "https://mcp.draw.io/mcp"
    }
  }
}
```

### Вариант B — Локальный (npx)

```json
{
  "servers": {
    "drawio": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@drawio/mcp"]
    }
  }
}
```

### Вариант C — Docker

```powershell
docker run --rm -p 127.0.0.1:3001:3001 jgraph/drawio-mcp
```

Затем укажите в MCP: `http://localhost:3001/mcp`

## Шаг 3. Проверка

1. Откройте Copilot Chat в режиме Agent.
2. Запросите: «Создай простую схему Start → Check → End с ортогональными коннекторами и word wrap».
3. Убедитесь, что схема появилась и открывается в редакторе.

## Примечания

- Skill `drawio-diagrams-windows` используется ИИ при генерации схем (правила трассировки, word wrap, размеры).
- Этот файл — только для развёртывания окружения.

Официальная документация: https://www.drawio.com/mcp/
