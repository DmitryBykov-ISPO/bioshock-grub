# BioShock GRUB Theme

GRUB2 boot loader theme inspired by **2K Games' BioShock** series (Rapture & Columbia). 25 hand-picked wallpapers in three resolutions: **1366×768**, **1920×1080**, **2560×1440**. Turquoise + gold art-deco palette, deep-navy background.

The installer detects your screen, lets you pick a single wallpaper or set up a **random pool** that rotates every boot.

> Тема загрузчика GRUB2 в стилистике серии **BioShock** от **2K Games** (Восторг и Колумбия). 25 отобранных вручную обоев в трёх разрешениях: **1366×768**, **1920×1080**, **2560×1440**. Палитра ар-деко: бирюза + золото на тёмно-синем фоне.
>
> Установщик сам определяет разрешение экрана, даёт выбрать конкретные обои или собрать **рандом-пул**, в котором каждая загрузка показывает другую картинку.

---

## Quick install | Быстрый старт

```bash
git clone https://github.com/DmitryBykov-ISPO/bioshock-grub.git
cd bioshock-grub
sudo ./install.sh
```

You'll be asked to pick install mode:

```
>>> Pick install mode:
  1) Single wallpaper       (one fixed background)
  2) Random one-time pick   (rolls now, then fixed)
  3) Random pool            (different wallpaper every boot)
```

For **mode 3** the installer asks which wallpapers go into the pool — `all`, individual numbers (`3,5,7`), or ranges (`1-10,15,20-25`). A small systemd service is then enabled that rotates `background.jpg` once per boot.

Reboot to see your new GRUB.

> Установщик предложит выбрать режим установки:
>
> - **1) Single wallpaper** — один фиксированный фон.
> - **2) Random one-time pick** — выбирает случайный фон сейчас и закрепляет его.
> - **3) Random pool** — каждая загрузка показывает случайный фон из пула.
>
> В режиме **3** установщик спросит, какие обои добавить в пул: можно ввести `all` (все), конкретные номера (`3,5,7`) или диапазоны (`1-10,15,20-25`). Затем включается небольшой systemd-сервис, который раз в загрузку обновляет файл `background.jpg`.
>
> После установки перезагрузись — увидишь новый GRUB.

---

## Gallery | Галерея

Click any thumbnail to view the 1920×1080 version. File names are wallhaven hashes — the same identifiers `install.sh` shows in its picker.

> Кликни на превью, чтобы посмотреть в разрешении 1920×1080. Имена под картинками — wallhaven-хэши, те же, что показывает `install.sh` в меню выбора.

<table>
<tr>
<td align="center"><a href="bioshock/backgrounds/0jdq50_1920x1080.jpg"><img src="preview/0jdq50.jpg" width="240"></a><br><sub><code>0jdq50</code></sub></td>
<td align="center"><a href="bioshock/backgrounds/0qp78q_1920x1080.jpg"><img src="preview/0qp78q.jpg" width="240"></a><br><sub><code>0qp78q</code></sub></td>
<td align="center"><a href="bioshock/backgrounds/0wy5wq_1920x1080.jpg"><img src="preview/0wy5wq.jpg" width="240"></a><br><sub><code>0wy5wq</code></sub></td>
<td align="center"><a href="bioshock/backgrounds/1joy93_1920x1080.jpg"><img src="preview/1joy93.jpg" width="240"></a><br><sub><code>1joy93</code></sub></td>
</tr>
<tr>
<td align="center"><a href="bioshock/backgrounds/39ld8v_1920x1080.jpg"><img src="preview/39ld8v.jpg" width="240"></a><br><sub><code>39ld8v</code></sub></td>
<td align="center"><a href="bioshock/backgrounds/3kvymv_1920x1080.jpg"><img src="preview/3kvymv.jpg" width="240"></a><br><sub><code>3kvymv</code></sub></td>
<td align="center"><a href="bioshock/backgrounds/45kk57_1920x1080.jpg"><img src="preview/45kk57.jpg" width="240"></a><br><sub><code>45kk57</code></sub></td>
<td align="center"><a href="bioshock/backgrounds/4966jk_1920x1080.jpg"><img src="preview/4966jk.jpg" width="240"></a><br><sub><code>4966jk</code></sub></td>
</tr>
<tr>
<td align="center"><a href="bioshock/backgrounds/4d111m_1920x1080.jpg"><img src="preview/4d111m.jpg" width="240"></a><br><sub><code>4d111m</code></sub></td>
<td align="center"><a href="bioshock/backgrounds/4dgd1g_1920x1080.jpg"><img src="preview/4dgd1g.jpg" width="240"></a><br><sub><code>4dgd1g</code></sub></td>
<td align="center"><a href="bioshock/backgrounds/4lmm5l_1920x1080.jpg"><img src="preview/4lmm5l.jpg" width="240"></a><br><sub><code>4lmm5l</code></sub></td>
<td align="center"><a href="bioshock/backgrounds/4ol61l_1920x1080.jpg"><img src="preview/4ol61l.jpg" width="240"></a><br><sub><code>4ol61l</code></sub></td>
</tr>
<tr>
<td align="center"><a href="bioshock/backgrounds/4v7354_1920x1080.jpg"><img src="preview/4v7354.jpg" width="240"></a><br><sub><code>4v7354</code></sub></td>
<td align="center"><a href="bioshock/backgrounds/4y12k4_1920x1080.jpg"><img src="preview/4y12k4.jpg" width="240"></a><br><sub><code>4y12k4</code></sub></td>
<td align="center"><a href="bioshock/backgrounds/4yg2ex_1920x1080.jpg"><img src="preview/4yg2ex.jpg" width="240"></a><br><sub><code>4yg2ex</code></sub></td>
<td align="center"><a href="bioshock/backgrounds/5d78j1_1920x1080.jpg"><img src="preview/5d78j1.jpg" width="240"></a><br><sub><code>5d78j1</code></sub></td>
</tr>
<tr>
<td align="center"><a href="bioshock/backgrounds/5wk5o3_1920x1080.jpg"><img src="preview/5wk5o3.jpg" width="240"></a><br><sub><code>5wk5o3</code></sub></td>
<td align="center"><a href="bioshock/backgrounds/6ojmwl_1920x1080.jpg"><img src="preview/6ojmwl.jpg" width="240"></a><br><sub><code>6ojmwl</code></sub></td>
<td align="center"><a href="bioshock/backgrounds/83dkvo_1920x1080.jpg"><img src="preview/83dkvo.jpg" width="240"></a><br><sub><code>83dkvo</code></sub></td>
<td align="center"><a href="bioshock/backgrounds/8x8mz2_1920x1080.jpg"><img src="preview/8x8mz2.jpg" width="240"></a><br><sub><code>8x8mz2</code></sub></td>
</tr>
<tr>
<td align="center"><a href="bioshock/backgrounds/8x9mkk_1920x1080.jpg"><img src="preview/8x9mkk.jpg" width="240"></a><br><sub><code>8x9mkk</code></sub></td>
<td align="center"><a href="bioshock/backgrounds/95kpjd_1920x1080.jpg"><img src="preview/95kpjd.jpg" width="240"></a><br><sub><code>95kpjd</code></sub></td>
<td align="center"><a href="bioshock/backgrounds/95od18_1920x1080.jpg"><img src="preview/95od18.jpg" width="240"></a><br><sub><code>95od18</code></sub></td>
<td align="center"><a href="bioshock/backgrounds/d5v37m_1920x1080.jpg"><img src="preview/d5v37m.jpg" width="240"></a><br><sub><code>d5v37m</code></sub></td>
</tr>
<tr>
<td align="center"><a href="bioshock/backgrounds/eo6l98_1920x1080.jpg"><img src="preview/eo6l98.jpg" width="240"></a><br><sub><code>eo6l98</code></sub></td>
<td></td>
<td></td>
<td></td>
</tr>
</table>

