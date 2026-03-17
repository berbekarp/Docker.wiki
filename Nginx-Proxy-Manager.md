# 🌐 Nginx Proxy Manager & Cloudflare SSL

Ez a cikk bemutatja, hogyan futtasd az Nginx Proxy Managert (NPM) Dockerben, és hogyan kösd össze a Cloudflare fiókoddal. A Cloudflare **DNS Challenge** módszerrel hivatalos, Let's Encrypt (HTTPS/SSL) tanúsítványokat igényelhetsz a belső szolgáltatásaidhoz anélkül, hogy a szervered 80-as vagy 443-as portját ki kellene nyitnod az internet felé.

-----

## 1\. Előkészületek és Telepítés

A szervereden hozz létre egy könyvtárat, majd abban a konfigurációs fájlt a `vi` szerkesztővel:

```bash
mkdir -p ~/nginx-proxy-manager
cd ~/nginx-proxy-manager
vi nginx-revproxy.yaml
```

## 2\. A nginx-revproxy.yaml tartalma

A szerkesztőben nyomj **`i`**-t (Beszúrás mód), majd másold be az alábbi kódot:

```yaml
services:
  npm:
    image: 'jc21/nginx-proxy-manager:latest'
    container_name: nginx-proxy-manager
    restart: unless-stopped
    ports:
      # Ezek a portok kellenek a webtartalom kiszolgálásához
      - '80:80'
      - '443:443'
      # Az NPM admin felületének portja
      - '81:81'
    environment:
      - TZ=Europe/Budapest
    volumes:
      - ./data:/data
      - ./letsencrypt:/etc/letsencrypt
```

Lépj ki és mentsd el a fájlt: **`Esc`**, majd **`:wq`** és **`Enter`**.

## 3\. Indítás

Indítsd el a konténert a dedikált YAML fájlból:

```bash
docker compose -f nginx-revproxy.yaml up -d
```

Ezután nyisd meg a böngésződben az NPM admin felületét: `http://<A-SZERVER-IP-CÍME>:81`

**Alapértelmezett belépési adatok első induláskor:**

  * Email: `admin@example.com`
  * Jelszó: `changeme`
    *(A rendszer azonnal kérni fogja, hogy ezeket változtasd meg sajátra\!)*

-----

## 4\. Cloudflare API Token Létrehozása

Ahhoz, hogy az NPM automatikusan igazolni tudja a Let's Encrypt felé a domain tulajdonjogát, egy Cloudflare API Tokenre van szüksége.

1.  Lépj be a [[Cloudflare Dashboard](https://dash.cloudflare.com/)](https://dash.cloudflare.com/)-ra.
2.  Jobb felül kattints a profilod ikonjára -\> **My Profile**.
3.  A bal oldali menüben válaszd az **API Tokens** opciót, majd kattints a **Create Token** gombra.
4.  Keresd meg az **Edit zone DNS** sablont, és kattints a *Use template* gombra.
5.  A **Zone Resources** résznél válaszd ki a következőket:
      * *Include* -\> *Specific zone* -\> Válaszd ki a saját domain nevedet (pl. `sajatdomain.hu`).
6.  Kattints a **Continue to summary**, majd a **Create Token** gombra.
7.  ⚠️ **FONTOS:** Másold ki és mentsd el a generált tokent, mert a Cloudflare csak most az egyszer mutatja meg\!

-----

## 5\. SSL Tanúsítvány Kérése az NPM-ben

Térj vissza az Nginx Proxy Manager webes felületére a tanúsítvány igényléséhez.

1.  A felső menüsorban kattints az **SSL Certificates** fülre.
2.  Kattints az **Add SSL Certificate** -\> **Let's Encrypt** gombra.
3.  Töltsd ki az űrlapot a következők szerint:
      * **Domain Names:** Írd be a domaint (pl. `*.sajatdomain.hu` és `sajatdomain.hu` a teljes wildcard lefedettséghez).
      * **Email Address:** A Let's Encrypt regisztrációs e-mail címed.
      * ✅ Pipáld be a **Use a DNS Challenge** opciót.
      * **DNS Provider:** Válaszd a **Cloudflare**-t.
      * **Credentials File Content:** A szöveges doboz tartalmát módosítsd erre, beillesztve a Cloudflare-től kapott tokent:
        ```ini
        dns_cloudflare_api_token = IDE_MASOLD_A_KORABBAN_KAPOTT_TOKENT
        ```
      * ✅ Pipáld be az *I Agree to the Let's Encrypt Terms of Service* dobozt.
4.  Kattints a **Save** gombra. *(Ez eltarthat 10-30 másodpercig, amíg kommunikál a Cloudflare-rel).*

-----

## 6\. Szolgáltatás kiajánlása (Proxy Host)

Most már összekötheted a belső szolgáltatásaidat a domainjeiddel:

1.  Menj a **Hosts -\> Proxy Hosts** menübe, és kattints az **Add Proxy Host** gombra.
2.  **Details fül:**
      * Domain Names: pl. `pihole.sajatdomain.hu`
      * Scheme: `http`
      * Forward Hostname / IP: A szerver belső IP címe (pl. `192.168.1.100`)
      * Forward Port: A belső port (pl. `8080` a Pi-hole esetén)
      * ✅ *Block Common Exploits* és *Websockets Support* bepipálása ajánlott.
3.  **SSL fül:**
      * SSL Certificate: Válaszd ki a legördülőből az 5. lépésben legenerált tanúsítványt.
      * ✅ Pipáld be: *Force SSL*, *HTTP/2 Support*, *HSTS Enabled*.
4.  Kattints a **Save** gombra.

🎉 **Készen vagy\!** Mostantól a szolgáltatásaidat biztonságos, lakat ikonos HTTPS kapcsolaton keresztül érheted el.

