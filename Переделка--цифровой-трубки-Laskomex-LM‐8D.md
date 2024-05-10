# Внешний вид трубки
![](https://github.com/SCratORS/SmartIntercom/blob/main/images/manuals/01.jpg)

## 1. Разбираем трубку, выкрутив 2 винта в ложе трубки.
![](https://github.com/SCratORS/SmartIntercom/blob/main/images/manuals/02.jpg)
### Нас интересует колодка выбора номера квартиры, а точнее 6 пинов снизу. Это тестовые пины, которые судя по схеме (см. JP1 слева сверху) приходят в нужные участки схемы. А именно "L-", "S", "M1"
![](https://github.com/SCratORS/SmartIntercom/blob/main/images/manuals/scale_1200.jpg)
### Но среди их отсутствует пин, который приходит на кнопку открытия двери (при этом если взять старые ревизии трубки, там не было пинов, но были отдельные контактные площадки, и у них контакт открытия двери был и назывался он "ZD"). Ничего не остаётся как запаяться напрямик к кнопке. Вынимаем плату из трубки и ищем вот этот контакт.
![](https://github.com/SCratORS/SmartIntercom/blob/main/images/manuals/03.jpg)
## 2. Берем проводок, длинной 10см, и подпаиваемся.
![](https://github.com/SCratORS/SmartIntercom/blob/main/images/manuals/04.jpg)
## 3. Другой конец провода припаиваем к пину "ZD" платы СмартМодуля. 
![](https://github.com/SCratORS/SmartIntercom/blob/main/images/manuals/05.jpg)
## 4. Присоединяем плату СмартМодуля на тестовые пины платы трубки, и запаиваем пины "L-", "S", "M1". Запаивать все можно, но нет смысла.
![](https://github.com/SCratORS/SmartIntercom/blob/main/images/manuals/06.jpg)
## 5. Собираем всё назад.
![](https://github.com/SCratORS/SmartIntercom/blob/main/images/manuals/07.jpg)
## 6. Разъём питания вытащить наружу по вкусу.