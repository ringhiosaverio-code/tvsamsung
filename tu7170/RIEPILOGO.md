# CleanFrame per Samsung UE55TU7170UXZT – riepilogo

Adattamento personale di [CleanFrame](https://github.com/nthnclrk/CleanFrame) (licenza MIT) per un Samsung Crystal UHD 55" **UE55TU7170UXZT** (2020, Tizen 5.5 presunto, da verificare sul TV).

Base: commit upstream `845f332` (release 0.7.0). Modifiche nelle due patch di questa cartella.

## Cosa è stato modificato

### 1. Home iniziale
Al primo avvio la Home mostra, in quest'ordine:

DAZN · Netflix · Disney+ · YouTube · HBO Max · RaiPlay · Prime Video

- `app/main.js`: nuova lista `DEFAULT_HOME`; DAZN, HBO Max e RaiPlay aggiunti alle app principali.
- Le scelte salvate dall'utente hanno sempre la precedenza sulla lista predefinita.
- Dalla Home si possono comunque aggiungere, togliere e riordinare app (massimo 9) con **All apps → Apps on Home**.

### 2. Loghi DAZN e RaiPlay
- `app/assets/icons/dazn.svg`: da Simple Icons (CC0), colore bianco.
- `app/assets/icons/raiplay.svg`: da Custom Brand Icons (MIT), colore bianco.
- Fonti e licenze registrate in `app/assets/icons/ADDITIONAL-SOURCES.json`.
- `app/assets/icons/metrics.js`: metriche rigenerate (cambiano solo le due nuove icone).

### 3. Riconoscimento delle app per nome
Gli ID Tizen di DAZN, RaiPlay e HBO Max cambiano da paese a paese, quindi non sono scritti a mano.
- `app/device.js`: `NAME_BRANDS` riconosce le app installate dal nome (DAZN, RaiPlay, HBO Max / Max) e assegna logo e ID reale letto dal TV.
- Se un'app non è installata, la Home mostra "This app was not found on the TV" invece di tentare l'avvio.

### 4. Pulsante Art Mode rimosso
Il TU7170 non ha l'Art Mode. In alto restano solo **All apps** e **Settings**.

### 5. Test aggiornati
- `scripts/test-device.mjs`: nuovo test per il riconoscimento di DAZN e RaiPlay.
- `scripts/check-browser.mjs`: aggiornato per l'assenza di Art Mode.
- `scripts/check.py`: verifica la presenza delle due nuove icone.
- Risultato: `npm run check` (11 test) e `npm run check:browser` (421 controlli) passano.

## Come usarlo

Questo repository contiene già il codice di CleanFrame con le modifiche applicate:

```sh
npm ci
npm run check
npm run dev:public     # anteprima: http://localhost:4795/home/
```

Le stesse modifiche sono anche in `tu7170/patch/`, per applicarle a un clone pulito di CleanFrame:

```sh
git clone https://github.com/nthnclrk/CleanFrame.git
cd CleanFrame
git checkout 845f332
git am /percorso/tu7170/patch/*.patch
```

Mantieni il file `LICENSE` e `THIRD_PARTY_NOTICES.md` di CleanFrame e le licenze delle icone.

## Cosa resta da fare

| Passo | Stato |
| --- | --- |
| Anteprima nel browser | Fatto |
| Home con le 7 app, loghi, niente Art Mode | Fatto (verificato solo nel browser) |
| Sfondo di Palmi | Da fare: download da Wikimedia bloccato (errore 429). Candidata: "Baia della Marina di Palmi (baia della Marinella)", Jacopo Werther, CC BY-SA 4.0 (richiede citazione). Nell'app va a 1920×1080: i TV Samsung disegnano le app web a quella risoluzione, un file 4K rallenterebbe solo la Home |
| Strumenti Samsung (Tizen Studio, SDB, Certificate Extension) | Da fare sul computer di casa, nella stessa rete del TV |
| Connessione al TV (porta 26101) | Da fare, solo con conferma del proprietario |
| Certificato Samsung e ID app propri | Da fare: accesso Samsung a cura del proprietario; ID app generato dall'SDK in `.local/signing.json` (vedi `signing.example.json`) |
| Firma e installazione | Da fare |

Dati da raccogliere prima di collegarsi: sistema operativo del computer, IP del TV, versione firmware completa (Impostazioni → Assistenza → Info su questo TV).

## Limiti e scelte di sicurezza

- Tasto Home e impostazioni di avvio del TV **non vengono modificati**. Le fasi 7–8 della guida di CleanFrame (Home nativa) sono escluse.
- Nessun root, nessun reset di fabbrica, nessuna modifica al firmware.
- Il TU7170 non è tra i TV provati dal progetto (i report riguardano modelli The Frame), quindi il funzionamento sul TV va verificato.
- Certificati, password, IP e ID del TV vanno tenuti in `.local/` (ignorato da Git) e mai pubblicati.
