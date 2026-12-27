# NanziowTv-VIP Kodi Repository

Repository ufficiale per distribuire l'addon Kodi **NanziowTv-VIP**.

## Installazione

1. Scarica lo ZIP del repository Kodi:
   https://raw.githubusercontent.com/NANZIOW/NanziowTv-VIP-Repo/main/repository.nanziowtv.vip/repository.nanziowtv.vip-1.0.0.zip
2. In Kodi apri **Impostazioni → Add-on → Installa da un file ZIP** e seleziona lo ZIP scaricato.
3. Attendi la notifica di installazione della repository.
4. Apri **Installa da repository → NanziowTv-VIP Repository → Add-on video → NanziowTv-VIP**.

## Indirizzi repository

- Indice: https://raw.githubusercontent.com/NANZIOW/NanziowTv-VIP-Repo/main/addons.xml
- Codice sorgente addon: https://github.com/NANZIOW/NanziowTV-VIP
- Repository Kodi: https://github.com/NANZIOW/NanziowTv-VIP-Repo

## Pubblicazione e aggiornamenti

Il workflow GitHub Actions compila l'addon leggendo la versione direttamente da `addon.xml`, genera `addons.xml` e `addons.xml.md5`, controlla i pacchetti e pubblica i file sul branch `main`. Può essere avviato manualmente e viene inoltre eseguito ogni sei ore per sincronizzare le modifiche della repository sorgente.

## Stato

Versione sorgente corrente: **0.2.0**. Il menu a categorie è stato ricostruito con sezioni Sport, Live, On Demand, Radio, VIP Area e Help. Le sezioni non ancora collegate a sorgenti mostrano un messaggio informativo; la playlist M3U configurata dall'utente è già supportata.

La build automatica controlla XML, JSON, sintassi Python e integrità ZIP. La compatibilità va comunque provata sulle versioni Kodi 20, 21 e 22 e su dispositivi reali.
