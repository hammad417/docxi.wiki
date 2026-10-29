[English](Home) · [简体中文](Home-zh-CN) · [繁體中文](Home-zh-TW) · [Español](Home-es) · [العربية](Home-ar) · [Français](Home-fr) · [Português (Brasil)](Home-pt-BR) · [Deutsch](Home-de) · [हिन्दी](Home-hi) · [日本語](Home-ja) · [한국어](Home-ko) · **Русский** · [Bahasa Indonesia](Home-id) · [Türkçe](Home-tr) · [Italiano](Home-it) · [Tiếng Việt](Home-vi)

<!-- Translated from wiki/Home.md (git blob 4724ddd12e6c213e92a003c3fc882558d8e2edfc). See wiki/TRANSLATION_GUIDE.md. -->
# Вики docxi: создание документов Word (.docx) на Ruby

docxi — это Ruby-гем, который создаёт файлы Microsoft Word `.docx` из кода. Он поддерживает абзацы, форматированный текст, таблицы, изображения, верхние и нижние колонтитулы, номера страниц, гиперссылки и простое оглавление. Ему не нужны Microsoft Word, LibreOffice или шаблон, и он работает как в обычном Ruby, так и в приложениях на Ruby on Rails.

[README](https://github.com/hammad417/docxi#readme) — это краткое введение. Эта вики описывает все параметры, содержит готовые рецепты для копирования, объясняет внутреннее устройство docxi и помогает, когда что-то идёт не так.

Текущая версия: **0.1.1**, для Ruby 2.5 и новее. См. [журнал изменений](Changelog-ru).

## <a id="start-here"></a>С чего начать

**Если вы впервые используете docxi**

- [Начало работы](Getting-Started-ru): установите гем и создайте первый документ
- [Установка](Installation-ru): требования, Bundler и обновление с 0.0.x
- [Примеры использования](Usage-Examples-ru): отчёты, счета, письма и таблицы из данных, готовые к копированию

**Создание документов**

- [Возможности](Features-ru): все элементы и их параметры
- [Настройка](Configuration-ru): поля страницы, параметры страницы и единицы измерения
- [Справочник API](API-Reference-ru): классы и методы в одном месте
- [Рекомендации](Best-Practices-ru): привычки, которые избавляют от типичных сюрпризов

**Если что-то пошло не так**

- [Устранение неполадок](Troubleshooting-ru): сообщения об ошибках и документы, которые выглядят неправильно
- [Частые вопросы](FAQ-ru): короткие ответы на распространённые вопросы
- [Безопасность](Security-ru): как сообщить о проблеме и как обращаться с недоверенными данными

**Подробнее**

- [Архитектура](Architecture-ru): как вызовы Ruby превращаются в пакет `.docx`
- [Интеграции](Integrations-ru): контроллеры Rails, приложения Rack и фоновые задачи
- [Развёртывание](Deployment-ru): docxi в продакшене и порядок публикации версий
- [Участие в разработке](Contributing-ru) и [Среда разработки](Development-Setup-ru)
- [Планы](Roadmap-ru), [Журнал изменений](Changelog-ru) и [Благодарности](Credits-ru)

## <a id="what-docxi-does-and-what-it-doesnt"></a>Что docxi умеет и чего не умеет

docxi создаёт новые документы. Он не может открыть или изменить существующий `.docx`, заполнить шаблон Word или выполнить слияние. В нём нет нумерованных списков, стилей заголовков и автоматического оглавления, а страницы всегда имеют формат US Letter в книжной ориентации. Известные проблемы, которые планируется исправить в 0.2.0, перечислены в разделе [Планы](Roadmap-ru).

## <a id="credits"></a>Благодарности

Сопровождением docxi занимается [Hammad Maqbool](https://github.com/hammad417) в [Phaedra Solutions](https://www.phaedrasolutions.com/). Проект появился в 2016 году на основе [docxer](https://github.com/gtimti/docxer) — гема, автор которого Timur Gabdrakipov. Подробности — на странице [Благодарности](Credits-ru).

## <a id="languages"></a>Языки

Эталонной версией этой вики является английская. Ссылки на переводы есть на боковой панели и в начале каждой страницы.

---

[README](https://github.com/hammad417/docxi#readme) · [RubyGems](https://rubygems.org/gems/docxi) · [Сообщить о проблеме](https://github.com/hammad417/docxi/issues)
