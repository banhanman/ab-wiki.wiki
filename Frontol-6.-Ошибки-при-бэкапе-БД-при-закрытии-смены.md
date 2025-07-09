После обновления кассового ПО на Frontol 6.13.0 или 6.13.1 при закрытии смены и включенной опции "Копировать БД при закрытии смены" во Frontol Администратор на кассе возникают ошибки с текстом

"Could not convert variant of type (Null) into type (Date)"

или

" <часть пути к папке с резервными копиями> is not a valid date!"

![image](https://github.com/user-attachments/assets/70581215-65be-44b7-81f7-7c7d2ac17d5e)

Решение:

1. Удалить/перенести все архивы из каталога с резервными копиями БД

![image](https://github.com/user-attachments/assets/4c75bd91-0854-4c38-b021-ed2bd8360ed8)

2. Повторить закрытие смены. Ошибок не должно быть.