# Отчет о лабораторных работах 1-2
# Cтудент группы ИДБ-18-07 Пацюк В.В.
## Лабораторная работа №1
Предложение: Автомойщик моет автомобиль

![](https://github.com/NAF-FLY/vadim.github.io/blob/main/lab1/01_A0.png?raw=true)

Предложение после: Автомойщик получая заказ моет автомобиль используя автошампунь
# Диаграмма классов:
![](http://www.plantuml.com/plantuml/png/POz1IWD144NNwLCKMIbu0bSnNi2TwwQxCKqwqr8zmOK8EXkH177dHl0ACHXCeimPVjt86cUZkFWKFFx_LJKgjULwFakcJ6DrQTdEo2LR2bsRmTYwwGNdUULFSyfCvvDO1pCuOSvNFHadjQWnim_y6zsOlcM89wobGOilrKuUiCL-IBRGcMuWlA2Lnn-w8RcJMspmhhF16Yk3roud2sbaIGT_cjuqyIdB8y8pLjYhFWwFIUwnxTAom8wK_VFhNPFe0xd8BWKp2fNNtxy1)
# Диаграмма прецедентов:
![](http://www.plantuml.com/plantuml/png/fP7DIiDG48NNdQSOij95mGSGQUiwa9thIt9jGzDScTpWmWgrRYmMV_PkV0CjBVXZuolCl94ZIR5TknZkuV1nvWotKtX3lXnbK0pJ_CoG6Q69lIEyW5RFnCC-kJ9FZbscriaWzHPQNI9tNZkzJ1457IMMjgtBhRooiB4fxByJCtlgqJkaj3_mcAHaOv-w7Eg-qG6Q0WD-vagcCf5hNlAQt_WZQ82m0PuKk9CPhtY5SYKJ5KjzfxpWQiD6DVh02_Kh_j9vbzbEsWuXD_oYrBTkNSiyWCt9tMQbt6gdkJoYOd-HhnhuAVS1HDXkurvt7tH-PGXwpU5OLGIX6kCZRGyTcoVwKpy0)
## Лабораторная работа №2
### **IDEF0 diagram**

Контекстная:

![](https://github.com/NAF-FLY/vadim.github.io/blob/main/lab2/01_A0.png?raw=true) 
### Подуровень IDF0 диаграммы:
![](https://github.com/NAF-FLY/vadim.github.io/blob/main/lab2/02_A0.png?raw=true)
* A1 Владелец автомойки получает на вход отзывы клиентов и подтверждение выполнения заказа от автомойщика-стажера, а на выходе выдает заказы и деньги.
* А2 Автомойщик-стажёр получает необходимые ресурсы и заказ в виде инструкций, а на выходе подготавливает моющие средства и оборудование для автомойщика.
* А3 Автомойщик получает необходимые моющие средства и оборудование от стажера, после чего моет автомобиль.
* А4 Клиент получает помытый автомобиль. Оставляет отзыв.
### DFD-диаграмма (блок:Управлять):]
![](https://github.com/NAF-FLY/vadim.github.io/blob/main/lab2/03_A1.png?raw=true)

**Владелец получает отзывы в виде шкалы оценок (1-5 звезд) и заносит их в базу данных через форму редактирования заказа.**
### DFD-диаграмма (блок:Подготовить):
![](https://github.com/NAF-FLY/vadim.github.io/blob/main/lab2/04_A2.png?raw=true)

**Стажер-автомойщик получает веб форму с данными по заказу, подтверждает получение и подготавливает необходимые моющиеся средства и оборудование.**
### Usecase diagram
[Текст](https://github.com/NAF-FLY/vadim.github.io/blob/main/lab2/Usecase%20Diagram) и [рисунок](https://github.com/NAF-FLY/vadim.github.io/blob/main/lab2/fP71IiD048RFtQSOSj93mGSGQUevc9ld9LdRq7HNPZVqO0LRnPFGgrVn1OeW1ZNr5MRUoAcncdiFGuOl_tpix0vyq1YgQQdyfB2N6lKKT1OSmfNg3NKs6Q6hR7xgIa7duo8OrOiHtQmbmr8Y4dIO6-oYwuwlyYRJtknjBCr5WE00Yz4uG5wWoKBXh6hFcnw1zX2b1hspqIzCMaYFrF0TRVY6F.png) диаграммы прецедентов
![](https://github.com/NAF-FLY/vadim.github.io/blob/main/lab2/fP71IiD048RFtQSOSj93mGSGQUevc9ld9LdRq7HNPZVqO0LRnPFGgrVn1OeW1ZNr5MRUoAcncdiFGuOl_tpix0vyq1YgQQdyfB2N6lKKT1OSmfNg3NKs6Q6hR7xgIa7duo8OrOiHtQmbmr8Y4dIO6-oYwuwlyYRJtknjBCr5WE00Yz4uG5wWoKBXh6hFcnw1zX2b1hspqIzCMaYFrF0TRVY6F.png?raw=true)