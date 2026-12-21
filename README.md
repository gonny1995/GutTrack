# GutTrack

Diario intestinale e alimentare, con registrazione locale nel browser.

## Funzionalità presenti in questo ramo
- Registrazione di pasti, alimenti e ingredienti.
- Registrazione evacuazioni con scala di Bristol e sintomi.
- Diario di bevande, quantità e gradazione quando applicabile.
- Diario facoltativo di tipologia e quantità di fumo.
- Promemoria quando si registra nuovamente un alimento/ingrediente già associato a episodi Bristol 6–7 nelle 24 ore successive.
- Analisi esplorativa dopo almeno 14 giorni distinti con registrazioni.
- Esportazione CSV.

## Dati e privacy
I dati restano nel browser tramite la chiave `localStorage` esistente `guttrack_entries`, così le registrazioni già presenti nel browser non vengono migrate o cancellate da questo aggiornamento. Non è attiva alcuna sincronizzazione cloud. L'esportazione CSV è disponibile dalla scheda Diario.

Le associazioni sono osservazioni temporali, non diagnosi né prova di causalità. Le bevande e le registrazioni di fumo sono raccolte nel diario ma non sono ancora usate per attribuire cause ai sintomi.

## Sviluppo
Questo ramo è una proposta separata da `main`:
`feature/intelligent-food-tracking`.

Il ramo di backup prima dello sviluppo è:
`backup/pre-guttrack-intelligent-tracking`.

Verificare il comportamento in un ambiente di prova e fare un'esportazione CSV dei dati locali prima di distribuire aggiornamenti agli utenti.
