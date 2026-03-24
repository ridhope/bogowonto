# Menjalankan Server Lokal + Cloudflare Tunnel

Buka 3 terminal terpisah, jalankan masing-masing:

## 1. PHP Server — mekah.id

```bash
cd ~/Documents/Repo/MLDN/hajj-umrah-guide
php -S localhost:8000 router.php
```

## 2. Static Server — bogowonto.my.id

```bash
cd ~/Documents/Repo/Bogowonto
python3 -m http.server 8080
```

## 3. Cloudflare Tunnel (melayani kedua domain)

```bash
cloudflared tunnel run mekah-id-server
```

---

Config tunnel: `~/.cloudflared/config.yml`

| Domain | Port |
|--------|------|
| mekah.id | localhost:8000 |
| bogowonto.my.id | localhost:8080 |
