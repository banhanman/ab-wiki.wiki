import os

pages = [
    "Продукт-Установка-Windows",
    "Продукт-Установка-Linux",
    "API-Методы-GetUser"
]

group_index = {}
for page in pages:
    group, subgroup, _ = page.split('-', 2)
    group_index.setdefault(group, {}).setdefault(subgroup, []).append(page)

with open('_Sidebar.md', 'w') as f:
    f.write("# Навигация\n\n")
    for group, subgroups in group_index.items():
        f.write(f"- **{group}**\n")
        for subgroup, pages in subgroups.items():
            f.write(f"  - [{subgroup}](/{group}-{subgroup}-Главная)\n")


## FAQ проведение диагностики 
- [[Шаблон диагностики]]
- [[Этапы проверки\заполнения]]

## АТОЛ
   - [[Принтер чеков Атол RP-326-USE - горит ERROR и пищит 9 писков]]
   - [[Атол Sigma 7 - Не крутит двигатель печатающего механизма]]
   - [[Атол Sigma 8 - Индикация АКБ показывает что постоянно заряжается]]
- [[Атол Sigma 8 - Проблема с зарядом АКБ]]

## ШТРИХ
   - [[Весы Штрих-Принт - Выходят пустые этикетки]]
   - [[Весы Штрих-Принт - Замена дисплеев]]

## НЕВА
- [[Нева 01Ф - Висит при включении на логотипе]]
- [[Нева 01ф - Не заряжается]]

## MERTECH
- [[Центр загрузок Mertech]]

## POSCENTER
- [[Центр загрузок Poscenter]]