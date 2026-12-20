# Antifurto micro:bit - telecomando radio

Telecomando radio per il progetto [Antifurto](https://github.com/flaviomag2017-tech/Antifurto). Questo micro:bit riceve gli avvisi della centrale e può inviare un comando remoto per fermare l’allarme.

> Questo progetto è una dimostrazione didattica e non sostituisce un impianto di sicurezza certificato.

## Demo

Apri il simulatore del progetto:

[Apri Antifurto Radio su MakeCode](https://flaviomag2017-tech.github.io/antifurto-radio/)

## Funzionamento

Il telecomando usa il gruppo radio `1` e comunica con la centrale nel seguente modo:

| Evento | Azione radio |
|---|---|
| La centrale rileva una scossa | Riceve il numero `99` |
| La centrale viene disattivata | Riceve il numero `0` |
| Si preme il tasto `A` | Invia il testo `Stop Allarme` |

Quando riceve `99`, il telecomando mostra `Furto` e riproduce un segnale acustico.

Quando riceve `0`, mostra `Falso Allarme`.

## Comandi

| Input | Funzione |
|---|---|
| Tasto `A` | Invia `Stop Allarme` alla centrale |
| Segnale radio `99` | Mostra lo stato di allarme |
| Segnale radio `0` | Mostra lo stato di falso allarme |

## Installazione

### 1. Configura i micro:bit

1. Importa la centrale [Antifurto](https://github.com/flaviomag2017-tech/Antifurto) su un micro:bit.
2. Importa questo progetto su un secondo micro:bit.
3. Alimenta entrambi i dispositivi.
4. Verifica che entrambi usino il gruppo radio `1`.

### 2. Prova il sistema

1. Premere `A+B` sulla centrale per attivarla.
2. Scuotere la centrale.
3. Sul telecomando deve comparire `Furto` e partire il segnale acustico.
4. Premere `A` sul telecomando per inviare `Stop Allarme`.

## Uso in MakeCode

1. Apri [MakeCode per micro:bit](https://makecode.microbit.org/).
2. Seleziona **Importa**.
3. Scegli **Importa URL**.
4. Incolla:

```text
https://github.com/flaviomag2017-tech/antifurto-radio
```

5. Seleziona il progetto importato e premi **Avvia simulatore** oppure scarica l’applicazione sul micro:bit.

## Componenti

- 1 micro:bit per il telecomando
- 1 micro:bit per la centrale
- Batterie o porta USB per l’alimentazione

## Personalizzazione

Nel file `main.ts` è possibile cambiare:

- il gruppo radio:

```typescript
radio.setGroup(1)
```

- il testo inviato dal tasto `A`
- i messaggi visualizzati sul display
- le frequenze e la durata del segnale acustico

## Sviluppo

Il repository contiene sia i blocchi MakeCode (`main.blocks`) sia il codice TypeScript generato (`main.ts`). Le modifiche effettuate in MakeCode possono aggiornare automaticamente entrambi i formati.

## Licenza

Consulta il file [License](License) incluso nel repository.
