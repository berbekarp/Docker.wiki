# 🛡️ Belső DNS: Pi-hole beállítása Cloudflare alapon

Ez a dokumentáció bemutatja, hogyan telepítsd és konfiguráld a Pi-hole-t hálózati szintű reklámblokkolóként és belső DNS szerverként. A konfiguráció egy dedikált `pihole.yaml` fájlt használ, a stabil és gyors feloldásról pedig a Cloudflare DNS gondoskodik.

---

## 1. Előkészületek

Először hozz létre egy mappát a Pi-hole adatai számára, lépj be, majd nyiss meg egy új fájlt a `vi` szerkesztővel:

```bash
mkdir -p ~/pihole
cd ~/pihole
vi pihole.yaml
```

## 2. A pihole.yaml tartalma

A `vi` szerkesztőben nyomd meg az **`i`** betűt, hogy "Insert" (Beszúrás) módba lépj, majd másold be az alábbi tartalmat. 

*(Figyeld a `PIHOLE_DNS_` sorokat – ezek állítják be a Cloudflare-t upstream szervernek, a webes felület pedig a 8080-as porton fog futni, hogy ne akadjon össze egy esetleges Nginx Reverse Proxy-val.)*

```yaml
services:
  pihole:
    container_name: pihole
    image: pihole/pihole:latest
    hostname: pihole
    restart: unless-stopped
    ports:
      - "53:53/tcp"
      - "53:53/udp"
      # A webes felületet a 8080-as porton érjük majd el (pl. http://IP:8080/admin)
      # Így a 80-as port szabad marad Nginx Proxy Managernek.
      - "8080:80" 
    environment:
      - TZ=Europe/Budapest
      # Jelszó a webes felülethez (változtasd meg!):
      - WEBPASSWORD=SajatTitkosJelszo123
      # Itt állítjuk be a Cloudflare DNS-t (Elsődleges és Másodlagos)
      - PIHOLE_DNS_1=1.1.1.1
      - PIHOLE_DNS_2=1.0.0.1
    volumes:
      - './etc-pihole:/etc/pihole'
      - './etc-dnsmasq.d:/etc/dnsmasq.d'
    cap_add:
      - NET_ADMIN 
```

A mentéshez és kilépéshez nyomd meg az **`Esc`** gombot, majd írd be a **`:wq`** parancsot (write & quit), és nyomj **`Enter`**-t.

## 3. Indítás

Mivel nem az alapértelmezett `docker-compose.yml` nevet használjuk, a futtatásnál meg kell adni a fájl nevét a `-f` paraméterrel:

```bash
docker compose -f pihole.yaml up -d
```

---

## 4. Fontos hibaelhárítás: Az "53-as port foglalt" probléma

Ubuntu és újabb Raspberry Pi OS rendszereken gyakran fut egy `systemd-resolved` nevű szolgáltatás, ami lefoglalja az 53-as (DNS) portot, így a Pi-hole nem tud elindulni. Ha a `docker compose` hibát dob az 53-as portra, tedd a következőket:

**1. Állítsd le a rendszerszintű DNS feloldót:**
```bash
sudo systemctl stop systemd-resolved
sudo systemctl disable systemd-resolved
```

**2. Állíts be ideiglenes DNS-t a szervernek:**
Mivel most leállítottad a DNS-t, meg kell mondani a gépnek, hol keresse az internetet (különben nem tud domain neveket feloldani). Szerkeszd a resolv fájlt a `vi`-vel:
```bash
sudo vi /etc/resolv.conf
```
Nyomj **`i`**-t a szerkesztéshez, és írd át a `nameserver` sort erre:
```text
nameserver 1.1.1.1
```
Lépj ki és mentsd el: **`Esc`**, majd **`:wq`** és **`Enter`**.

**3. Indítsd újra a Docker konténert a dedikált YAML fájlból:**
```bash
docker compose -f pihole.yaml up -d --force-recreate
```

---

## 5. Használat és Beállítások

1. **Webes felület elérése:** Nyisd meg a böngésződben a `http://<A-TE-IP-CIMED>:8080/admin` címet.
2. **Bejelentkezés:** Lépj be a jelszóval, amit a YAML fájlban a `WEBPASSWORD` változónál megadtál. *(Ha elfelejtetted vagy utólag módosítanád, a terminálban add ki a `docker exec -it pihole pihole -a -p` parancsot).*
3. **Local DNS (Belső DNS):** A bal oldali menüben a **"Local DNS" -> "DNS Records"** menüpontban tudsz saját belső domaineket (pl. `szerver.otthon` -> `192.168.x.x`) beállítani a szervereidhez.

## 6. Integrálás az otthoni hálózatba

Ahhoz, hogy az összes eszközöd (telefonok, laptopok, okostévék) automatikusan a Pi-hole-t használja reklámszűrésre:
1. Lépj be az otthoni **Routered admin felületére**.
2. Keresd meg a **DHCP beállításokat** (LAN settings).
3. A **DNS Server** (Elsődleges DNS) mezőbe írd be annak a gépnek (pl. Raspberry Pi) az IP címét, amin a Pi-hole fut.
4. Mentsd el, és indítsd újra a routert, vagy csatlakozz újra a wifire az eszközeiddel.
