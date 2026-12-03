<p align="center">
  <a href="https://portfolio.fabrynet.com/funzionalita"><img src="images/og-image.png" alt="Portfolio Monitor" width="720"></a>
</p>

<h1 align="center">Portfolio Monitor</h1>

<p align="center">
  <b>Tracker di portafoglio multi-broker per chi investe dall'Italia</b><br>
  Rendimenti TWR e XIRR, rendimento reale al netto dell'inflazione, X-Ray degli ETF e fiscalità italiana.
</p>

<p align="center">
  <a href="https://portfolio.fabrynet.com/funzionalita"><b>Prova la demo</b></a> ·
  <a href="https://portfolio.fabrynet.com/guide">Guide</a> ·
  <a href="https://portfolio.fabrynet.com/prezzi">Prezzi</a> ·
  <a href="https://portfolio.fabrynet.com/sviluppatori">API</a> ·
  <a href="#english">English</a>
</p>

---

## Cos'è

Portfolio Monitor è un'applicazione web **in sola lettura**: importi gli estratti conto che esporti dal tuo broker (PDF o CSV) e l'app ricostruisce il portafoglio e ne calcola rendimento, rischio, allocazione e fiscalità.

Non si collega al conto titoli, non chiede le credenziali del broker o della banca e non esegue ordini.

**Broker supportati:** Fineco · Directa · Trade Republic · Scalable Capital · DEGIRO · Interactive Brokers

![Anteprima: rendimento TWR nominale e reale, XIRR e posizioni](images/preview-overview.png)

## Funzionalità principali

- **Rendimento reale**: TWR deflazionato con l'inflazione armonizzata Eurostat HICP, XIRR annualizzato, max drawdown e confronto con indici e portafogli classici (60/40, Permanent Portfolio, All Weather, Golden Butterfly).
- **Fiscalità italiana**: aliquota 12,5% per i titoli di Stato in white list e 26% per azioni ed ETF, minusvalenze con scadenza a quattro anni (zainetto fiscale), stima del netto "se vendessi oggi".
- **X-Ray e sovrapposizione degli ETF**: quali aziende e aree geografiche possiedi davvero e quanto si sovrappongono i tuoi ETF.
- **Smart PAC**: quante quote intere comprare con il versamento del mese per avvicinarti all'allocazione obiettivo senza vendere.
- **BTP, cedole e dividendi**: rendimento a scadenza e duration, calendario di cedole e rimborsi, dividendi e stima del reddito dei prossimi 12 mesi.
- **Broker esteri e dichiarazione**: conversione in euro ai cambi BCE e prospetti per i quadri RW (IVAFE), RT e RM. È un aiuto alla compilazione, non una dichiarazione pronta.
- **Più portafogli**: conti personali, cointestati o familiari separati, con una vista consolidata.
- **Patrimonio complessivo**: titoli più conto deposito, liquidità, fondo pensione e immobili, meno mutuo e prestiti.
- **Obiettivi e piano di prelievo**: simulazione Monte Carlo con la probabilità di raggiungere un obiettivo.

![Anteprima: X-Ray degli ETF ed esposizione geografica](images/preview-xray.png)

![Anteprima: Smart PAC e fiscalità italiana](images/preview-pac.png)

> Gli screenshot mostrano il portafoglio dimostrativo della pagina pubblica: i dati sono di esempio.

## Privacy

- Nessuna credenziale bancaria e nessun collegamento PSD2: i dati arrivano dai file che scarichi tu.
- I file caricati sono cifrati a riposo, con chiavi per utente.
- Server nell'Unione Europea.

## Guide gratuite

- [TWR, MWR o rendimento semplice: quale guardare](https://portfolio.fabrynet.com/guide/rendimento-twr-mwr)
- [Lo zainetto fiscale spiegato](https://portfolio.fabrynet.com/guide/zainetto-fiscale)
- [Regime amministrato o dichiarativo](https://portfolio.fabrynet.com/guide/regime-amministrato-dichiarativo)
- Quali file esportare dal broker: [Fineco](https://portfolio.fabrynet.com/guide/importare-fineco) · [Directa](https://portfolio.fabrynet.com/guide/importare-directa) · [Trade Republic](https://portfolio.fabrynet.com/guide/importare-trade-republic) · [Scalable Capital](https://portfolio.fabrynet.com/guide/importare-scalable-capital) · [DEGIRO](https://portfolio.fabrynet.com/guide/importare-degiro) · [Interactive Brokers](https://portfolio.fabrynet.com/guide/importare-interactive-brokers)

## Segnalazioni e idee

Hai trovato un errore, un file del tuo broker che non viene letto o vuoi proporre una funzione? Apri una [issue](../../issues). Non allegare estratti conto veri: descrivi il problema o usa dati inventati.

Il codice dell'applicazione non è open source; questo repository serve a presentarla e a raccogliere le segnalazioni.

---

<a id="english"></a>

## English

**Portfolio Monitor** is a read-only, multi-broker portfolio tracker for investors in Italy and Europe. Import the statements you export from Fineco, Directa, Trade Republic, Scalable Capital, DEGIRO or Interactive Brokers, with no broker credentials, and get inflation-adjusted TWR, XIRR, ETF look-through, dividends and coupons, costs and Italian tax handling (12.5% / 26%, loss carry-forward).

[Features and live demo](https://portfolio.fabrynet.com/features) · [Guides](https://portfolio.fabrynet.com/guides) · [Pricing](https://portfolio.fabrynet.com/pricing) · [Developer API](https://portfolio.fabrynet.com/developers)

Bug reports and ideas are welcome as [issues](../../issues). The application source code is not public.
