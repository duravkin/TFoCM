# Лабораторная работа № 5. Моделирование физических взаимодействий пространственных объектов

[К списку работ](../README.md) · [Проект C++Builder](NewtonSandbox.cbproj)

## Цель и метод

Собрать Newton Dynamics 4.00 и исследовать контакты, трение и механические связи в штатном приложении ndSandbox. Движок вычисляет движение тел, а графическая часть Sandbox использует GLFW, OpenGL и ImGui. Форм VCL у демонстрационных сцен нет.

## Подготовка

Нужны Windows, Python 3.10+ в PATH и C++Builder 12 в стандартном каталоге Studio 23.0. Для проверки с сохранением PNG дополнительно нужен Pillow. Из каталога Lab5 при отсутствии исходников выполните в CMD

```bat
git clone https://github.com/glscene/newton-dynamics.git ..\..\glscene_rep\newton-dynamics
git -C ..\..\glscene_rep\newton-dynamics checkout a9c460c3509c935e65c5b1196b955d56627c3ffa
```

## Сборка и запуск

1. Откройте NewtonSandbox.cbproj в RAD Studio 12. Выберите Windows 32-bit, Debug и Run Without Debugging (Ctrl+Shift+F9). Перед компиляцией IDE вызывает Build.cmd. Дождитесь сборки 143 модулей библиотеки и 157 модулей приложения с зависимостями.
2. Для запуска из CMD используйте Run.cmd. Для пересборки закройте Sandbox и выполните Build.cmd. При смене исходников или параметров сборки переименуйте каталог build перед повторной сборкой.
3. Выберите пример в меню Demos. По умолчанию открывается basic player. F1 перезапускает сцену.

Скрипт копирует исходники и ресурсы в локальный каталог build, адаптирует экспорт DLL, дескриптор потока, округление в скалярном режиме и объявления функций. Компилятор bcc32x и линковщик ilink32 создают ndNewton.dll и ndSandbox.exe. IDE связывает те же объектные файлы с точкой входа NewtonSandbox.cpp и создаёт NewtonSandbox.exe. Оба варианта запускаются из build/applications и используют подкаталог media. Исходный репозиторий Newton не изменяется.

## Результаты

Команда `python check.py` последовательно запускает 22 примера Demos. Для каждого примера скрипт задаёт LAB5_SCENE и LAB5_CAPTURE, сохраняет 45-й кадр OpenGL в build/sceneN.png и выводит код завершения. В обычном режиме автоматического выхода нет. Отдельное меню RL_demos предназначено для обучения моделей и в проверку Demos не входит.

Контрольный кадр и код 0 получены для 20 сцен, включая basic rigidbody, basic friction и basic joints. Для basic stacking потребовалось более 22 секунд. В Win32 примеры 9 (basic static compound scene collision) и 14 (complex model) завершаются с ошибками до получения кадра.

Модуль GLScene находится в `Source\GLS.NGDManager.pas`. [Дополнение Blender для Newton 4.00](https://github.com/glscene/newton-dynamics/tree/master/newton-4.00/applications/toolsAndWrapers/blender/addon).
