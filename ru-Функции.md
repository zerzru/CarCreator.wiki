# Добро пожаловать в функции!
## Эта страница акутальна для версии v003 и выше

## Навигация
<h3>
<a href="#ghelp">ghelp</a>
<a href="#how_get_a_money">how_get_a_money</a>
<a href="#new_car">new_car</a>
<a href="#details">details</a>
<a href="#works">works</a>
<a href="#gquit">gquit</a>
<a href="#how_create_a_auto">how_create_a_auto</a>
<a href="#mail">mail</a>
<a href="#competitors">competitors</a>
<a href="#virus">virus</a>
<a href="#support">support</a>
<a href="#save">save</a>
<a href="#clear">clear</a>
<!-- <a href="#money_help">money_help</a> -->
</h3>

<a name="ghelp"></a>
## Функция ghelp

Функция ghelp это стандартная функция, без которой вы не сможете управлять игрой. Во время установки, вы могли видеть окно:
```python
Input function: ghelp
```
![ghelp](https://github.com/ZerZru/CarCreator/blob/master/Images/ghelp_function.jpg)

Эта строка вызывает функцию ghrlp
Эта функция выводит список комманд для управления игрой. Без неё вы ничего не сможете(если не выучили наизусть)

<a name="how_get_a_money"></a>
## Функция how_get_a_money

Эта функция показывает способы заработка денег
```python
Input function: how_get_a_money
```
<a href="new_car"></a>
## Функция new_car

```python
Input function: new_car
```

Эта функция содержит 50% всей игры. Когда вы вызываете функцию new_car(), вам предложать ввести название для мастерской. Если вы уже вводили её, повторно  придумывать не придётся

После этого вам надо ввести название модели автомобиля, его номер и ID. Это делается для создания коллекции автомобилей вашего авторства, ваш игровой путь наверх. Автомобили сохраняются в файл cars.txt

Тестовый файл cars.txt:
![cars_txt](https://github.com/ZerZru/CarCreator/blob/master/Images/cars_txt.PNG)

Пасспорт автомобиля: <br>
![name_num_id_car](https://github.com/ZerZru/CarCreator/blob/master/Images/name_id_car.PNG)

После этого вам нужно ввести детали для вашего авто: двигатель, колёса и салон.

![e_s_w_car](https://github.com/ZerZru/CarCreator/blob/master/Images/e_s_w_car.PNG)

После этого игра выдаст вам пасспорт автомобиля, где будут указаны название модели, номер, ID, комплектующие и цена за производство 1 автомобиля.

![price_car](https://github.com/ZerZru/CarCreator/blob/master/Images/price_car.PNG)

После этого вы должны ввести количество автомобилей, которое вы хотите выпустить. Вам выдаст состояние вашего счёта и подтверждение ваших действий.

После подтверждения, реакция общества будет вызвана через 10 секунд. После 10 секунд вы получите прибыль(или убыль) и фанатов. Фанаты зависят от количества набранных очков автомобиля. Чтобы создать ещё 1 автомобиль, просто вызовите функцию заново
```python
Input function: 
```
Удачи!

<a name="details"></a>
## Функция details
```python
Input function: details
```
Эта функция выводит список деталей, которые вы можете использовать.
![details](https://github.com/ZerZru/CarCreator/blob/master/Images/details.PNG)

<a name="works"></a>
## Функция works
```python
Input function: works
```
Эта функция показывает доступные для вас работы

<a name="gquit"></a>
## Функция gquit
```python
Input function: gquit
```
Эта функция сохраняет ваш прогресс и выходит из игры.

<a name="how_create_a_auto"></a>
## Функция how_create_a_auto

```python
Input function: how_create_a_auto
```
Эта функция расскажет вам, как создавать автомобиль.

<a name="mail"></a>
## Функция mail
```python
Input function: mail
```
Эта функция вам понадобится, если у вас есть
* проблема
* вопрос
* предложение

Напишите нам и мы ответим вам как можно скорее

<a name="competitors"></a>
## Функция competitors
```python
Input function: competitors
```
Эта функция расскажет вам, кто такие конкуренты и как они влияют на вашу экономику.

<a name="virus"></a>
## function virus
```python
Input function: virus
```
Функция virus() самая сложная, интересная и непредсказуемая

Особенности:

* вы никогда не знаете, сможете ли вы взломать сервер конкурента
* возможность автоматического и ручного взлома
* получить секретную информацию и уничтожить конкурента

После вызова функции, вам предложать список компаний, которые вы захотите взломать: <br>
![virus](https://github.com/ZerZru/CarCreator/blob/master/Images/start_virus.PNG)

После выбора конкурента вас попросят подтвердить свой выбор. Взломаете ли вы сервер или нет? Не обнаружат ли вашу попытку? Никто не знает наверняка.

После попытки автоматического взлома, если вы вошли на сервер, вас попросят ввести пароль. вы можете найти его или установить DLC на автоматический взлом сервера. Скачать его можно на сайте <br> После входа на сервер и получения информации, если шанс на обнаружение вашей попытки. Здесь понадобится удача на все 100%

<a name="support"></a>
## Функция support
```python
Input function: support
```

После вызова этой функции, вас попросят описать вашу проблему. После описания, нажмите Enter. Найдите, откройте и скопируйте файл question.txt, сделайте скриншот ошибки и отправьте нам следующие 3 файла:

* question.txt
* screenshot of the error
* log.txt

Если вы отправите на нашу почту scg-publicmail@yandex.ru все эти 3 файла, мы сможем максимально быстро ответить на ваш вопрос и выпустить патч. Спасибо за использование этой функции.

<a name="save"></a>
## Функция save()
```python
Input function: save
```
Эта функция сохраняет прогресс. В отличии от функции gquit, она не закрывает игру после сохранения.

<a name="clear"></a>
## Функция clear
```python
Input function: clear
```

Функция clear() очищает ваш прогресс. У вас попросят подтверждение. Если вы попытаетесь удалить отсутствующее сохранение, программа напишет об этом.
![remove_progress](https://github.com/ZerZru/CarCreator/blob/master/Images/clear.PNG)
<!--
<a name="money_help"></a>
## function money_help
```python
Import function: money_hel[
```
Донат. Извините
-->