# Docker Konténer Figyelő Rendszerek Konfigurációja

Ez a dokumentum a két különböző Docker megfigyelő konténer (Watchtower és Diun) végleges, bevált Portainer Stack (Docker Compose) kódjait tartalmazza, Gmail SMTP e-mail értesítésekkel.

## 1. Watchtower
**Cél:** A konténerek napi egyszeri (hajnali 2 órás) ellenőrzése, és egyszerű e-mail küldése az elérhető frissítésekről. 
**Működési mód:** "Monitor-only" (Kizárólag megfigyelés, automatikus frissítés nélkül).

```yaml
version: "3.8"
services:
  watchtower:
    image: containrrr/watchtower:latest
    container_name: watchtower
    restart: unless-stopped
    volumes:
      # Szükséges ahhoz, hogy lássa a többi futó konténert
      - /var/run/docker.sock:/var/run/docker.sock
    environment:
      - TZ=Europe/Budapest
      # Csak megfigyelés, ne frissítsen automatikusan semmit:
      - WATCHTOWER_MONITOR_ONLY=true
      # Időzítés: Minden nap hajnali 02:00-kor
      - WATCHTOWER_SCHEDULE=0 0 2 * * *
      
      # --- E-MAIL BEÁLLÍTÁSOK (Gmail) ---
      - WATCHTOWER_NOTIFICATIONS=email
      - WATCHTOWER_NOTIFICATION_EMAIL_SERVER=smtp.gmail.com
      - WATCHTOWER_NOTIFICATION_EMAIL_SERVER_PORT=587
      - WATCHTOWER_NOTIFICATION_EMAIL_FROM=a_te_email_cimed@gmail.com
      - WATCHTOWER_NOTIFICATION_EMAIL_TO=a_te_email_cimed@gmail.com
      - WATCHTOWER_NOTIFICATION_EMAIL_SERVER_USER=a_te_email_cimed@gmail.com
      # Ide a 16 karakteres Google Alkalmazásjelszó (App Password) jön:
      - WATCHTOWER_NOTIFICATION_EMAIL_SERVER_PASSWORD=ide_jon_a_jelszo
```

> **Haladó tipp (Opt-in automatikus frissítés):**
> Ha egy adott konténert (pl. `qbittorrent`) mégis *automatikusan* szeretnél frissíteni a Watchtowerrel, a fenti kódban cseréld le a `WATCHTOWER_MONITOR_ONLY=true` sort erre: `WATCHTOWER_LABEL_ENABLE=true`. Ezután a frissítendő konténer kódjába (annak saját stackjébe) tedd bele ezt a címkét:
> ```yaml
>     labels:
>       - "com.centurylinklabs.watchtower.enable=true"
> ```

---

## 2. Diun (Okosotthon / Home Assistant környezethez)
**Cél:** A konténerek sűrűbb (6 óránkénti) ellenőrzése, és részletes, formázott HTML e-mail riportok küldése az új verziókról és változásokról (changelog).
**Működési mód:** Helyi adatbázisban (mappában) jegyzi meg a már látott verziókat, így sosem spammel.

```yaml
version: "3.8"
services:
  diun:
    image: crazymax/diun:latest
    container_name: diun
    command: serve
    restart: unless-stopped
    volumes:
      # Szükséges ahhoz, hogy lássa a többi futó konténert
      - /var/run/docker.sock:/var/run/docker.sock
      # Ide menti a kis adatbázisát (a mappa útvonala a gazdagépen tetszőlegesen átírható):
      - /HA/diun/data:/data
    environment:
      - TZ=Europe/Budapest
      - LOG_LEVEL=info
      - LOG_JSON=false
      # Időzítés: Minden 6. órában (00:00, 06:00, 12:00, 18:00)
      - DIUN_WATCH_SCHEDULE=0 0 */6 * * *
      # Alapértelmezetten figyelje az összes futó konténert:
      - DIUN_PROVIDERS_DOCKER=true
      - DIUN_PROVIDERS_DOCKER_WATCHBYDEFAULT=true
      
      # --- E-MAIL BEÁLLÍTÁSOK (Gmail) ---
      - DIUN_NOTIF_MAIL_HOST=smtp.gmail.com
      - DIUN_NOTIF_MAIL_PORT=587
      - DIUN_NOTIF_MAIL_USERNAME=a_te_email_cimed@gmail.com
      # Ide a 16 karakteres Google Alkalmazásjelszó (App Password) jön:
      - DIUN_NOTIF_MAIL_PASSWORD=ide_jon_a_jelszo
      - DIUN_NOTIF_MAIL_FROM=a_te_email_cimed@gmail.com
      - DIUN_NOTIF_MAIL_TO=a_te_email_cimed@gmail.com
```

> **Hasznos parancs (Teszt e-mail küldése Diunhoz):**
> Ha módosítod a jelszót vagy az e-mail címet, a terminálból így kényszeríthetsz ki egy teszt levelet, anélkül, hogy megvárnád a következő ütemezett időpontot:
> `docker exec -it diun diun notif test`
