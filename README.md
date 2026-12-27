# NanziowTv-VIP Kodi Repository

Repository ufficiale per distribuire l'addon Kodi **NanziowTv-VIP**.

## Installazione

1. Scarica lo ZIP del repository Kodi:
   https://raw.githubusercontent.com/NANZIOW/NanziowTv-VIP-Repo/main/repository.nanziowtv.vip/repository.nanziowtv.vip-1.0.0.zip
2. In Kodi apri **Impostazioni → Add-on → Installa da un file ZIP** e seleziona lo ZIP scaricato.
3. Attendi la notifica di installazione della repository.
4. Apri **Installa da repository → NanziowTv-VIP Repository → Add-on video → NanziowTv-VIP**.

Dopo l'installazione, gli aggiornamenti dell'addon saranno distribuiti tramite questa repository.

## Indirizzi repository

- Indice: https://raw.githubusercontent.com/NANZIOW/NanziowTv-VIP-Repo/main/addons.xml
- Codice sorgente addon: https://github.com/NANZIOW/NanziowTV-VIP
- Repository Kodi: https://github.com/NANZIOW/NanziowTv-VIP-Repo

## Pubblicazione

Il workflow GitHub Actions `Publish Kodi repository` compila il pacchetto addon, crea il pacchetto installabile della repository, genera `addons.xml` e il relativo checksum MD5 e pubblica i file sul branch `main`.

È possibile avviare il workflow manualmente dalla scheda **Actions**. Il primo avvio viene eseguito automaticamente dopo il commit del workflow.

## Stato e compatibilità

La versione attuale dell'addon è 0.1.1. La build automatica controlla l'integrità dei pacchetti e la struttura XML; la compatibilità va comunque provata sulle versioni Kodi 20, 21 e 22 e su dispositivi reali.
