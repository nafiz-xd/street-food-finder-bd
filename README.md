# Street Food Finder BD 🍢

Find Dhaka's most-loved street food — fuchka, chotpoti, biryani, kebab, jhalmuri, momo, pitha, jalebi and faluda — in one page. Real spots, real photos, honest prices.

**Live:** `https://nafiz-xd.github.io/street-food-finder-bd/` (GitHub Pages — just open `index.html`, no build step, no server)

## Features

- **12 real Dhaka spots** — names and areas verified from The Business Standard, Wikipedia and Dhaka food guides (e.g. Mama Fuchka, Lalmatia since 1984; Jummon Fuchka, Armanitola since 1960; Haji Biryani, 70 Kazi Alauddin Rd, Nazira Bazar since 1939; Beauty Lacchi & Faluda, Johnson Rd since 1922).
- **Real downloaded photos** — every card shows a local `assets/*.jpg` photo of the actual dish. No emoji food, no hotlinked images.
- **Filter by area** (Old Dhaka, Mohammadpur, Dhanmondi, Gulshan, Shahbagh, Bailey Road) **and by price range** (under ৳50 / ৳50–100 / ৳100–200 / ৳200+), plus text search and sorting (top rated, price, name).
- **Ratings** on every spot, **Google Maps link** per spot, copy-address button.
- **Favourites** saved in `localStorage` (key `sffbd_favs`) — they survive reloads. Shareable state via URL: `?area=Old+Dhaka&price=under50&q=fuchka&fav=haji&lang=bn`.
- **EN + বাংলা toggle** — full UI in English and Bangla.

## Photos — sources & licences

All photos are freely licensed and stored locally in `assets/`. Found via [Openverse](https://api.openverse.org) and Wikimedia Commons.

| File | Subject | Source | Licence |
|---|---|---|---|
| `fuchka.jpg` | Pani puri cart | Flickr via Openverse — "Pani puri" | CC BY-SA |
| `fuchka2.jpg` | Pani puri stall, Bangarpet | Flickr via Openverse — "Bangarpet Pani Puris" | CC BY-SA |
| `fuchka3.jpg` | Pani puri plate | Wikimedia Commons — "Crispy Pani Puri" | CC BY-SA |
| `chotpoti.jpg` | Spicy chana dal chaat | Wikimedia Commons | CC BY-SA |
| `jhalmuri.jpg` | Bhel puri vendor stall | Flickr via Openverse — "Bhel Puri" | CC BY-SA |
| `biryani.jpg` | Chicken biryani | Flickr via Openverse — "Chicken Biryani" | CC BY-SA |
| `biryani2.jpg` | Chicken biryani tray | Flickr via Openverse — "Chicken Biryani" | CC BY-SA |
| `kebab.jpg` | Seekh kebabs on skewers | Flickr via Openverse — "Kebabs" | CC BY-SA |
| `faluda.jpg` | Falooda dessert drink | Wikimedia Commons — "Falooda" | CC BY-SA |
| `momo.jpg` | Steamed momos with chutney | WordPress Photos (CC0) | CC0 |
| `pitha.jpg` | Patishapta pitha | Wikimedia Commons — "Patishapta Pitha" | CC BY-SA |
| `jalebi.jpg` | Jalebi | Wikimedia Commons — "Jalebi (sweet)" | CC BY-SA |

Note: the dish photos are representative photos of each dish (not photos taken at that exact stall) — the stalls themselves are the real, named Dhaka spots. One candidate photo found during research was a cartoon pani puri with a watermark and was rejected.

## Notes / honesty

- Prices and ratings are **indicative** (checked Nov 2026) — street prices change; confirm at the stall.
- "Chawkbazar Kebab Lane" and "Rabindra Sarobar Chotpoti" are named food lanes/areas rather than single shops, as the guides describe them.
- "Nanna Biryani" is listed at Nazira Bazar, Old Dhaka, where the guides place it; its morog polao is the famous dish.

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

Built by [nafiz-xd](https://github.com/nafiz-xd).
