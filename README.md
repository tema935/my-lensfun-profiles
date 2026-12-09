# my lensfun profiles

мои профили объективов для [lensfun](https://lensfun.github.io/) (darktable, ART, RawTherapee и др.).

## что внутри

- **Minolta AF 100-200mm f/4.5** (Minolta A, FF) — дисторсия и TCA. Калибровка адаптирована из профиля Minolta AF 70-210mm f/4 Macro для диапазона 100–200 мм (приблизительно).

## установка

скопировать xml в пользовательский каталог lensfun:

```bash
git clone https://codeberg.org/tema93/my-lensfun-profiles.git
mkdir -p ~/.local/share/lensfun
cp my-lensfun-profiles/*.xml ~/.local/share/lensfun/
```

после этого перезапустить редактор — профиль подхватится автоматически.

## примечание

профиль ориентировочный: значения перенесены с близкого по схеме зума 70-210/4 Macro. если сделаю нормальную калибровку — обновлю.