---

## Re-pick wallpaper or change mode | Сменить обои или режим

Just re-run the installer — it overwrites everything cleanly and reapplies your new choice:

```bash
sudo ./install.sh
```

> Просто запусти установщик ещё раз — он чисто переустановит тему и применит новый выбор.

---

## Uninstall | Удаление

```bash
sudo ./uninstall.sh
```

This restores `/etc/default/grub` from the backup, removes `/boot/grub/themes/bioshock`, disables and removes the rotator service, and regenerates `grub.cfg`.

> Восстанавливает `/etc/default/grub` из автоматического бэкапа, удаляет `/boot/grub/themes/bioshock`, отключает и убирает systemd-сервис ротации, перегенерирует `grub.cfg`.

---

## Customizing | Тонкая настройка

Edit `/boot/grub/themes/bioshock/theme.txt` (font sizes, colors, menu layout) and then regenerate the GRUB config:

```bash
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

> Поправь `/boot/grub/themes/bioshock/theme.txt` (размер шрифта, цвета, расположение меню) и перегенерируй конфиг GRUB командой выше.

---

## Theme palette | Палитра темы

| Hex       | Use                                  | Назначение                                  |
|-----------|--------------------------------------|---------------------------------------------|
| `#26A69A` | Turquoise — title, progress bar fill | Бирюза — заголовок, заливка прогрессбара    |
| `#D4AF37` | Gold — selected item, art-deco frame | Золото — выделенный пункт, рамка ар-деко    |
| `#0A1A2A` | Deep navy — background fallback      | Тёмно-синий — запасной фон                  |
| `#E8DCC4` | Warm beige — body text               | Тёплый беж — основной текст                 |
| `#D4C8AC` | Off-cream — unselected items         | Кремовый — невыделенные пункты              |

---

## Credits & License | Авторы и лицензия

Wallpapers depict scenes and characters from the **BioShock** series (BioShock 1 & 2 / BioShock Infinite) by **2K Games** / **Irrational Games** / **2K Marin** / **Cloud Chamber Games**. All such artwork remains the property of **2K Games / Take-Two Interactive**. This is a non-commercial fan project for personal desktop use.

Code (scripts, theme.txt, icons) — MIT, see [LICENSE](LICENSE).

> Обои изображают сцены и персонажей серии **BioShock** (BioShock 1 и 2 / BioShock Infinite) разработки **2K Games** / **Irrational Games** / **2K Marin** / **Cloud Chamber Games**. Права на арт принадлежат **2K Games / Take-Two Interactive**. Это некоммерческий фанатский проект для личного использования на десктопе.
>
> Код (скрипты, `theme.txt`, иконки) распространяется под лицензией **MIT**, см. файл [LICENSE](LICENSE).
