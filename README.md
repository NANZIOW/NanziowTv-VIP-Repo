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

Versione sorgente corrente: **0.3.8**. Oltre al menu a categorie e alle playlist M3U, è disponibile un primo livello di interoperabilità con cataloghi JSON in formato MandraKodi: cartelle remote e link HTTP/HTTPS diretti. I cataloghi pubblici MandraKodi configurati nel menu (disclaimer e catalogo on-demand) vengono letti dalla sorgente remota a ogni apertura: le modifiche a voci e link si riflettono senza aggiornare il pacchetto addon. La guida EPG XMLTV now/next è leggibile per i canali M3U con attributo tvg-id; le sezioni EPG e Radio aprono la playlist configurata. I cataloghi legacy supportano anche gruppi channels e sotto-menu JSON annidati. È disponibile una configurazione facoltativa di PVR IPTV Simple, solo dopo conferma e senza installare componenti esterni. Restano da integrare resolver speciali (con porting verificato e senza esecuzione di codice remoto), cataloghi sportivi aggiuntivi e player esterni.

La build automatica controlla XML, JSON, sintassi Python e integrità ZIP. La compatibilità va comunque provata sulle versioni Kodi 20, 21 e 22 e su dispositivi reali. La mappatura tecnica delle funzioni MandraKodi e il piano di porting sono nel file docs/MANDRAKODI_AUDIT.md della repository sorgente.
