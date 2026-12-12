# YouTube Ad Servers Blocklist

> **Liste exhaustive des domaines serveurs de publicité YouTube / Google Ads**  
> Prête à l'emploi pour Pi-hole, AdGuard, uBlock Origin, NextDNS, fichiers hosts, pare-feu.

---

## 📥 Téléchargement direct (raw URLs)

| Fichier | Description | Lignes | Usage recommandé |
|---------|-------------|--------|------------------|
| **[youtube_ad_servers.txt](youtube_ad_servers.txt)** | Liste complète + patterns uBlock/AdGuard | 264 | uBlock Origin, AdGuard (extension), navigateurs |
| **[youtube_ad_servers_domains_only.txt](youtube_ad_servers_domains_only.txt)** | **Seulement les domaines** (propre, 1 par ligne) | 252 | Pi-hole, AdGuard Home, NextDNS, Control D, hosts, DNS, pare-feu |

> **URLs raw pour inclusion automatique** (remplacez `<USER>` par votre nom d'utilisateur GitHub) :
```
https://raw.githubusercontent.com/<USER>/notubeads/main/youtube_ad_servers_domains_only.txt
https://raw.githubusercontent.com/<USER>/notubeads/main/youtube_ad_servers.txt
```

---

## ⚡ Installation rapide

### Pi-hole
1. **Settings** → **Blocklists** → **Add blocklist**
2. Collez : `https://raw.githubusercontent.com/<USER>/notubeads/main/youtube_ad_servers_domains_only.txt`
3. **Save and Update** → **Tools** → **Update Gravity**

### AdGuard Home / AdGuard DNS
1. **Filters** → **DNS blocklist** → **Add blocklist**
2. URL : `https://raw.githubusercontent.com/<USER>/notubeads/main/youtube_ad_servers_domains_only.txt`
3. **Save** → **Update now**

### NextDNS / Control D / LibreDNS / RethinkDNS
- **Settings** → **Blocklists** → **Add custom blocklist**
- Collez l'URL raw `domains_only`

### uBlock Origin (extension navigateur)
1. Ouvrez uBlock → **Mes filtres** (onglet)
2. Collez le contenu de `youtube_ad_servers.txt` (inclut les patterns `||domain^$domain=youtube.com`)
3. **Appliquer les changements**

### Fichier hosts local
| OS | Fichier |
|----|---------|
| Windows | `C:\Windows\System32\drivers\etc\hosts` |
| Linux/macOS | `/etc/hosts` |

```bash
# Ajoutez à la fin (nécessite sudo/admin) :
0.0.0.0 doubleclick.net
0.0.0.0 googlesyndication.com
0.0.0.0 googlevideo.com
# ...etc (copiez depuis youtube_ad_servers_domains_only.txt)
```

### Pare-feu / Routeur (pfSense, OPNsense, OpenWrt, MikroTik, UniFi)
1. Créez un **Alias / Address List** → importez `youtube_ad_servers_domains_only.txt`
2. Règle **Block/Reject** : Destination = cet alias, Port = any, Protocol = any
3. Appliquez

---

## 📋 Contenu de la liste (252 domaines uniques)

| Catégorie | Exemples |
|-----------|----------|
| **Google Ads / DoubleClick / AdSense / AdX** | `doubleclick.net`, `googleadservices.com`, `googlesyndication.com`, `pubads.g.doubleclick.net`, `securepubads.g.doubleclick.net`, `cm.g.doubleclick.net`, `fls.doubleclick.net` |
| **Domaines régionaux (30+ pays)** | `adservice.google.fr`, `.de`, `.jp`, `.br`, `.in`, `.ae`, `.sa`, `.co.uk`, `.ca`, `.au`, `.es`, `.it`, `.nl`, `.pl`, `.ru`, `.kr`, `.co.id`, `.co.th`, `.co.za`… |
| **YouTube core (ads, tracking, API)** | `youtube.com/api/stats/ads`, `ads.youtube.com`, `adserver.youtube.com`, `ads1-4.youtube.com`, `youtube.com/pagead`, `youtube.com/log_event`, `youtube.com/ptracking` |
| **YouTube verticals** | `ads.kids.youtube.com`, `ads.music.youtube.com`, `ads.tv.youtube.com`, `ads.gaming.youtube.com`, `youtube.com/shorts`, `youtube.com/live_chat` |
| **Infrastructure vidéo (googlevideo.com)** | `googlevideo.com`, `manifest.googlevideo.com`, `redirector.googlevideo.com`, `video-ads.l.google.com`, `video-stats.l.google.com` |
| **Serveurs dynamiques (wildcards = milliers réels)** | `r*.sn-*.googlevideo.com`, `r*.sn-*.gvt1/2/3.com`, `r*.sn-5goezn7*.googlevideo.com` (EU/US/Asia) |
| **gvt1/2/3.com (transcodage Google Video)** | `gvt1.com`, `manifest.gvt1.com`, `redirector.gvt1.com`, `video-ads.l.gvt1.com` |
| **DoubleClick numérotés (n####ad)** | `n4061ad.doubleclick.net` → `n8056ad.doubleclick.net` (40 entrées) |
| **Analytics / Tag Manager / Firebase / AdMob** | `google-analytics.com`, `ssl.google-analytics.com`, `stats.g.doubleclick.net`, `googletagmanager.com`, `googletagservices.com`, `firebaselogging.googleapis.com`, `admob.googleapis.com`, `play.googleapis.com` |
| **CDN / Assets YouTube** | `yt3.ggpht.com`, `yt4.ggpht.com`, `i.ytimg.com`, `i1-4.ytimg.com`, `s.ytimg.com`, `s1-2.ytimg.com`, `lh3-6.googleusercontent.com` |

> ⚠️ Les patterns `r*.sn-*.googlevideo.com` représentent des **milliers de serveurs edge** créés/détruits dynamiquement. Ils sont couverts côté DNS par le domaine racine `googlevideo.com` et côté navigateur par les patterns uBlock `||googlevideo.com^$domain=youtube.com`.

---

## ✅ Ce qui est bloqué / ❌ Limites

### ✅ Bloqué efficacement (DNS + navigateur)
- Requêtes vers domaines publicitaires Google/DoubleClick/AdSense
- Tracking `google-analytics.com`, `stats.g.doubleclick.net`
- Scripts `googletagmanager.com`, `googletagservices.com`
- Endpoints ads YouTube : `ads.youtube.com`, `youtube.com/api/stats/ads`, `youtube.com/pagead`
- **Tous sous-domaines `googlevideo.com`** via patterns wildcard

### ❌ Limites connues
| Limitation | Cause | Solution |
|------------|-------|----------|
| **Pubs dans le flux vidéo (DASH/HLS)** | Pubs + vidéo sur **mêmes serveurs** `googlevideo.com` | DNS seul ne peut pas distinguer → **uBlock Origin + SponsorBlock** |
| **YouTube Premium** | Faux positifs possibles (lecture cassée) | Désactivez la liste ou whitelistez `googlevideo.com` |
| **Apps natives (Mobile/TV/Kids)** | Certificate pinning, APIs internes | Bloqueur DNS + apps alternatives (NewPipe, SkyTube, LibreTube, Grayjay) |
| **Nouveaux domaines** | Google en ajoute régulièrement | La liste est mise à jour **mensuellement** — surveillez le repo |

---

## 🔄 Fréquence de mise à jour

- **Mensuelle** (autour du 1er du mois)
- **Sur signalement** (faux positif / domaine manquant)
- La date de dernière mise à jour est dans l'en-tête de chaque `.txt` :
  ```
  # Last updated: 2026-12-12
  # Entries: 252
  ```

---

## 📊 Sources

Cette liste agrège des domaines confirmés depuis :
- Listes publiques : **Pi-hole**, **AdGuard DNS Filter**, **Energized Protection**, **OISD**, **HaGeZi**
- Documentation officielle : Google Ads, DoubleClick, AdSense, Ad Manager, YouTube API
- Analyse réseau réelle : captures DNS/HTTP sur YouTube (Desktop, Mobile, TV, Kids, Music)
- Communauté : r/PiHole, r/AdGuard, r/uBlockOrigin, GitHub issues

---

## 🐛 Signaler un problème

| Type | Action |
|------|--------|
| **Faux positif** (site/service cassé) | [Ouvrez une Issue](https://github.com/<USER>/notubeads/issues) avec le domaine + symptôme |
| **Domaine manquant** | [Issue](https://github.com/<USER>/notubeads/issues) avec preuve (logs DNS/réseau uBlock/DevTools) |
| **Question** | [Discussions](https://github.com/<USER>/notubeads/discussions) |

---

## 📄 Licence

**MIT License** — Libre d'utilisation, modification, redistribution, usage commercial.

```
MIT License

Copyright (c) 2024-2025

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

> **Dernière mise à jour** : `2026-12-12` — **252 domaines uniques**  
> **Prochaine mise à jour** : janvier 2027 (ou sur signalement)