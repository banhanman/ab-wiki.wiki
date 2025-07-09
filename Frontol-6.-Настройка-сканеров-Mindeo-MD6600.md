Для корректной работы сканера во Frontol 6  используйте эмуляцию СОМ-порта.

Код включения простой эмуляции COM-порта:

![image](https://github.com/user-attachments/assets/15985094-3679-48d7-9e9d-587e809dca96)

Драйвер эмуляции СОМ-порта можно скачать с сайта: http://www.mindeo.cn/.

Управляющие штрих-коды для пошаговой настройки во Frontol 6:

1. Сброс сканера до заводских установок:

![image](https://github.com/user-attachments/assets/f793a4ea-9ea9-4409-af94-16a1bc2a4368)

2. Установка USB в режим виртуального COM-порта (USB device type - USB virtual COM):

![image](https://github.com/user-attachments/assets/d579055c-31b4-457a-9753-7420969eb436)

3. Отображение специальных символов (USB function code - Output non-printing characters):

![image](https://github.com/user-attachments/assets/dc26f414-9825-4141-8f7e-b654cebe739d)

4. Запрет отображения специальных символов (USB function code - Prohibition output of non-printable character):

5. Использовать <Enter> в качестве суффикса:

Если все же необходим режим (USB-HID) - попробуйте заменить символ разделителя GS, заданный по умолчанию, на значение "F8".

(информация по настройке взята с [сайта](https://mindeo.info/evotor#!/tab/240754704-2))