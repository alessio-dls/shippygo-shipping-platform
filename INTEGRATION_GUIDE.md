# Guida Integrazione API Corrieri - ShippyGo

## 🔑 Dove Inserire le API Keys

### 1. Variabili d'Ambiente (Consigliato)
Aggiungi le seguenti variabili nel pannello "Secrets" di Replit:

```
DHL_API_KEY=tua_chiave_dhl_qui
UPS_API_KEY=tua_chiave_ups_qui  
FEDEX_API_KEY=tua_chiave_fedex_qui
POSTE_ITALIANE_API_KEY=tua_chiave_poste_qui
```

### 2. File di Configurazione (Alternativo)
Crea un file `server/config/apiKeys.ts`:

```typescript
export const API_KEYS = {
  DHL: process.env.DHL_API_KEY || 'sandbox_key_qui',
  UPS: process.env.UPS_API_KEY || 'sandbox_key_qui',
  FEDEX: process.env.FEDEX_API_KEY || 'sandbox_key_qui',
  POSTE_ITALIANE: process.env.POSTE_ITALIANE_API_KEY || 'sandbox_key_qui'
};
```

## 📍 Dove Si Trovano le Implementazioni

### File Principale: `server/carrierApiService.ts`
Questo file contiene:
- **DHLApi** - Implementazione completa per DHL Express
- **UPSApi** - Implementazione per UPS 
- **FedExApi** - Struttura per FedEx (da completare)
- **PosteItalianeApi** - Struttura per Poste Italiane (da completare)
- **CarrierApiService** - Manager che coordina tutti i corrieri

### Endpoint Modificato: `server/routes.ts` linea 154
L'endpoint `/api/rates/quote` ora:
1. ✅ **Prova prima le API reali** dei corrieri
2. 🔄 **Fallback automatico** ai dati mock se le API falliscono
3. 📊 **Combina tariffe** da più corrieri
4. 💰 **Ordina per prezzo** dal più conveniente

## 🚀 Come Ottenere le API Keys

### DHL Express
1. Vai su [DHL Developer Portal](https://developer.dhl.com/)
2. Registrati come sviluppatore
3. Crea un'applicazione per "MyDHL API"
4. Ottieni la tua API Key per Sandbox/Production

### UPS
1. Vai su [UPS Developer Kit](https://developer.ups.com/)
2. Registrati e crea un account sviluppatore
3. Genera Access Key per "Rating API" e "Tracking API"
4. Usa le credenziali per Sandbox/Production

### FedEx  
1. Vai su [FedEx Developer Resource Center](https://www.fedex.com/en-us/developer/)
2. Registrati per FedEx Web Services
3. Ottieni Client ID e Client Secret
4. Genera token OAuth2 per le chiamate API

### Poste Italiane
1. Contatta [Poste Italiane Business](https://www.poste.it/business/spedire/api-sviluppatori)
2. Richiedi accesso alle API per sviluppatori
3. Ottieni credenziali per SisalPay/PickupPoint API
4. Configura webhook per tracking

## ⚙️ Configurazione Avanzata

### Personalizzare le API per le Tue Esigenze
Modifica il file `server/carrierApiService.ts`:

```typescript
// Esempio: Aggiungere nuovi parametri di spedizione
interface RateRequest {
  fromCountry: string;
  toCountry: string;
  fromPostalCode: string;  // ← IMPORTANTE: Ottieni dal frontend
  toPostalCode: string;    // ← IMPORTANTE: Ottieni dal frontend
  weight: number;
  // Aggiungi qui altri parametri specifici
  isExpress?: boolean;
  isInsured?: boolean;
  signatureRequired?: boolean;
}
```

### Test delle API in Sviluppo
1. **Sandbox Mode**: Tutte le API partono in modalità test
2. **Fallback Garantito**: Se le API reali falliscono, il sistema usa i dati mock
3. **Log Completi**: Controlla i log per errori API

### Passaggio in Produzione
1. Cambia gli URL base da sandbox a production
2. Usa le API keys di produzione
3. Abilita il monitoraggio delle chiamate API
4. Configura alert per fallimenti

## 📊 Monitoraggio e Analytics

Il sistema tiene traccia di:
- ✅ Chiamate API riuscite per corriere
- ❌ Errori e fallback ai dati mock  
- ⏱️ Tempi di risposta delle API
- 💰 Tariffe più competitive trovate

## 🔧 Personalizzazioni Immediate

### 1. CAP di Partenza/Arrivo (Riga 163-164 in routes.ts)
```typescript
// Cambia questi valori statici
fromPostalCode: '20121', // ← Milano
toPostalCode: '00100',   // ← Roma
```

### 2. Aggiungere Altri Corrieri
Aggiungi nuove classi in `carrierApiService.ts`:
```typescript
class GLS_Api implements CarrierApi {
  // Implementazione GLS
}

class TNTApi implements CarrierApi {
  // Implementazione TNT  
}
```

### 3. Personalizzare Parsing Risposte
Ogni corriere ha metodi `parse*()` per convertire le loro risposte nel formato ShippyGo.

## 🚨 Troubleshooting

### API Keys Non Funzionano
1. Verifica che siano nel formato corretto
2. Controlla di usare sandbox vs production URL
3. Verifica i permessi dell'API key

### Nessuna Tariffa Restituita
1. Il sistema fa automaticamente fallback ai dati mock
2. Controlla i log per errori specifici
3. Verifica che i parametri (peso, dimensioni) siano validi

### Rate Limiting
1. Le API hanno limiti di chiamate/minuto
2. Implementa cache per le tariffe frequenti
3. Usa pool di API keys per volumi alti

## 📈 Prossimi Sviluppi

- [ ] **Cache intelligente** delle tariffe
- [ ] **Pool di API keys** per alto volume
- [ ] **Webhook** per tracking automatico
- [ ] **Dashboard** monitoring API
- [ ] **A/B testing** tariffe mock vs reali