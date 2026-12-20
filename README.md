# my lensfun profiles

мои профили объективов для [lensfun](https://lensfun.github.io/) (darktable, ART, RawTherapee и др.).

## что внутри

- **Minolta AF 100-200mm f/4.5** (Minolta A, FF) — дисторсия. Калибровка адаптирована из профиля Minolta AF 70-210mm f/4 Macro для диапазона 100–200 мм (приблизительно).
- **Sony DT 18-55mm f/3.5-5.6 SAM / SAM II** (SAL1855/SAL18552, Sony A, APS-C) — дисторсия, TCA, виньетирование. Калибровка из системной базы lensfun; добавлены алиасы модели для корректного автоприменения в RawTherapee (Sony DSLR-A300 пишет в EXIF `SAM (SAL1855) or SAM II`).

## установка

скопировать xml в пользовательский каталог lensfun:

```bash
git clone https://codeberg.org/tema93/my-lensfun-profiles.git
mkdir -p ~/.local/share/lensfun
cp my-lensfun-profiles/*.xml ~/.local/share/lensfun/
```

после этого перезапустить редактор — профиль подхватится автоматически.

## примечание

профиль Minolta 100-200mm ориентировочный: значения перенесены с близкого по схеме зума 70-210/4 Macro. если сделаю нормальную калибровку — обновлю.
