# HTML Snippets Pro

Расширение для VS Code с готовыми HTML-сниппетами. Введите префикс — получите готовый код.

## Сниппеты

| Префикс     | Что вставляет                  |
|-------------|-------------------------------|
| `htmlform1` | Форма регистрации              |
| `htmlform2` | Форма входа (логин)            |
| `htmlform3` | Форма обратной связи           |

## Как использовать

1. Откройте `.html` файл в VS Code
2. Начните вводить `htmlform1`
3. Выберите подсказку из выпадающего списка
4. Нажмите `Tab` или `Enter` — готово!

## Установка (локально)

```bash
npm install -g @vscode/vsce
cd vscode-extension
vsce package
```

Затем в VS Code: `Ctrl+Shift+P` → **Install from VSIX** → выберите `.vsix` файл.

## Публикация в Marketplace

1. Зарегистрируйтесь на https://marketplace.visualstudio.com
2. Создайте Personal Access Token в Azure DevOps
3. Выполните:
   ```bash
   vsce login your-publisher-name
   vsce publish
   ```
