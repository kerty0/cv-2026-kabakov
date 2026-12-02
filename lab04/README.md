# Лабораторная 4: Классификация пород: перенос обучения и метрики

**Вариант:** 8

## 1. Задача

Дообучить существующию модель на своих данных с аугментацией, разобрать ошибки получивщийся модели.

## 2. Как запустить

Запускал в VSCode.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
# откройте solution.ipynb, впишите VARIANT и выполните Run All
```

## 3. Данные

Параметр | Значение
--- | --:
Номер варианта | 8
Породы | Maine_Coon, Ragdoll, american_pit_bull_terrier, staffordshire_bull_terrier
Трудная пара | american_pit_bull_terrier и staffordshire_bull_terrier
Размер train | 570
Размер val | 114
Размер test | 115

## 4. Результаты

name | val_loss | val_acc | val_macro_f1 | train_sec
--- | --: | --: | --: | --:
baseline | 0.3585 | 0.886 | 0.8844 | 108.6
head_aug | 0.2853 | 0.8947 | 0.8935 | 242.4
all_1e-4_aug | 0.281 | 0.8684 | 0.8685 | 617.8
gradual_aug | 0.2664 | 0.886 | 0.8857 | 570.2
head_lr_1e-4 | 0.6899 | 0.8421 | 0.8398 | 214.3
gradual_unfreeze6 | 0.2641 | 0.8684 | 0.8681 | 567.5
gradual_lr5e-4 | 0.3495 | 0.886 | 0.8851 | 594.1
gradual_unfreeze12 | 0.2731 | 0.8772 | 0.8771 | 456.4

name | test_acc | test_macro_f1 | test_worst_bread_f1
--- | --: | --: | --:
baseline | 0.904 | 0.9034 | staffordshire_bull_terrier: 0.8302
gradual_unfreeze6 | 0.939 | 0.9386 | american_pit_bull_terrier и staffordshire_bull_terrier: 0.8772

![](results/curves_baseline.png)
![](results/curves_best.png)
![](results/confusion.png)
![](results/worst10.png)

## 5. Выводы

- Точность baseline на val составляет 88.6%, что в 3.5 раза больше случайного угадывания (25%). Это указывает на то, что baseline модель уже способна определять породу с большой точностью.
- Параметров всего 11 178 564, а учится 2 052 (0.02%). Из-за этого эпоха занимает ~10 секунд вместо ~30.
- Експеремент gradual_unfreeze6 произвел наибольшее уменьшение val_loss (0.3585 -> -0.2664), потому что он позволил отдельно дообучить head, а потом подправить все веса с уменьшеным learning rate.
- Получившиеся accuracy (0.9391) и macro-F1 (0.9386) близки, потому что количество фото по породам распределено почти одинаково. 
