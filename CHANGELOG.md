<details>
<summary><h1>Note di rilascio del 22/09/2023</h1></summary>

## Modello Dati
* modello-dati-tipologiche.yaml:
  * creato un nuovo oggetto TipologicaSchemaErroriType
  * modificato l'attributo $ref dell'oggetto ErroriEnum per estendere il nuovo schema dati ($ref: '#/components/schemas/TipologicaSchemaErroriType')
* modello-dati-npa.yaml:
  * aggiunta nuova scheda SQ1
  * aggiunti gli attributi idNuovaScheda e idNuovoAvviso in EsitoOperazioneType
      
### Regole
* A1_29.dmn, A1_30.dmn, A1_31.dmn, A1_32.dmn, A1_33.dmn, A1_34.dmn, A1_35.dmn, A1_36.dmn, A1_37.dmn, A2_29.dmn, A2_30.dmn, A2_31.dmn, A2_32.dmn, A2_33.dmn, A2_34.dmn, A2_35.dmn, A2_36.dmn, A2_37.dmn, A3_1.dmn, A3_2.dmn, A3_3.dmn, A3_4.dmn, A3_5.dmn, A3_6.dmn,M1_38.dmn, M1_39.dmn, M1_40.dmn, M2_38.dmn, M2_39.dmn, M2_40.dmn:
  * aggiunte nuove regole
* AD1_25.dmn, AD1_26.dmn, AD1_27.dmn, AD1_28.dmn, AD2_25.dmn, AD2_26.dmn, AD2_27.dmn, AD2_28.dmn, AD3.dmn, P1_10.dmn, P1_11.dmn, P1_12.dmn, P1_13.dmn, P1_16.dmn, P1_17.dmn, P1_20.dmn, P1_21.dmn, P2_10.dmn, P2_11.dmn, P2_12.dmn, P2_13.dmn, P2_16.dmn, P2_17.dmn, P2_20.dmn, P2_21.dmn, P3_4.dmn:
  * regola REG7 corretto il messaggio con art. 140 co. 10 D. Lgs. 36/2023
    
### Schede
* modello-dati-schede-dati-comuni.yaml:
  * modificato l'oggetto StazioneAppaltanteType rendendo tutti i campi obbligatori tranne funzioniSvolte
  * modificato l'oggetto AggiudicazioneA1_31Type rendendo il cig obbligatorio
  * modificato l'oggetto ModificaContrattualeType togliendo lotIdentifier
  * modificato l'oggetto ModificaContrattuale_40Type togliendo lotIdentifier
  * modificato l'oggetto AggiudicazioneA7Type togliendo il lotIdentifier e inserendo il cig obbligatorio
  * modificato l'oggetto AppaltoA7Type togliendo l'idAppalto
  * aggiunto all'oggetto AppaltoP4BaseType il campo boolean costituzioneSocietaDiScopo obbligatorio
  * modificato il format datetime in date-time su tutti gli oggetti
  * modificato l'oggetto DatiTerminiInvioType: oraScadenzaPresentazioneOfferte diventa date-time
  * modificato l'oggetto DatiBaseTerminiInvioSoloOraType: oraScadenzaPresentazioneOfferte diventa date-time
  * eliminati gli oggetti MisurePremialiType, MotivoDerogaType, LingueType, TipologiaLavoroType, CondizioniNegoziataType
  * modificato l'oggetto ParitaDiGenereGenerazionaleType: l'attributo misurePremiali diventa array di MisurePremialiEnum e motivoDeroga diventa array di MotivoDerogaEnum
  * modificato l'oggetto DatiBaseDocumentiType: l'attributo lingue diventa array di LingueEnum
  * modificati gli oggetti LottoP_10Type, LottoP_11Type, LottoP_15Type,	LottoP_16Type, LottoP_17Type, LottoP_19Type,  LottoP3BaseType, LottoP6BaseType, LottoP4BaseType,LottoP7BaseType: l'attributo tipologiaLavoro diventa array di TipologiaLavoroEnum
  * modificati gli oggetti LottoBaseType, LottoP4BaseType, LottoP7BaseType: l'attributo condizioniNegoziata diventa array di CondizioniNegoziataEnum
  * modificato l'oggetto DatiBaseAccessibilitaType: il campo accessibilita non è più array, secondo quanto indicato nel ted con la sdk 1.8.0
  * modificati gli oggetti PrestazioniEnum, TipoRealizzazioneContrattoEnum, FunzioniDelegateEnum, GiustificazioneAggiudicazioneDirettaEnum, EsitoProceduraEnum, GiustificazioneEsitoProceduraEnum, MotiviModificaContrattualeEnum, MotiviVariazioneAnagraficaEnum, MotiviInterruzioneEnum, TipologiaComunicazioneEnum: rinominato il riferimento al json
  * modificati gli oggetti InvitatoType, DatiPersonaGiuridicaType, AggiudicatarioType, AggiudicatarioA1_35Type, PartecipanteType, PartecipanteADType, SoggettoType: rinominato l'attributo tipo in tipoOE
  * modificato l'oggetto PrestazioneType: rinominato l'attributo tipo in tipoSoggetto
  * modificato l'oggetto FinanziamentoType: rinominato l'attributo tipo in tipoFinanziamento	 
* modello-dati-schede-P3.5.yaml:
  * l'attributo condizioniNegoziata diventa array di CondizioniNegoziataEnum
* modello-dati-schede-A2.31.yaml, modello-dati-schede-A3.5.yaml, modello-dati-schede-A3.6.yaml:
  * reso il cig obbligatorio
* modello-dati-schede-A3.3.yaml:
  * modificato il format datetime in date-time
* modello-dati-schede-AD3.yaml:
  * reso il lotidentifier obbligatorio
* modello-dati-schede-AD4.yaml:
  * reso il lotidentifier obbligatorio
  * modificato il format datetime in date-time
* modello-dati-schede-CL1.yaml:
  * tolto l'idcontratto dall'oggetto CollaudoType e inserito nell'anacForm
  * modificato il format datetime in date-time
* modello-dati-schede-CO1.yaml, modello-dati-schede-CO2.yaml:
  * tolto l'idcontratto dall'oggetto ConclusioneType e inserito nell'anacForm
  * modificato il format datetime in date-time
* modello-dati-schede-I1.yaml:
  * tolto l'idcontratto dall'oggetto DatiInizioType e inserito nell'anacForm
  * modificato il format datetime in date-time
* modello-dati-schede-NAG.yaml:
  * reso obbligatorio il cig e i lotti
* modello-dati-schede-SC1.yaml:
  * tolto l'idcontratto dall'oggetto DatiContrattoType
  * modificato il format datetime in date-time
* modello-dati-schede-RI1.yaml:
  * aggiunto l'attributo incidenzaCronoprogramma
  * eliminato l'array sospensioni e inserito l'elemento sospensione.
  * tolto l'idcontratto dall'oggetto sospensioneType. inserito l'idscheda nell'anacForm
  * modificato il format datetime in date-time
* modello-dati-schede-SQ1.yaml:
  * aggiunta nuova scheda di superamento del quarto del tempo contrattuale
* modello-dati-schede-AC1.yaml:
  * eliminato l'array accordiBonari e inserito l'elemento accordoBonario.
  * tolto l'idcontratto dall'oggetto AccordoBonarioType e inserito nell'anacForm
  * modificato il format datetime in date-time
* modello-dati-schede-IR1.yaml:
  * eliminato l'array ritardi e inserito l'elemento ritardo.
  * tolto l'idcontratto dall'oggetto RitardoType e inserito nell'anacForm
  * modificato il format datetime in date-time
* modello-dati-schede-S2.yaml:
  * modificato il format datetime in date-time
* modello-dati-schede-RSU1.yaml:
  * eliminato l'array subappalti e inserito l'elemento subappalto.
  * tolto l'idcontratto dall'oggetto subappaltotype e inserito nell'anacForm
* modello-dati-schede-CS1.yaml:
  * eliminato l'array subappalti e inserito l'elemento subappalto.
  * tolto l'idcontratto dall'oggetto subappaltotype e inserito nell'anacForm
  * modificato il format datetime in date-time
* modello-dati-schede-ES1.yaml:
  * eliminato l'array subappalti e inserito l'elemento subappalto.
  * tolto l'idcontratto dall'oggetto subappaltotype. aggiunto l'idScheda nell'anacForm
  * modificato il format datetime in date-time
* modello-dati-schede-S3.yaml, modello-dati-schede-S4.yaml:
  * tolto lotidentifier. reso il cig obbligatorio
* modello-dati-schede-SA1.yaml:
  * eliminato l'array avanzamenti e inserito l'elemento avanzamento.
  * tolto l'idcontratto dall'oggetto avanzamentotype e inserito nell'anacForm
  * modificato il format datetime in date-time
* modello-dati-schede-SO1.yaml:
  * eliminato l'array sospensioni e inserito l'elemento sospensione.
  * tolto l'idcontratto dall'oggetto sospensioneType e inserito nell'anacForm
  * modificato il format datetime in date-time
* modello-dati-schede-SU1.yaml:
  * eliminato l'array sospensioni e inserito l'elemento sospensione.
  * tolto l'idcontratto dall'oggetto sospensioneType e inserito nell'anacForm 
* modello-dati-schede-P3.3.yaml:	
  * modificata label cigAccordoQuadro in cigAccordoQuadroConvenzione
* modello-dati-schede-P6.3.yaml, modello-dati-schede-P6.4.yaml, modello-dati-schede-P6.5.yaml, modello-dati-schede-P6.6.yaml:
  * file eliminati
  
### Tipologiche
* errori.json:
  * corretto con art. 140 co. 10 D. Lgs. 36/2023
  * inserito nuovo messaggio di errore REG77
  * inserito nuovo messaggio di errore ERR63
  * inserito nuovo messaggio di errore ERR64
  * modificato messaggio dell'errore ERR46
  * inserito nuovo messaggio di errore FVX30 
* codiceScheda.json: 
  * aggiunta la nuova scheda SQ1.
  * modificato codice C01 e C02 in CO1 e CO2
* lingue.json, statoScheda.json, statoAvviso.json, esitoOperazione.json, codNUTS.json, codIstat.json:
  * aggiornati i valori delle tipologiche  
* prestazioni.json:
  * rinominata in prestazioniComprese.json
* tipoRealizzazioneContratto.json:
  * rinominata in tipoRealizzazione.json
* funzioniDelegate.json:
  * rinominata in funzioniSvolte.json
* giustificazioneAggiudicazioneDiretta.json:
  * rinominata in giustificazioniAggiudicazioneDiretta.json
* esitoProcedura.json:
  * rinominata in esito.json
* giustificazioneEsitoProcedura.json:
  * rinominata in giustificazione.json
* motiviModificaContrattuale.json:
  * rinominata in motiviModifica.json
* motiviVariazioneAnagrafica.json:
  * rinominata in motivoVariazione.json
* motiviInterruzione.json:
  * rinominata in causaInterruzioneAnticipata.json
* tipologiaComunicazione.json:
  * rinominata in tipoComunicazione.json      
* cancellate le seguenti tipologiche perché rinominate o non utilizzate:
  * prestazioni.json
  * tipoRealizzazioneContratto.json
  * funzioniDelegate.json
  * giustificazioneAggiudicazioneDiretta.json
  * esitoProcedura.json
  * giustificazioneEsitoProcedura.json
  * motiviModificaContrattuale.json
  * motiviVariazioneAnagrafica.json
  * motiviInterruzione.json
  * erroriEform.json
  * tipologiaComunicazione.json
* tipoContenuto.json: 
  * nuova tipologica ad uso interno

## Orchestratore

## Specifiche Interfacce

## Documentazione
* Nella sezione Standard adottati del file README.md è stata aggiornata la versione sdk dell'eForms da adottare (1.8.0).
</details>

<details>
<summary><h1>Note di rilascio del 25/09/2023</h1></summary>

## JWS token 
ref. /docs/specifiche-jws/

* jws.yaml:
  * creato un nuovo file con le specifiche openAPI 3 del modello dati dell'oggetto body del token
* roadmap.md:
  * creato un nuovo file con la roadmap prevista per l'attivazione dei controlli di correttezza formale e sostanziale del JWS token 
</details>

<details>
<summary><h1>Note di rilascio del 09/10/2023</h1></summary>

## Modello Dati 

### Regole
* A3_1.dmn, A2_30.dmn, A2_33.dmn, A2_34.dmn,A3_2.dmn,A3_3.dmn,A3_4.dmn,A3_5.dmn,A3_6.dmn,A1_34.dmn,A1_33.dmn,A1_30.dmn,A1_32.dmn, A2_32.dmn,A1_35.dmn,A2_35.dmn, A2_29.dmn, A1_29.dmn: aggiornate regole

### Schede
* modello-dati-schede-P*.yaml, modello-dati-schede-PL*.yaml, modello-dati-schede-AD*.yaml, modello-dati-schede-A*.yaml, modello-dati-schede-M*.yaml, modello-dati-schede-SA1.yaml, modello-dati-schede-RSU1.yaml, modello-dati-schede-ES1.yaml, modello-dati-schede-CS1.yaml, modello-dati-schede-SO1.yaml, modello-dati-schede-SQ1.yaml, modello-dati-schede-RI1.yaml, modello-dati-schede-AC1.yaml, modello-dati-schede-CL1.yaml:
  * modificata la descrizione della scheda

* modello-dati-schede-dati-comuni.yaml:
  * eliminato l'oggetto DatiBaseAggiudicazioneSubappaltoType
  * modificato l'oggetto AggiudicazioneA4Type: rinominata la property datibaseSubappalti in datiBaseSubappalti
  * modificato l'oggetto AppaltoBaseType rendendo obbligatorio il campo categorieMerceologiche.
  * Rimosso il required del campo categorieMerceologiche dagli oggetti AppaltoP_10Type, AppaltoP_11Type, AppaltoP_12Type, AppaltoP_13Type, AppaltoP_14Type, AppaltoP_16Type, AppaltoP_17Type, AppaltoP_19Type, AppaltoP_20Type, AppaltoP_21Type. 
  * modificato l'oggetto LottoBaseType:
  	* resi obbligatori i campi categorieMerceologiche, afferenteInvestimentiPNRR, contrattiDisposizioniParticolari.
  	* eliminato il campo modalitaAcquisizione.
  * modificati gli oggetti LottoP_10Type, LottoP_11Type, LottoP_12Type, LottoP_13Type, LottoP_14Type, LottoP_16Type, LottoP_17Type, LottoP_19Type, LottoP_20Type, LottoP_21Type:
  	* rimosso il required dei campi categorieMerceologiche, afferenteInvestimentiPNRR, contrattiDisposizioniParticolari
  	* aggiunto il campo modalitaAcquisizione
  * modificato l'oggetto DatiBaseProceduraType rendendo obbligatorio il campo tipoProcedura
  * aggiunto l'oggetto DatiBaseProceduraOptionalType che non prevede il campo tipoProcedura obbligatorio
  * modificato l'oggetto AppaltoPLCompletoType cambiando la reference da DatiBaseProceduraType a DatiBaseProceduraOptionalType
  * modificato l'oggetto AppaltoP4BaseType: modificata la property datiBaseProcedura togliendo il required perché inserito nell'oggetto DatiBaseProceduraType referenziato 
  * modificato l'oggetto AppaltoP7BaseType: modificata la property datiBaseProcedura togliendo il required perché inserito nell'oggetto DatiBaseProceduraType referenziato 
  * modificato l'oggetto DatiBaseDocumentiType rendendo required la url
  * modificati gli oggetti LottoP6BaseType e LottoP7BaseType: cambiata la reference del campo datiBaseDocumenti da DatiBaseDocumentiType a DatiBaseDocumentiOptionalType
  * modificati gli oggetti LottoPLBase,LottoPLCompletoType,LottoP4BaseType: aggiunto il campo datiBaseDocumenti
  * modificati gli oggetti DatiBaseAppaltoType,DatiBaseLottoType: aggiunto il required sull'importo
  * aggiunti gli oggetti DatiBaseDocumentiOptionalType, DatiBaseAppaltoOptionalType,DatiBaseLottoOptionalType,DatiBaseAggiudicazioneOptionalType,LottoP7_2BaseType,DatiBaseLottoP7_3Type,DatiBaseCPVP7Type,DatiBaseCPVPLType,DatiBaseContrattoP7Type,DatiBaseProceduraADType, DatiBaseStrumentiProceduraAType, DatiBaseSubappaltiRequiredType
  * modificati gli oggetti AppaltoP6BaseType,LottoP6BaseType: tolta la property datibase    
  * LottoP3BaseType eliminati i campi afferenteInvestimentiPNRR, categoria.
  * DatiBaseAggiudicazioneType: aggiunto il required
  * modificato l'oggetto AppaltoAType: eliminato il campo relazioneUnicaSulleProcedure
  * modificati gli oggetti AppaltoA1_29Type, AppaltoA1_30Type, AppaltoA1_33Type, AppaltoA1_34Type : aggiunto il campo relazioneUnicaSulleProcedure
  * modificati gli oggetti AggiudicazioneCompletaType e AggiudicazioneBaseType: eliminato il campo numeroOfferteAmmesse
  * modificati gli oggetti AggiudicazioneA1_29Type, AggiudicazioneA1_30Type, AggiudicazioneA1_32Type, AggiudicazioneA1_33Type, AggiudicazioneA1_34Type, AggiudicazioneA1_35Type, AggiudicazioneA1_36Type, AggiudicazioneA1_37Type, AggiudicazioneA4Type: aggiunto il campo numeroOfferteAmmesse
  * modificati gli oggetti ModificaContrattualeType,ModificaContrattuale_40Type: tolta la property idcontratto

* modello-dati-schede-A2.32.yaml, modello-dati-schede-A2.33.yaml, modello-dati-schede-A2.34.yaml, modello-dati-schede-A2.35.yaml:
  * modificata la property datiBaseAggiudicazioneSubappalto: sostituito il puntamento all'oggetto DatiBaseAggiudicazioneSubappaltoType con DatiBaseSubappaltiType
  * rinominata la property datibaseSubappalti in datiBaseSubappalti

* modello-dati-schede-A2.29.yaml, modello-dati-schede-A2.30.yaml, modello-dati-schede-A2.31.yaml, modello-dati-schede-A7.1.2.yaml, modello-dati-schede-A3.1.yaml, modello-dati-schede-A3.2.yaml, modello-dati-schede-A3.3.yaml, modello-dati-schede-A3.4.yaml, modello-dati-schede-A3.5.yaml:
	* rinominata la property datiBaseAggiudicazioneSubappalto in datiBaseSubappalti

* modello-dati-schede-PL2.7.yaml,modello-dati-schede-PL2.8.yaml,modello-dati-schede-PL2.9.yaml:
	* eliminati i required dei campi accordoQuadro, sistemaDinamicoAcquisizione dalla property datiBaseStrumentiProcedura

* modello-dati-schede-A2.37.yaml,modello-dati-schede-A2.36.yaml:
	* modificata la property datiBaseProcedura tolto il required perché inserito nell'oggetto DatiBaseProceduraType referenziato

* modello-dati-schede-P3.5.yaml,modello-dati-schede-P3.4.yaml,modello-dati-schede-P3.3.yaml,modello-dati-schede-P3.2.yaml,modello-dati-schede-P3.1.yaml: 
	* modificato l'oggetto lotti: 
	 * cambiata la reference di datiBaseDocumenti da DatiBaseDocumentiType a DatiBaseDocumentiOptionalType
	 * aggiunti i campi afferenteInvestimentiPNRR, categoria
	 * aggiornata la reference di datiBase
	 * eliminati i required da datiBase e DatiBaseAggiudicazioneType perché già presenti nell'oggetto referenziato

* modello-dati-schede-P2.24.yaml,modello-dati-schede-P2.23.yaml,modello-dati-schede-P2.21.yaml,modello-dati-schede-P2.20.yaml,modello-dati-schede-P2.19.yaml,modello-dati-schede-P2.14.yaml,modello-dati-schede-P2.13.yaml,modello-dati-schede-P2.12.yaml,modello-dati-schede-P2.11.yaml,modello-dati-schede-P2.10.yaml:
	* modificato l'oggetto appalto: modificate le property datiBaseProcedura e datiBase: tolto il required perché inserito inserito negli oggetti referenziati
	* modificato l'oggetto lotti eliminando il required perché già presente nell'oggetto DatiBaseDocumentiType referenziato 

* modello-dati-schede-P2.12.yaml:
	* resa array la property lotti 

* modello-dati-schede-P2.18.yaml,modello-dati-schede-P2.17.yaml,modello-dati-schede-P2.16.yaml:
	* aggiunto l'oggetto DatiBaseStrumentiProceduraType con i required richiesti
	* modificato l'oggetto appalto:		
		modificata la property datiBaseStrumentiProcedura referenziando il nuovo oggetto DatiBaseStrumentiProceduraType
		modificata la property datiBase aggiornando la reference all'oggetto DatiBaseAppaltoOptionalType
	* modificato l'oggetto lotti:
		modificato l'oggetto lotto eliminando il required perché già presente nell'oggetto DatiBaseDocumentiType referenziato
		modificata la property datiBase aggiornando la reference all'oggetto DatiBaseLottoOptionalType

* modello-dati-schede-P6.1.yaml:
	* inseriti gli oggetti AppaltoP6_1Type, LottoP6_1Type 
	* modello-dati-schede-P6.2.yaml:
	* inserita la property datiBase negli oggetti AppaltoP6_2Type eLottoP6_2Type con i required opportuni

* modello-dati-schede-P7.2.yaml:
	* modificata la reference dell'oggetto LottoP7_2Type
	* aggiunto l'oggetto QuadroEconomicoType

* modello-dati-schede-P7.3.yaml: 
	* modificata la reference all'oggetto datiBase e datiBaseDocumenti

* modello-dati-schede-AD2_25.yaml, modello-dati-schede-AD2_26.yaml, modello-dati-schede-AD2_27.yaml, modello-dati-schede-AD2_28.yaml:
	* modificata la reference dell'oggetto datiBaseProcedura

* modello-dati-schede-A2_29.yaml,modello-dati-schede-A2_30.yaml,modello-dati-schede-A2_31.yaml,modello-dati-schede-A3_4.yaml:
	* cambiata la reference degli oggetti datiBaseStrumentiProcedura e datiBaseSubappalti

* modello-dati-schede-A7_1_2.yaml:
	* cambiata la reference della property datibaseprocedura

* modello-dati-schede-NAG.yaml:
	* tolto il required dalla property datiBaseRisultatoProcedura

* modello-dati-schede-M1.yaml,modello-dati-schede-M1.40.yaml,modello-dati-schede-M2.yaml,modello-dati-schede-M2.40.yaml:
	* modificato l'array delle modifiche contrattuali in property singola.
	* spostato l'idcontratto dalla property modifica all'anac form.
   
### Tipologiche
* subappalto.json:
  * modificati i valori secondo la codelist Applicability del TED
* errori.json
  * aggiornate descrizioni
  * inserito nuovo messaggio di errore ERR65
  * inserito nuovo messaggio di errore ERR66
    
</details>

<details>
<summary><h1> Note di rilascio del 13/11/2023</h1></summary>

## Modello Dati 
* modello-dati-fvoe-fva.yaml:
  * modificato tipoDato idRichiesta di RichiediDocumentoResponse
  * aggiunto attributo personaGiuridica in AnagraficaOEType utilizzato dall'operazione /recupera-anagrafica-oe
* modello-dati-npa.yaml:
  * aggiunto il type string per l'attributo lotIdentifier in LottoType
  * aggiunto ProfiloSAType utilizzato dall'operazione /recupera-profilo
  * aggiungo l'attributo idPianificazione all'oggetto EsitoOperazioneType
  * aggiunto l'attributo tipo all'oggetto DatiPianoBaseType
  * aggiunto l'attributo idPianificazione all'oggetto StatoAvvisoType
  * AvvisoBaseType estende il nuovo oggetto AvvisoCommonType e aggiunge gli attributi idAppalto e idPianificazione
  * AvvisoType estende il nuovo oggetto AvvisoCommonType e aggiunge l'attributo piano
  * spostata la scheda P7_3 nelle schede di pianificazione
* modello-dati-persona-giuridica.yaml:
  * nuovo file che riporta il modello dati della persona giuridica restituita dall'operazione /recupera-anagrafica-oe    
    
### Regole
* P*.dmn, A*.dmn:
	* revisionate le regole 

### Schede
* modello-dati-schede-AC1.yaml:
	* modificata descrizione scheda
* modello-dati-schede-CS1.yaml:
	* cambiato idcontratto con idscheda di esito subappalto
 	* aggiunto nuovo campo motivoMancataEsecuzioneSubappalto
* modello-dati-schede-CO1.yaml:
	* modificato l'oggetto ConclusioneType aggiungendo i campi motiviRisoluzione, dataStipula, dataEsecutivita.
* modello-dati-schede-dati-comuni.yaml:
	* modificato l'oggetto AggiudicazioneA4Type: corretta la label datiBaseAggiudicazioneAppalto
 	* ove presente sia idGruppo sia idPartecipante eliminato idGruppo in quanto sarà usato solo l’idPartecipante
  	* aggiornato il riferimento alla tipologica motivazioneCIG.json
  	* reso obbligatorio partecipanti negli oggetti usati dalle schede di affidamento diretto
  	* aggiornato l'oggetto DefinizioneType utilizzato nella scheda di collaudo CL1
  	* aggiunto l'enum MotivoMancataEsecuzioneSubappaltoEnum utilizzato nella scheda di conclusione subappalto CS1
  	* riscritti gli enum in upper case
* modello-dati-schede-S1.yaml:
	* aggiunto l'oggetto anacForm.elencoSoggettiRichiedenti[] che ingloba l’attuale modello dati definito
 	* rinominato idGruppo dentro soggettiInteressati in idPartecipante
* modello-dati-schede-S2.yaml:
	* idPartecipante: da tipo string diventa tipo uuid
 	* aggiunto l'oggetto anacForm.elencoSoggetti[] che ingloba l’attuale modello dati definito
 * modello-dati-schede-S3.yaml:
	* aggiunto l'oggetto anacForm.elencoIncarichi[] che ingloba l’attuale modello dati definito
	* modificato l’oggetto datiPersonaGiuridica dentro incarichi[] in un array datiPersonaGiuridica[]
 	* modificato l’oggetto datiPersonaGiuridica dentro prestazioni[] in un array datiPersonaGiuridica[]
 * modello-dati-schede-A3_6.yaml, modello-dati-schede-AD*.yaml:
 	* aggiunto l'oggetto stazioniAppaltanti
  	* modificato l'oggetto offertePresentate in partecipanti
   	* modificato l'oggetto aggiudicatario in partecipanti
* modello-dati-schede-P2*.yaml:
	* eliminata la doppia reference agli oggetti AppaltoBaseType e LottoBaseType
* modello-dati-schede-A*.yaml:
	*  reso idPartecipante obbligatorio
 	*  reso offertePresentate obbligatorio
* modello-dati-schede-P*.yaml:
	* modificato il nome dell'attributo idSchedaPreinformazione in idPianificazione
* modello-dati-schede-RSU1.yaml:
	* aggiunto il campo codiceFiscaleDittaACascata
 	* reso il campo cpv array
* modello-dati-schede-SC1.yaml:
	* modificato il tipo del campo importoCauzione in number, double.
* modello-dati-schede-CL1.yaml:
	* riscritto enum in upper case.
* modello-dati-schede-AD4.yaml:
	* aggiornata reference verso PartecipanteADType 
### Tipologiche
* errori.json
  * aggiunti i seguenti messaggi di errore: ERR67, ERR68, ERR69, ERR70, ERR71, ERR72, ERR73, ERR74, ERR75, ERR76, ERR77, ERR78, ERR79, ERR80, ERR81, ERR82, ERR83, ERR84, ERR85, ERR86, ERR87, ERR88, ERR89, ERR90, ERR91, ERR92, SEC14, SEC15, FVX31, FVX32, FVX33, FVX34, REG78
* tipoRuolo.json
  * aggiunti i nuovi valori DRP1, DRP2, DRP3 ed eliminato DRP
* statoContratto.json
  * aggiornati i valori della tipologica
* tipoPiano.json
  * aggiornati i valori della tipologica
* tipoIncarico.json:
  * eliminati i codici 9,11, 12, 14, 15, 16, 17 e 19
* statoComprova.json
  * nuova tipologica ad uso interno
* statoUtilizzo.json
  * nuova tipologica ad uso interno
* motivazioneCig.json: rinominata in motivazioneCIG.json
* motivoMancataEsecuzioneSubappalto.json
	* nuova tipologica utilizzata nella scheda di conclusione di una richiesta di subappalto   

## Orchestratore
* Aggiornato il file schema-cronologia-schede.xlsx
  
## Specifiche Interfacce
* specifiche-servizi-appalto.yaml:
  * inserita operazione /recupera-profilo
  * per l'operation /esito-operazione aggiunto in input idPianificazione
  * per le operation /modifica-avviso, /rettifica-avviso, /cancella-avviso, /ricerca-avviso aggiunto in input idPianificazione
* documento-specifiche-servizi-npa.md
  * aggiornamento dei ruoli nei paragrafi 4.4 Utenti e ruoli e 4.5 Servizi e ruoli
  * aggiornamento conferma-piano nel paragrafo 6 Contesto pianificazioneAppalto
* specifiche-servizi-fvoe-fva.yaml
  * modificata la descrizione per l'operation /recupero-anagrafica-oe
    
## Documentazione
* Nella sezione Standard adottati del file README.md è stata aggiornata la versione sdk dell'eForms da adottare (1.9.0).
</details>

<details>
<summary><h1> Note di rilascio del 24/11/2023</h1></summary>

## Modello Dati 
* modello-dati-npa.yaml:
  * eliminato attributo oggettoPrincipaleContratto in LottoType per adeguamento eform 1.9
    
### Regole
* inserite le regole di esecuzione
* AD*.dmn, P1*.dmn, P2*.dmn, P3_4.dmn, A1*.dmn, A2*.dmn:
	* modificata la REG8

### Schede
* modello-dati-schede-AD*.yaml, modello-dati-schede-A3_6.yaml, modello-dati-schede-P7_1_1.yaml, modello-dati-schede-P7_1_2.yaml, modello-dati-schede-P7_1_3.yaml,modello-dati-schede-P7_2.yaml:
	* inseriti gli attributi: importo, oggetto, oggetto contratto, codNuts, codIstat, categoria, ccnl
* modello-dati-schede-AD*.yaml e modello-dati-schede-P7*.yaml:
	* resa la cpv secondaria opzionale
* modello-dati-schede-dati-comuni.yaml:
	*  aggiunto l'oggetto MultilinguaType per l'invio dei dati in multilingua
 	* modificati gli oggetti DatiBaseAppaltoType,DatiBaseAppaltoOptionalType,DatiBaseAppaltoPLType,DatiBaseAppaltoADType,DatiBaseLottoType,DatiBaseLottoOptionalType,DatiBaseLottoPLType,DatiBaseLottoP7_3Type,DatiBaseLottoADType: aggiunto l'attributo oggettoMl per il multilingua
  	* modificato l'oggetto DatiBaseAccessibilitaType: aggiunto l'attributo giustificazioneMl per il multilingua
  	* modificato l'oggetto DatiBaseModificaContrattualeType: aggiunto l'attributo causaModificaMl per il multilingua
  	* modificati gli oggetti PartecipanteType, PartecipanteADType: aggiunto l'attributo paeseOperatoreEconomicoMl per il multilingua
  	* modificato l'oggetto DatiBaseProceduraCompletoType:
  		* aggiunto l'attributo giustificazioneProceduraAccelerataMl per il multilingua
  	 	* modificato il type dell'attributo giustificazioneProceduraAccelerata
  	* aggiunto il campo array categoriaScorporabile per tutti gli oggetti lotto.
  	* modificati gli oggetti DatiBaseRisultatoProceduraType e DatiBaseEsitoRisultatoProceduraType: cambiato il nome del campo esito in esitoProcedura
  	* modificato l'oggetto PartecipanteType: eliminate le imprese ausiliarie
  	* modificato l'oggetto PartecipanteADType:
  		* eliminate le imprese ausiliarie.
  	 	* aggiunte le obbligatorietà sui campi
	* reso opzionale il campo tipologiaLavoro
* modello-dati-schede-IR1.yaml:
	* modificato l'oggetto RitardoType: aggiunto l'attributo motivoSospensioneMl per il multilingua
* modello-dati-schede-P5.yaml:
	* modificato l'oggetto LottoP5Type: aggiunto l'attributo oggettoMl per il multilingua
 	* aggiunto l'array delle stazioni appaltanti
* modello-dati-schede-P7.3.yaml:
	* aggiunto l'array delle stazioni appaltanti
 	* tolti gli attributi idSchedaPreinformazione e termineRidottoAvvisoPreinformazione
* modello-dati-schede-RSU1.yaml:
	* modificato l'oggetto SubappaltoType: aggiunto l'attributo oggettoMl per il multilingua
* modello-dati-schede-SA1.yaml: 
	* modificato l'oggetto AvanzamentoType: aggiunto l'attributo denominazioneAvanzamentoMl per il multilingua
* modello-dati-schede-SC1.yaml:
	* idPartecipante: da tipo string diventa tipo uuid
* modello-dati-schede-I1.yaml:
	* resi opzionali i campi consegnaFrazionata e avvioPerFasi
* modello-dati-schede-AD5.yaml:
	* tolti i campi codiceFiscaleSA e denominazioneSA dall'oggetto appalto.
 	* reso opzionale il campo cup
* modello-dati-schede-P3*.yaml, modello-dati-schede-P6*.yaml, modello-dati-schede-P7_2.yaml, modello-dati-schede-AD*.yaml, modello-dati-schede-RSU1.yaml:
	* reso obbligatorio il campo espd
* adeguamento eform 1.9: eliminato l'attributo oggettoPrincipaleContratto in tutte le schede. Il campo per indicare l'oggetto del contratto è oggettoContratto e la tipologica di riferimento è la oggettoContratto.json con i valori previsti dal TED.
* modello-dati-schede-P4_2.yaml,modello-dati-schede-P4_3.yaml,modello-dati-schede-P4_4.yaml,modello-dati-schede-P4_5.yaml,modello-dati-schede-P4_6.yaml, modello-dati-schede-M1.yaml, modello-dati-schede-M1.40.yaml:
	* reso obbligatorio il campo eform
* modello-dati-schede-P3*.yaml, modello-dati-schede-P2_18.yaml:
	* reso obbligatorio il campo stazioniAppaltanti
   
### Tipologiche
* statoPiano.json
  * aggiunti i nuovi valori IN_ATT_PUBB, IN_STOP_PUBB e PUBB
* errori.json
  * aggiunti i seguenti messaggi di errore: ERR93, FVX36, FVX37, FVX38
  * aggiunti i messaggi delle regole di esecuzione
* esito.json: rinominata in esitoProcedura.json
* accessibilita.json, accordoQuadro.json, affidamentiRiservati.json, criteriAggiudicazione.json, durata.json, esitoProcedura.json, giustificazione.json, giustificazioniAggiudicazioneDiretta.json, lingue.json, motiviModifica.json, oggettoContratto.json, sistemaDinamicoAcquisizione.json, subappalto.json, tipoClassificazione.json, tipoProcedura.json:
	* inserite le descrizioni in tedesco
* motiviRevisionePrezzi.json: rinominata in motivoRevisionePrezzi.json

## Orchestratore
* Aggiornato il file schema-cronologia-schede.xlsx
</details>

<details>
<summary><h1> Note di rilascio del 27/11/2023</h1></summary>

## Modello Dati 

    
### Regole
* AD5.dmn:
	* eliminata la regola REG53 perché il modello dati non richiede il ruoloOE.
* AD4.dmn:
	* eliminate le regole REG34, REG35, REG36 perché non valide per questa scheda.

### Schede
* modello-dati-schede-A2_29.yaml, modello-dati-schede-A2_30.yaml, modello-dati-schede-A2_31.yaml:
	* modificata la reference dell'oggetto datiBaseProcedura
* modello-dati-schede-P1.10.yaml,modello-dati-schede-P1.11.yaml,modello-dati-schede-P1.12.yaml,modello-dati-schede-P1.13.yaml,modello-dati-schede-P1.16.yaml,modello-dati-schede-P1.17.yaml,modello-dati-schede-P1.20.yaml,modello-dati-schede-P1.21.yaml,modello-dati-schede-P2.10.yaml,modello-dati-schede-P2.11.yaml,modello-dati-schede-P2.12.yaml,modello-dati-schede-P2.13.yaml,modello-dati-schede-P2.16.yaml,modello-dati-schede-P2.17.yaml,modello-dati-schede-P2.20.yaml,modello-dati-schede-P2.21.yaml,modello-dati-schede-P3.1.yaml,modello-dati-schede-P3.3.yaml,modello-dati-schede-P3.4.yaml,modello-dati-schede-AD3.yaml,modello-dati-schede-AD1.25.yaml,modello-dati-schede-AD1.26.yaml,modello-dati-schede-AD1.28.yaml,modello-dati-schede-AD2.25.yaml,modello-dati-schede-AD2.26.yaml,modello-dati-schede-AD2.28.yaml
	* reso obbligatorio l'attributo quadroEconomicoStandard
</details>

<details>
<summary><h1> Note di rilascio del 30/11/2023</h1></summary>

## Scenari di esempio 
* Aggiunta la cartella [scenari-di-esempio](docs/scenari-di-esempio) che riporta la sequenza di operazioni da eseguire per ottenere l'aggiudicazione di un appalto nel settore ordinario sopra soglia
  
## Documentazione
* Nel file README.md è stato aggiunto il riferimento alla nuova sezione Scenari di esempio
</details>

<details>
<summary><h1> Note di rilascio del 04/12/2023</h1></summary>
	
## Modello Dati 

### Regole
* S3.dmn
	* riviste le regole
### Schede
* modello-dati-schede-I1.yaml:
	* modificato l'oggetto DatiInizioType: corretto il nome dell'attributo dataDisposizioneInizio (ISSUE 748)
### Tipologiche
* errori.json
  * aggiunti i seguenti messaggi di errore: ERR94
* tipoSoggettoANAG.json
  * nuova tipologica ad uso interno
* naturaGiuridicaANAG.json
  * nuova tipologica ad uso interno
  
## Orchestratore  
* Aggiornato il file schema-cronologia-schede.xlsx
</details>

<details>
<summary><h1> Note di rilascio del 18/12/2023</h1></summary>

## Modello Dati 
* modello-dati-npa.yaml:
  * aggiunto idAvvisoPVL in DatiPubblicazioneITType
  * aggiunti publicationId e publicationUrl in DatiPubblicazioneEUType
  * aggiunti codiceScheda e codiceNuovaScheda in EsitoOperazioneType
       
### Regole

### Schede
* modello-dati-schede-CSU1.yaml:
  * eliminata perché non utlizzata
* modello-dati-schede-AD3.yaml, modello-dati-schede-AD4.yaml, modello-dati-schede-AD5.yaml, modello-dati-schede-P6.1.yaml, modello-dati-schede-P6.2.yaml, modello-dati-schede-P7.2.yaml:
  * reso opzionale il campo espd
* modello-dati-schede-AD2*.yaml,modello-dati-schede-AD3.yaml,modello-dati-schede-AD4.yaml,modello-dati-schede-AD5.yaml:
	* inserito l'oggetto datiBaseDocumenti
    
### Tipologiche
* errori.json
  * aggiunti i seguenti messaggi di errore: ERR95
* CPV.json:
  * eliminati i codici duplicati 

## Orchestratore  
* Aggiornato il file schema-cronologia-schede.xlsx
</details>

<details>
<summary><h1>Note di rilascio del 31/01/2024 (esercizio 01/03/2024 ore 13:00)</h1></summary>

## Pianificazione orario
Il rilascio in esercizio è pianificato per le ore 13:00 e avra' una durata di circa un'ora, durante la quale i servizi PCP non saranno raggiungibili.

## Modello Dati 
* modello-dati-npa.yaml:
  * modificato l'attributo $ref dell'oggetto scheda in AvvisoType
    
### Regole (IN ESERCIZIO IL 09/02/2024)
* P1_16.dmn, P1_17.dmn, P1_18.dmn, P1_19.dmn, P1_20.dmn, P1_21.dmn, P1_23.dmn, P1_24.dmn,P2_16.dmn, P2_17.dmn, P2_18.dmn, P2_19.dmn, P2_20.dmn, P2_21.dmn, P2_23.dmn, P2_24.dmn, P3*.dmn, P4*.dmn:
  * aggiunte le regole REG95, REG96, REG97 sulla data di scadenza presentazione offerte e data scadenza presentazione invito

### Schede
* issue 712:
  * modello-dati-schede-dati-comuni.yaml: oggetto DatiPersonaGiuridicaType: sostituito idgruppo con idPartecipante. 
* issue 694, 799:
  * modello-dati-schede-dati-comuni.yaml: oggetto OfferteType: reso obbligatorio il campo aggiudicatario.
* issue 448,548,567,875:	
  * modello-dati-schede-CO2.yaml: oggetto AnacFormCO2Type: inserito cig allo stesso livello dell’oggetto conclusione.
  * modello-dati-schede-CO1.yaml: oggetto AnacFormCO1Type: inserita la doppia chiave: idContratto e cig
* issue 796:
  * modello-dati-schede-A3_6.yaml: eliminato l'oggetto datiBaseRisultatoProcedura da AggiudicazioneA3_6Type
* issue 599:
  * modello-dati-schede-dati-comuni.yaml, modello-dati-schede-A3.6.yaml, modello-dati-schede-PL2.7.yaml, modello-dati-schede-PL2.8.yaml, modello-dati-schede-PL2.9.yaml, modello-dati-schede-P3.4.yaml, modello-dati-schede-P2.10.yaml, modello-dati-schede-P2.11.yaml, modello-dati-schede-P2.16.yaml, modello-dati-schede-P2.17.yaml, modello-dati-schede-P2.18.yaml, modello-dati-schede-AD3.yaml, modello-dati-schede-AD4.yaml, modello-dati-schede-AD5.yaml: modificata la descrizione dei dati comuni con il ted
* issue 308:
  * modello-dati-schede-RSU1.yaml: modificata la cardinalità dell'oggetto codiceFiscaleDitta. Diventato array codiciFiscaliOE
* issue 850, 855, 912:
  * reso offertePresentate obbligatorio nelle schede A1_31, A2_31, A3_5
* issue 854:
  * reso offertePresentate obbligatorio nella scheda A3_3 
* tolto il campo idAppalto da tutte le schede.
* PL,P*,AD*: reso obbligatorio l'oggetto datiBaseDocumenti con il link SA su tutte le schede in cui il campo url è obbligatorio.
* modello-dati-schede-P5.yaml:
  * eliminati i campi oggetto, oggettoMl, oggettoContratto, importo da LottoP5Type e aggiunto il campo datiBase, contenenti i campi oggetto, oggettoMl, oggettoContratto, importo.
 * modello-dati-schede-dati-comuni.yaml:
   * aggiunta obbligatorietà del campo datiBase.importo.
  * eliminato il pattern nei campi percentuale e inseriti gli attributi minimum =0 e maximum=100
 * P2*,P3_4,P3_5,P4*,P6*,P7*,PL2_8:
  * reso obbligatorio l'oggetto datiBaseTerminiInvio
       
### Tipologiche
* aggiornata tipoDocumento.json
* aggiornata ruoloOE.json
* aggiornata categoria.json: eliminate le voci non più valide
* aggiornata codIstat.json: eliminate le voci non più valide, eliminata la voce "non classificato", corretti i codici inserendo la codifica a 9 cifre
* aggiornata codNuts.json: eliminate le voci non più valide, eliminata la voce "non classificato"
* tipoCatastoStato.json
  * nuova tipologica utilizzabile per la compilazione della richiesta di documentazione 
* tipoFormaGiuridica.json
  * nuova tipologica utilizzabile per la compilazione della richiesta di documentazione
* aggiornata errori.json
  
## Orchestratore  
* Modificata la colonna N "pubblicazioneNazionale": 
  * scheda AD3: impostato pubblicazioneNazionale a SI
  * schede A3_1, A3_2, A3_3: impostato pubblicazioneNazionale a NO (modifica già pubblicata)
* Modificata la colonna R "schedaSuccessiva": 
  * scheda CO1: inclusa se stessa come scheda successiva
  * scheda CO2: inclusa se stessa come scheda successiva
  * per le schede di indizione sottosoglia:
  	* dove prevista come scheda successiva S1,S2 diventa S1,S2,NAG
  	* dove prevista come scheda successiva S2 diventa S2,NAG
  	* dove prevista come scheda successiva S1 diventa S1,NAG
  * per la scheda S1 diventa S2,NAG
</details>

<details>
<summary><h1>Note di rilascio del 09/02/2024 (Segnalazioni chiuse in Esercizio)</h1></summary>

### Regole
* Ticket#2024012460000868:
  * AD4.dmn: eliminate le regole REG69, REG70, REG71
* Issue 1010:
  * AC1.dmn: corretto il messaggio di errore e modificata la REG74 perché accetti anche lo 0 nel campo oneriDerivanti. 
* Issue 1076:
  * P*.dmn: corretta la REG15
* P1_18.dmn, P2_18.dmn, P5.dmn, A3_6.dmn: corretta la sintassi
* AD5.dmn: aggiundo controllo su importo dati base

### Tipologiche
* aggiornata errori.json
</details>

<details>
<summary><h1>Note di rilascio del 12/03/2024 (Segnalazioni chiuse in Esercizio)</h1></summary>

### Segnalazioni
* Issue 996, 1046, 1052, 1130, 1249:
  * fix messaggio di errore troncato proveniente dal TED
* Issue 1174, 1156, 1134:
  * fix errore partecipante ERR77
    
### Tipologiche
* aggiornata errori.json
* strumentiSvolgimentoProcedure.json: riattivata la voce con codice 5
</details>

<details>
<summary><h1>Note di rilascio del 15/03/2024 (in Esercizio)</h1></summary>
 
### Tipologiche
* misurePremiali.json: inserita la voce con codice 13
* fattispecieTracciabilita.json: inserita la voce con codice 11
</details>

<details>
<summary><h1>Note di rilascio del 26/03/2024 (in Esercizio)</h1></summary>
 
### Tipologiche
* errori.json: aggiunti i valori REG105, REG106
* codNUTS.json: aggiunti i valori per allineare la tipologica al TED

### Regole
* P1*,P2*,P3*,P4*, P6*, P7*, PL*: inserito controllo REG105 e REG106 sulla validità dei datiBaseTerminiInvio

### Orchestratore  
* Scheda S3: aggiornati i valori per la colonna "schedaSuccessiva"

</details>

<details>
<summary><h1>Note di rilascio del 05/04/2024 (in Esercizio)</h1></summary>

**NOTA: La nuova operazione /richiedi-documenti è utilizzabile in ambiente di qualificazione a partire dal 6 giugno**

## Modello Dati
* modello-dati-fvoe-fva.yaml:
  * creato un nuovo oggetto DatiSA_00004. Oggetto che riporta i dati per richiedere il documento CERTIFICATO DEL CASELLARIO GIUDIZIARIO (INTEGRALE).
  * creato un nuovo oggetto DatiSA_00020. Oggetto che riporta i dati per richiedere il documento CERTIFICATO DELL'ANAGRAFE DELLE SANZIONI AMMINISTRATIVE DIPENDENTI DA REATO
  * creato un nuovo oggetto DatiSA_00036. Oggetto che riporta i dati per richiedere il documento DATI REDDITUALI SOCIETA DI PERSONE e per il documento DATI REDDITUALI IMPRESA INDIVIDUALE
  * creato un nuovo oggetto DatiSA_00047. Oggetto che riporta i dati per richiedere il documento CONSISTENZA MEDIA PERSONALE
  * creato un nuovo oggetto DatiSA_00048. Oggetto che riporta i dati per richiedere il documento COSTO COMPLESSIVO PERSONALE
  * creato un nuovo oggetto DatiSA_00050. Oggetto che riporta i dati per richiedere il documento COMUNICAZIONE ANTIMAFIA
  * creato un nuovo oggetto DatiSA_00899. Oggetto che riporta i dati generici per richiedere il documento all' Operatore Economico
  * creato un nuovo oggetto DocumentoRichiediType Oggetto che riporta i dati della Richiesta di Documentazione verso gli enti certificanti
 
## Specifiche Interfacce
* specifiche-servizi-fvoe-fva.yaml:
  * inserita operazione richiedi-documenti
</details>

<details>
<summary><h1>Aggiornamento documentazione del 24/04/2024</h1></summary>
	
## read.me
* Pubblicazione ambiente ATTESTAZIONE
  
## documento-specifiche-servizi-npa.md 
* Aggiornamento descrizione servizio modifica-avviso
</details>

<details>
<summary><h1>Note di rilascio del 15/05/2024 (in Esercizio)</h1></summary>

### Tipologiche
* errori.json: aggiunti gli errori ERR110, ERR111
* motivoEsclusioneOrdinarioSpeciale: riattivato codice 24
</details>

<details>
<summary><h1>Note di rilascio del 21/05/2024 (in Esercizio il 30/05/2024)</h1></summary>

### Schede 
* modello-dati-schede-P2*.yaml, modello-dati-schede-P3*.yaml, modello-dati-schede-P7_3.yaml, modello-dati-schede-AD2*.yaml,modello-dati-schede-AD3.yaml, modello-dati-schede-AD4.yaml, modello-dati-schede-AD5.yaml, modello-dati-schede-A3_6.yaml, modello-dati-schede-dati-comuni.yaml:
	* reso obbligatorio l'oggetto datiBaseCPV e il campo cpvPrevalente
 * **[PROCESSO DI ANNULLAMENTO PROCEDURA O COMUNICAZIONE NUOVO IMPORTO/CUP]** modello-dati-schede-CM1.yaml, modello-dati-schede-CM2.yaml, modello-dati-schede-ANN.yaml:
 	* Nuove schede CM1, CM2 e ANN per annullamento procedura (ANN) o comunicazione nuovo importo per appalti sopra (CM1) e sotto (CM2) i 5K euro.
* modello-dati-schede-P7_1_1.yaml, modello-dati-schede-P7_1_2.yaml, modello-dati-schede-P7_1_3.yaml, modello-dati-schede-P7_2.yaml:
	* eliminata l'obbligatorietà del campo motivazioneCIG
* modello-dati-schede-P3_4.yaml, modello-dati-schede-P3_5.yaml, modello-dati-schede-P7_3.yaml:
	* resi obbligatori l'oggetto datiBaseDocumenti e il campo url
* modello-dati-schede-NAG.yaml: reso obbligatorio l'oggetto datiBaseRisultatoProcedura
* modello-dati-schede-M2.yaml,modello-dati-schede-M2_40.yaml: reso obbligatorio l'oggetto datiBaseModificaContrattuale
* modello-dati-schede-dati-comuni.yaml, modello-dati-schede-A3_6.yaml, modello-dati-schede-AD3.yaml, modello-dati-schede-AD4.yaml, modello-dati-schede-AD5.yaml, modello-dati-schede-P5.yaml:
	*  Impostata la minLength a 8 sul codiceAppalto (si raccomanda l'adozione immediata per consentire l'enforcement rinviato a settembre)
  
## Modello Dati
 * **[PROCESSO DI ANNULLAMENTO PROCEDURA O COMUNICAZIONE NUOVO IMPORTO/CUP]** modello-dati-npa.yaml:
	*  aggiunti i riferimenti alle nuove schede (CM1,CM2,ANN) nell'oggetto SchedaPostPubblicazioneType

## Orchestratore
* righe relative alle schede P3_1, P3_2, P3_3, P6_1, P6_2, P5, AD4: aggiornata la colonna scheda successiva per includere le nuove schede CM1, ANN
* riga relativa alla scheda AD5: aggiornata la colonna scheda successiva per includere le nuove schede CM2, ANN
* inserite nuove schede CM1, CM2, ANN

### Regole
* **[PROCESSO DI ANNULLAMENTO PROCEDURA O COMUNICAZIONE NUOVO IMPORTO/CUP]** CM1.dmn, CM2.dmn, ANN.dmn:
  * regole relative alle nuove schede CM1, CM2 e ANN per annullamento procedura (ANN) o comunicazione nuovo importo o cup per appalti sopra (CM1) e sotto (CM2) i 5K euro.
* AD*.dmn, A3_6.dmn:
  * inserito controllo che ci sia un solo idPartecipante
* **IN ESERCIZIO DAL 15/03/2024** P7_1*.dmn,P7_2.dmn,P6*.dmn,P1_10.dmn,P2_10.dmn,P1_11.dmn,P2_11.dmn,P1_12.dmn,P2_12.dmn,P1_13.dmn,P2_13.dmn,P1_14.dmn,P2_14.dmn,PL1_7.dmn,PL2_7.dmn,PL1_8.dmn,PL2_8.dmn,PL1_9.dmn,PL_2_9.dmn,P4*.dmn,P3*.dmn,P1_16.dmn,P2_16.dmn,P1_17.dmn,P2_17.dmn,P1_18.dmn,P2_18.dmn,P1_19.dmn,P2_19.dmn,P1_20.dmn,P2_20.dmn,P1_21.dmn,P2_21.dmn,P1_23.dmn,P2_23.dmn,P1_24.dmn,P2_24.dmn:
  * inserite le regole di validazione REG105.dmn, REG106 per i campi scadenzaPresentazioneInvito e oraScadenzaPresentazioneOfferte
* P1*.dmn, P2*.dmn, P3*.dmn, P4*.dmn,P5.dmn, P6*.dmn, P7_1*.dmn,P7_2.dmn;
  * inserita la regola di validazione 110: somma dell'importo dei lotti compresa tra 80% e 100% dell'importo gara
* **IN ESERCIZIO DAL 30/04/2024**
  P1_23.dmn, P1_24.dmn;
  * eliminate REG98 e REG99    

### Tipologiche
* aggiornata errori.json
* aggiornata contrattiDisposizioniParticolari.json
* aggiornata fattispecieTracciabilita.json
* aggiornata motivoEsclusioneConcessione.json
* aggiornata motivoEsclusioneOrdinarioSpeciale.json
* aggiornata tipoFascicolo.json
* aggiornata tipoDocumento.json
* **[PROCESSO DI ANNULLAMENTO PROCEDURA O COMUNICAZIONE NUOVO IMPORTO/CUP]** motivoAnnullamento.json:
  * nuova tipologica per annullamento procedura.
* **[PROCESSO DI ANNULLAMENTO PROCEDURA O COMUNICAZIONE NUOVO IMPORTO/CUP]** motivoRichiestaModifica.json:
  * nuova tipologica per comunicazione nuovo importo o cup per appalti sopra (CM1) e sotto (CM2) i 5K euro.
* enteCertificante.json:
  * nuova tipologica usata internamente dal FE della SA per la trascodfica.
* aggiornata codiceScheda.json

</details>

<details>
<summary><h1>Note di rilascio del 02/08/2024 (Changelog-01)</h1></summary>
	
**NOTA**
* Pubblicazione contenuti su GitHub: già pubblicati
* Rilascio in Qualificazione: 07/08/2024
* Rilascio in Esercizio: 08/08/2024
  
### Tipologiche
* motivoEsclusioneOrdinarioSpeciale.json, fattispecieTracciabilità.json, motivoEsclusioneConcessione.json:
	* aggiunta la voce "Appalti Difesa e Sicurezza soggetti al D. Lgs 208/2011"
* tipoSoggetto.json:
	* eliminata la voce "RTI"
### Schede
* modello-dati-schede-P3.1.yaml:
	* rimossa la richiesta di ESPD
### Orchestratore
* modificata la colonna includeESPD a "NO" per la scheda P3_1
  
</details>

<details>
<summary><h1>Note di rilascio del 06/08/2024 (Changelog-02 - In Esercizio)</h1></summary>

**NOTA**
* Pubblicazione contenuti su GitHub: 12/09/2024
* Rilascio in Qualificazione: 24/09/2024 (rilasciata il 27/09/2024)
* Rilascio in Esercizio: 14/11/2024 (eseguito come da pianificazione)
  
**Disponibile in tutti gli ambienti**
    
## documento-specifiche-servizi-npa.md 
* Inserito paragrafo 11.3 Lista tipi documento richiedibili agli enti certificanti
  
## Specifiche Interfacce
* specifiche-servizi-fvoe-fva.yaml:
  * modificato esempio operazione richiedi-documenti
    
### Tipologiche
* statoAutorizzazione.json
  * aggiunto il valore: 05
* tipoDocumento.json:
  * aggiunti i seguenti valori: 00008, 00042, 00010 e 00011
* errori.json
  * aggiunto il valore : FVX58, REG111, REG113, FVC01, FVC02 FVX53, FVX54, FVX55, FVX56, FVX57, ERR114, ERR115, ERR116, ERR117, ERR118, ERR119, ERR120, ERR121, ERR122, ERR123
* tipoPrefettura.json
  * nuova tipologica utilizzata per la scelta della prefettura nella compilazione della richiesta del 00001-Comunicazione Antimafia
* enteCertificante.json
  * aggiunti i seguenti valori : MINLAV ISPLAV
* erroriEC.json
  * nuova tipologica utilizzata per la trascodifica degli errori provenienti dagli enti certificanti.
* aggiunta la tipologica operazioneSDA.json
* aggiunta la tipologica statoSDA.json Tipologica ad uso intern utilizzata dalla gestione dei partecipanti della scheda S0 dal FVOE2.0
* aggiunta la tipologica tipoNotifica.json Tipologica ad uso interno per la gestione delle notifiche inviate verso il RP e l'OE all'interno delle funzionalità del FVOE2.0
* codiceScheda.json: aggiunte le nuove schede per lo SDA: CSDA1, CSDA2, S0, ISDA1, ISDA2
    
### Modello Dati 
* modello-dati-fvoe-fva.yaml:
  * modificato Soggetto_00050 - nel "luogo di nascita" inserita una regex per controllare i comuni italiani e gli stati esteri
  * modificato DatiSA_00050 - Inserito il codice prefettura e altriSoggetti . Modifica RegExp per codice comune di nascita
  * modificato DatiNominativo_00004DatiNascita - nel "codice catasto comune italiano" modificata la regex per controllare i comuni italiani.
  * modificato il nome dei modelli dati utlizzato per richiedere i documenti agli enti certificanti. Rimosso il carattere "_"
* modello-dati-npa.yaml: aggiunti i riferimenti alle nuove schede ISDA1,ISDA2 nell'oggetto SchedaComunicaAppaltoType e S0,CSDA1,CSDA2 nell'oggetto SchedaPostPubblicazioneType
* rimosso il campo idSDA dall'oggetto AppaltoISDABaseType
* aggiunto il campo importo all'oggetto LottoISDABaseType
  
### Schede 
* issue 853: 
	* modello-dati-schede-P6.2.yaml: reso obbligatorio il quadroEconomicoStandard
* issue 1151:
	* modello-dati-schede-dati-comuni.yaml: per le schede P1_23 e P2_23 spostato il campo contrattiDisposizioniParticolari dall'oggetto appalto all'oggetto lotti, come per tutte le altre schede
* modello-dati-schede-S4.yaml:
	* modificata la descrizione della scheda
* modello-dati-schede-PL1_*.yaml:
	* aggiunta l'anacForm con l'oggetto stazioniAppaltanti.
* modello-dati-schede-PL2_7.yaml, modello-dati-schede-PL2_8.yaml, modello-dati-schede-PL2_9.yaml, modello-dati-schede-dati-comuni.yaml:
	* aggiunto l'oggetto stazioniAppaltanti in anacForm.
* modello-dati-schede-AD5.yaml:
	* eliminata l'obbligatorietà dell'oggetto datiBaseDocumenti e del campo url
* modello-dati-schede-P2_19.yaml, modello-dati-schede-S2.yaml:
	* aggiornata la descrizione della Scheda in coerenza con il file orchestratore.
*  modello-dati-schede-dati-comuni.yaml:
	* eliminati i campi saNonSoggettaObblighi24Dicembre2015 e iniziativeNonSoddisfacenti dall'oggetto lotto in tutte le schede
 	* Reso obbligatorio l'oggetto finanziamenti
  	* Reso obbligatorio oggetto ipotesiCollegamento
   	* Reso obbligatorio l'oggetto quadroEconomicoConcorsiProgettazione
  	* Motivo deroga: corretta la descrizione del campo
	* modalita acquisizione: resa facolativa nelle schede P_20 e P_21
  	* aggiunto il campo costituzionesocietascopo nelle schede P1_14, P2_14 ,P1_19, P2_19
   	* oggetto parita di genere: aggiunto il flag ulterioriMisurePremiali
   	* Reso obbligatorio il campo quadroEconomicoStandardRideterminato dell'oggetto ModificaContrattualeType
   	* Resi obbligatori gli importi del quadroEconomicoStandardRideterminato
    * Reso obbligatorio il campo offertaAnomala in offerteType
  * aggiunto l'enum OperazioneSDAEnum utilizzato nella scheda S0
  * In ComunicazioneType modificata la cardinalità del campo cup
  * aggiunto l'oggetto AppaltoISDABaseType utilizzato nelle schede ISDA1 e ISDA2
  * aggiunto l'oggetto LottoISDABaseType utilizzato nelle schede ISDA1 e ISDA2
  * aggiunto l'oggetto DatiBaseStrumentiProceduraSDAType utilizzato nella scheda ISDA2
  * aggiunto l'oggetto DatiBaseStrumentiProceduraCSDAType utilizzato nella scheda CSDA2
  * aggiunto l'oggetto DatiBaseDurataCSDAType utilizzato nella scheda CSDA2
  * modificato l'oggetto AppaltoP7_2Type: aggiunta la proprietà idSDA
* modello-dati-schede-A3_6.yaml, modello-dati-schede-AD3.yaml:
	* inserito il quadro economico delle concessioni
* modello-dati-schede-AD1_28.yaml, modello-dati-schede-AD2_28.yaml:
	* eliminato il quadro economico standard
* modello-dati-schede-AD1_25.yaml, modello-dati-schede-AD2_25.yaml, modello-dati-schede-AD1_26.yaml, modello-dati-schede-AD2_26.yaml:
	* eliminato il quadro economico delle concessioni
* modello-dati-schede-AD1_27.yaml, modello-dati-schede-AD2_27.yaml:
	* eliminati i quadri economici
* modello-dati-schede-PL2_1.yaml,modello-dati-schede-PL2_2.yaml,modello-dati-schede-PL2_3.yaml:
	* revisione schede: aggiunti nell'oggetto appalto i campi: importo, accordoQuadro, 	sistemaDinamicoAcquisizione,astaElettronica, fineSistemaDinamicoAcquisizione. Aggiunti nell'oggetto lotto i campi: lotidentifier, importo, cpv secondaria, criteriAggiudicazione, affidamentiRiservati, accessibilita, contrattiSuccessivi, dataInvioInviti. Eliminato il campo codNUTS.
* modello-dati-schede-PL2_7.yaml,modello-dati-schede-PL2_8.yaml,modello-dati-schede-PL2_9.yaml:
	* revisione schede: aggiunti nell'oggetto appalto i campi: proceduraAccelerata, giustificazioneProceduraAccelerata, giustificazioneProceduraAccelerataMl,fineSistemaDinamicoAcquisizione. Aggiunto nell'oggetto lotto il campo: contrattiSuccessivi
* modello-dati-schede-P7_3.yaml:
	* revisione schede: reso obbligatorio l'oggetto datiBaseDurata
* modello-dati-schede-P2_10.yaml,modello-dati-schede-P2_11.yaml,modello-dati-schede-P2_16.yaml,modello-dati-schede-P2_17.yaml, modello-dati-schede-P2_18.yaml:
	* revisione schede: resi obbligatori gli oggetti datiBaseAggiuntivi, datiBaseStrumentiProcedura
* modello-dati-schede-P2_12.yaml,modello-dati-schede-P2_13.yaml,modello-dati-schede-P2_14.yaml,modello-dati-schede-P2_19.yaml,modello-dati-schede-P2_20.yaml,modello-dati-schede-P2_21.yaml:
	* revisione schede: reso obbligatorio l'oggetto datiBaseAggiuntivi
* modello-dati-schede-P2_23.yaml,modello-dati-schede-P2_24.yaml:
	* revisione schede: reso obbligatorio l'oggetto datiBaseImporto
* modello-dati-schede-P3_1.yaml,modello-dati-schede-P3_2.yaml,modello-dati-schede-P3_3.yaml:
	* revisione schede: resi obbligatori gli oggetti datiBaseAggiuntivi,datiBaseAggiudicazione. Aggiunto nell'oggetto lotto il campo: ccnl
* modello-dati-schede-P3_4.yaml:
	* revisione schede: reso obbligatorio l'oggetto datiBaseAggiudicazione.
* modello-dati-schede-P3_5.yaml:
	* revisione schede: resi obbligatori gli oggetti: datiBaseAggiudicazione,tipoRealizzazione,ipotesiCollegamento
* modello-dati-schede-P4*.yaml:
	* revisione schede: resi obbligatori gli oggetti: ccnl,ipotesiCollegamento,datiBaseAggiuntivi
* modello-dati-schede-P6*.yaml:
	* revisione schede: resi obbligatori gli oggetti: datiBaseStrumentiProcedura,ipotesiCollegamento,datiBaseAggiudicazione
* modello-dati-schede-P7_1_1.yaml, modello-dati-schede-P7_1_2.yaml, modello-dati-schede-P7_1_3.yaml, modello-dati-schede-P7_2.yaml:
	* revisione schede:
 		* resi obbligatori gli oggetti: datiBaseContratto,datiBaseAggiudicazione,datiBaseAggiuntivi,contrattiDisposizioniParticolari.
 		* aggiunto l'oggetto datiBaseStrumentiProcedura
* modello-dati-schede-AD2_25.yaml,modello-dati-schede-AD2_26.yaml,modello-dati-schede-AD2_27.yaml,modello-dati-schede-AD2_28.yaml, modello-dati-schede-AD4.yaml:
	* revisione schede: reso obbligatorio l'oggetto datiBaseContratto
* modello-dati-schede-AD3.yaml:
	* revisione schede: resi obbligatori gli oggetti afferenteInvestimentiPNRR, datiBaseContratto.
* modello-dati-schede-AD5.yaml:
	* eliminati i campi ccnl, categoria e categoria scorporabile. Nell'oggetto datibasecontratto tolta l'obbligatorietà del campo codNuts.
* modello-dati-schede-A3_6.yaml:
	* revisione schede: resi obbligatori gli oggetti datiBaseContratto,datiBaseAggiudicazioneAppalto.
* modello-dati-schede-A2_29.yaml,modello-dati-schede-A2_30.yaml,modello-dati-schede-A2_31.yaml:
	* revisione schede: resi obbligatori gli oggetti datiBaseAggiudicazioneAppalto,datiBaseSubappalti, datiBaseRisultatoProcedura. aggiunti i campi offertaMinimoRibasso, proceduraAccelerata
* modello-dati-schede-A2_32,modello-dati-schede-A2_35: resi obbligatori gli oggetti: datiBaseRisultatoProcedura,datiBaseAggiudicazioneAppalto,quadroEconomicoConcessioni. Eliminato il campo nImpreseEscluseInsufficientiGiustificazioni. Aggiunto datiBaseProcedura
* modello-dati-schede-A2_33.yaml,modello-dati-schede-A2_34.yaml,modello-dati-schede-A2_36.yaml,modello-dati-schede-A2_37.yaml,modello-dati-schede-A3_1.yaml,modello-dati-schede-A3_2.yaml,modello-dati-schede-A3_3.yaml,modello-dati-schede-A3_5.yaml: resi obbligatori gli oggetti: datiBaseRisultatoProcedura,datiBaseAggiudicazioneAppalto
* modello-dati-schede-A3_4.yaml: resi obbligatori gli oggetti: datiBaseRisultatoProcedura,datiBaseAggiudicazioneAppalto,datiBaseStrumentiProcedura,datiBaseSubappalti
* modello-dati-schede-A4.yaml: resi obbligatori gli oggetti: numeroOfferteAmmesse,datiBaseRisultatoProcedura,datiBaseAggiudicazioneAppalto
* modello-dati-schede-A7_1_2.yaml: reso obbligatorio l'oggetto: datiBaseAggiudicazioneAppalto
* modello-dati-schede-ISDA1.yaml,modello-dati-schede-ISDA2.yaml,modello-dati-schede-S0.yaml,modello-dati-schede-CSDA1.yaml,modello-dati-schede-CSDA2.yaml: nuove schede per la gestione dello SDA
* modello-dati-schede-P7_2.yaml: 
  * inserito identificativo per lo SDA
  * all'interno della property "appalto" di AnacFormP7_2Type, è stato cambiato il riferimento adottato da AppaltoP7BaseType a AppaltoP7_2Type e perciò rimosso il campo "StrumentiSvolgimentoProcedure" dalla scheda P7_2 e sostituito con l'oggetto "datiBaseStrumentiProcedura"
* #48952 modello-dati-schede-CM1.yaml,modello-dati-schede-CM2.yaml,modello-dati-schede-AD5.yaml,modello-dati-schede-P5.yaml: modificata la cardinalità del campo cupLotto e del campo cup
* modello-dati-schede-P2_19,S2 modificata la descrizione delle schede
* modello-dati-schede-S0 Aggiunto il campo lotIdentier 
* modello-dati-schede-ISDA2 rimosso il campo lotIdentifier dall'oggetto LottoSDAType

  
## Orchestratore
* modificata a sì la colonna includeAnacForm per le schede PL1_*.
* inserite le informazioni per gestire il processo delle nuove schede SDA (ISDA1, ISDA2, S0, CSDA1, CSDA2)
* aggiunte schede ISDA1, ISDA2, S0, CSDA1, CSDA2

### Regole
* issue 1145: eliminata la REG13 da tutte le schede
* issue 1016, 1144, 1194, 1310: eliminata la REG67 dalle schede dove non è presente il campo giustificazioneProceduraAccelerata
* P7_1_1.dmn, P7_1_2.dmn, P7_1_3.dmn, P7_2.dmn:
	* inserito controllo sul campo motivazioneCIG
* ISDA1.dmn, ISDA2.dmn, S0.dmn, CSDA1.dmn, CSDA2.dmn: nuove regole per la gestione dello SDA
* CM1.dmn,CM2.dmn,AD5.dmn,P5.dmn: aggiornate le regole in coerenza con la nuova cardinalità del cupLotto
* ticket 59346 P7_2.dmn rimossa regola 113
</details>

<details>
<summary><h1>Note di rilascio del 06/08/2024 (Changelog-03 In Esercizio)</h1></summary>

**NOTA**
  
**la nota di rilascio potrà essere integrata successivamente**
    
### Modello Dati 
* modello-dati-npa.yaml: aggiunti i riferimenti alle nuove schede AOC nell'oggetto SchedaComunicaAppaltoType e SOC, COC nell'oggetto SchedaPostPubblicazioneType
  
### Schede 
* modello-dati-schede-ANN.yaml, modello-dati-schede-CM1.yaml: modificata la descrizione in coerenza con l'orchestratore
* modello-dati-schede-dati-comuni.yaml: 
	* reso facoltativo il campo dataSottoscrizione dell'oggetto DatiBaseModificaContrattualeType utilizzato nelle schede M2 e M2_40
	* aggiunti gli oggetti AggiudicazioneBaseSopraSogliaType e AggiudicazioneCompletaSopraSogliaType: reso offertePresentate facoltativo
	* modificati gli oggetti AggiudicazioneA1_29Type, AggiudicazioneA1_30Type, AggiudicazioneA1_32Type, AggiudicazioneA1_33Type, AggiudicazioneA1_34Type, AggiudicazioneA1_35Type, AggiudicazioneA1_36Type, AggiudicazioneA1_37Type: aggiornate le reference ai nuovi oggetti creati
	* modificato l'oggetto AggiudicazioneA1_31Type: reso offertePresentate facoltativo
	* aggiunto l'oggetto SettoreEnum 
	* aggiunto il campo obbligatorio contrattoDifesa agli oggetti AppaltoP7BaseType, AppaltoP7_2Type.
	* aggiunto il campo obbligatorio settore agli oggetti AppaltoP3BaseType, AppaltoP4BaseType, AppaltoP7BaseType, AppaltoP7_2Type, AppaltoISDABaseType, AppaltoP_14Type, AppaltoP_19Type, AppaltoAD1_28Type
	* aggiunto l'oggetto MotivoDerogaQlfEnum
	* aggiunto il campo facoltativo derogaQualificazione agli oggetti LottoBaseType, LottoP4BaseType, LottoP6BaseType, LottoP7BaseType, LottoP7_2BaseType, AggiudicazioneAD1_25Type, AggiudicazioneAD1_26Type, AggiudicazioneAD1_28Type
	* deprecato il campo strumentiSvolgimentoProcedura
	* rimosso il maximum sul campo offertaInAumento dell'oggetto OfferteType 
* modello-dati-schede-P7.3.yaml: aggiunti i campi obbligatori contrattoDifesa, settore all'oggetto AppaltoP7_3Type
* modello-dati-schede-AD3.yaml: 
	* aggiunti i campi obbligatori contrattoDifesa, settore all'oggetto AppaltoAD3Type
	* aggiunto il flag accordoQuadro nell'oggetto AppaltoAD3Type
* modello-dati-schede-P5.yaml: aggiunto il campo obbligatorio settore all'oggetto AppaltoP5Type
* modello-dati-schede-A3_6.yaml: 
	* aggiunto il campo obbligatorio settore all'oggetto AppaltoA3_6Type
	* aggiunto il flag accordoQuadro nell'oggetto AppaltoA3_6Type
* modello-dati-schede-AD5.yaml: aggiunto il campo obbligatorio settore all'oggetto AppaltoAD5Type
* modello-dati-schede-P3_4.yaml: 
	* aggiunto il campo facoltativo derogaQualificazione all'oggetto LottoP3_4Type
	* aggiunto il campo accordoQuadro nell'oggetto appalto.datiBaseStrumentiProcedura
* modello-dati-schede-P3_5.yaml: 
	* aggiunto il campo facoltativo derogaQualificazione all'oggetto LottoP3_5Type
	* aggiunto il campo accordoQuadro nell'oggetto appalto.datiBaseStrumentiProcedura
* modello-dati-schede-AOC.yaml, modello-dati-schede-SOC.yaml, modello-dati-schede-COC.yaml: aggiunte le nuove schede per il flusso degli Organi Costituzionali
* modello-dati-schede-ISDA2.yaml: 
	* modificata la reference della properties AppaltoSDAType.datiBase verso DatiBaseAppaltoType
	* modificata la reference della properties LottoSDAType.datiBase verso DatiBaseLottoType

### Tipologiche
* errori.json: aggiunti gli errori REG117, REG118, REG119, REG120, REG121, REG122, REG123, REG124, REG125, REG126, ERR113
* codiceScheda.json: 
	* aggiornate le descrizioni delle schede CM1, ANN
	* aggiunte le nuove schede per gli Organi Costituzionali AOC, SOC, COC
* settore.json: aggiunta per indicare il settore: ordinario/speciale
* motivoDerogaQlf.json: aggiunta per indicare il motivo della deroga al servizio di qualificazioneSA
  
## Orchestratore
* scheda M2: modificata la colonna flussoAppartenenza: aggiunti 30,61,62
* scheda NAG: Rimozione flussi 71 e 73, Inserimento dei flussi 711, 712, 713, 61, 62
* scheda CM1: 
	* modificata la colonna settore-regime con appalti>= 5k, modificata la colonna schedaDescrizione con "Scheda di comunicazione modifica dati della procedura per appalti sopra o pari a 5K euro"
	* modificata la colonna fase in "affidamento"
* scheda CM2: modificata la colonna fase in "affidamento"
* scheda ANN:
	* modificata la colonna fase in "affidamento"
	* modificata la colonna schedaDescrizione con "Annullamento affidamento"
* scheda M1: modificata la colonna schedaDescrizione con "Modifica contrattuale, direttiva generale e direttiva settoriale"
* scheda M2: modificata la colonna schedaDescrizione con "Modifica contrattuale sottosoglia, generale e settoriale"
* scheda A2_29: inserito nella colonna ‘flussoAppartenenza’ il flusso 72
* schede P1*: modificata la colonna schedaSuccessiva: aggiunte le A1.
* aggiunte le tre nuove schede per gli Organi Costituzionali e aggiunta la scheda SOC come scheda successiva alla S2.

### Regole
* SC1.dmn: aggiunta la regola REG117
* P1_10.dmn, P1_11.dmn, P1_12.dmn, P1_13.dmn, P1_14.dmn,P1_16.dmn,P1_17.dmn,P1_19.dmn,P1_20.dmn,P1_21.dmn,P2_10.dmn, P2_11.dmn, P2_12.dmn, P2_13.dmn, P2_14.dmn,P2_16.dmn,P2_17.dmn,P2_19.dmn,P2_20.dmn,P2_21.dmn,P3_4.dmn,P3_5.dmn,P4*.dmn,P6*.dmn,P7_1_1.dmn,P7_1_2.dmn,P7_1_3.dmn,P7_2.dmn,AD1_25.dmn,AD2_25.dmn,AD1_26.dmn,AD2_26.dmn,AD1_28.dmn,AD2_28.dmn: aggiunte le regole REG118, REG119, REG120, REG121, REG122
* AOC.dmn, SOC.dmn, COC.dmn: aggiunte le regole relative alle nuove schede per il flusso degli Organi Costituzionali

</details>

<details>
<summary><h1>Note di rilascio del 09/09/2024  (In Esercizio)</h1></summary>

## Modello Dati

### Tipologiche
* errori.json: Aggiunto errore REG112

### Regole
* ticket 55540: A1_32.dmn, A2_32.dmn, A1_35.dmn, A2_35.dmn: corretto errore di sintassi nella regola REG47
* ticket 56076: P3_3.dmn, P3_4.dmn: eliminate le REG37 e REG38 perché i campi non sono presenti nel modello dati
* ticket 56077: P6_2.dmn: eliminata la REG11 perché il campo non è presente nel modello dati
* ticket 55503: P1_10.dmn,P1_11.dmn,P1_12.dmn,P1_13.dmn,P1_14.dmn,P1_16.dmn,P1_17.dmn,P1_19.dmn,P1_20.dmn,P1_21.dmn,P1_23.dmn,P1_24.dmn,P2_10.dmn,P2_11.dmn,P2_12.dmn,P2_13.dmn,P2_14.dmn,P2_16.dmn,P2_17.dmn,P2_19.dmn,P2_20.dmn,P2_21.dmn,P2_23.dmn,P2_24.dmn,P3_1.dmn,P3_2.dmn,P3_3.dmn,P3_4.dmn,P3_5.dmn,P4_1.dmn,P4_2.dmn,P4_3.dmn,P4_4.dmn,P4_5.dmn,P4_6.dmn,P6_1.dmn,P6_2.dmn: corretto un errore di sintassi nella regola REG20
* ticket 54713: 
A1_29.dmn,A1_30.dmn,A1_31.dmn,A1_32.dmn,A1_33.dmn,A1_34.dmn,A1_35.dmn,A1_36.dmn,A1_37.dmn,A2_29.dmn,A2_30.dmn,A2_31.dmn,A2_32.dmn,A2_33.dmn,A2_34.dmn,A2_35.dmn,A2_36.dmn,A2_37.dmn,A3_1.dmn,A3_2.dmn,A3_3.dmn,A3_4.dmn,A3_5.dmn,A3_6.dmn,A4_1.dmn,A4_2.dmn,A4_3.dmn,A4_4.dmn,A4_5.dmn,A4_6.dmn,A7_1_1.dmn,A7_1_2.dmn,AD1_25.dmn,AD1_26.dmn,AD1_27.dmn,AD1_28.dmn,AD2_25.dmn,AD2_26.dmn,AD2_27.dmn,AD2_28.dmn,AD3.dmn, AD4.dmn, AD5.dmn: aggiunta la REG112 per verificare che le aggiudicazioni non siano vuote

### Orchestratore
* aggiunto il valore 713 nella colonna flussoAppartenenza
</details>

<details>
<summary><h1>Note di rilascio del 01/10/2024 (In Esercizio)</h1></summary>

## Modello Dati

### Tipologiche
* ticket 56624:
errori.json: Aggiunto errore REG68_1

### Regole
* ticket 56624:
  * AD1*.dmn, AD2*.dmn,A1_29.dmn,A1_30.dmn,A1_31.dmn,A1_32.dmn,A1_33.dmn,A1_34.dmn,A1_35.dmn,A2_29.dmn,A2_30.dmn,A2_31.dmn,A2_32.dmn,A2_33.dmn,A2_34.dmn,A2_35.dmn: corretta la sintassi della regola 68 e aggiunta la REG68_1
* ticket 55651:
  * P1_10.dmn,P1_11.dmn,P1_12.dmn,P1_13.dmn,P1_14.dmn,P2_10.dmn,P2_11.dmn,P2_12.dmn,P2_13.dmn,P2_14.dmn: corretta la sintassi della regola REG106 per considerare anche l'orario
  * P1_16.dmn,P1_17.dmn,P1_19.dmn,P1_20.dmn,P1_21.dmn,P1_23.dmn,P1_24.dmn,P2_16.dmn,P2_17.dmn,P2_19.dmn,P2_20.dmn,P2_21.dmn,P2_23.dmn,P2_24.dmn,P3_1.dmn,P3_2.dmn,P3_3.dmn,P3_4.dmn,P3_5.dmn,P4_1.dmn,P4_2.dmn,P4_3.dmn,P4_4.dmn,P4_5.dmn,P4_6.dmn: corretta la sintassi delle regole REG105 e REG106 per considerare anche l'orario
  * P6_1.dmn,P6_2.dmn: corretta la sintassi della regola REG105 per considerare anche l'orario
</details>

<details>
<summary><h1>Note di rilascio del 03/10/2024 (In Esercizio)</h1></summary>

## Modello Dati

### Regole
* ticket 55650, 59540, 59541, 59556:
  * P1_10.dmn,P1_11.dmn,P1_12.dmn,P1_13.dmn,P1_14.dmn,P1_16.dmn,P1_17.dmn,P1_19.dmn,P1_20.dmn,P1_21.dmn,P2_10.dmn,P2_11.dmn,P2_12.dmn,P2_13.dmn,P2_14.dmn,P2_16.dmn,P2_17.dmn,P2_19.dmn,P2_20.dmn,P2_21.dmn: corretta la sintassi della regola REG1

* ticket 59350:
  * P1_23.dmn,P1_24.dmn: eliminate le REG98 e REG99 inserite per errore nell'ultimo rilascio
</details>

<details>
<summary><h1>Note di rilascio del 13/11/2024 (In Esercizio)</h1></summary>

## Modello Dati
### Schede
* ticket 59340:
	* modello-dati-schede-dati-comuni.yaml: rimosso il maximum sul campo offertaInAumento dell'oggetto OfferteType

### Regole
* ticket 55651:
	* P7_1_1.dmn,P7_1_2.dmn,P7_1_3.dmn: corretta la sintassi della regola REG106 per considerare anche l'orario
	* P7_2.dmn,PL1_8.dmn,PL2_8.dmn: corretta la sintassi della regola REG105 per considerare anche l'orario
	* P1_18.dmn, P2_18.dmn, PL1_7.dmn, PL1_9.dmn, PL2_7.dmn, PL2_9.dmn: corretta la sintassi delle regole REG105 e REG106 per considerare anche l'orario
* ticket 60341:
 	* P7_1_1.dmn,P7_1_2.dmn,P7_1_3.dmn,P7_2.dmn: inserito Output name "Errore"
* ticket 55775:
  * M1.dmn, M2.dmn: corretta la sintassi delle regole REG54, REG55, REG56, REG61, REG62, REG63
  * M1_40.dmn, M2_40.dmn: corretta la sintassi delle regole REG54, REG55, REG56, REG61, REG62
* ticket 60869:
	* AD4.dmn: corretta la sintassi della regola REG53 per uniformarla alle altre AD*
* ticket 59340:
	* A1_29.dmn,A1_30.dmn,A1_33.dmn,A1_34.dmn, A2_29.dmn, A2_30.dmn,A2_33.dmn,A2_34.dmn, A3*.dmn, A4*.dmn: modificata la REG51 perché sia accettato solo un valore non nullo tra offertePresentate.offertaEconomica e offertePresentate.offertaInAumento 

### Orchestratore
* ticket 59196:
	* corretto il riferimento alla scheda RSU1 per la scheda IR1

### Tipologiche
* ticket 57847:
	* errori.json: modificato l'errore REG61
* tipoPrefettura.json:
  * corretta la sintassi del file
  
### Segnalazioni
* ticket 61371:
  * fix estrazione dati REG68_1
</details>
  
<details>
<summary><h1>Note di rilascio del 22/11/2024 (In Esercizio)</h1></summary>

## Modello Dati
  
### Segnalazioni
  * AD1*.dmn, AD2*.dmn,A1_29.dmn,A1_30.dmn,A1_31.dmn,A1_32.dmn,A1_33.dmn,A1_34.dmn,A1_35.dmn,A2_29.dmn,A2_30.dmn,A2_31.dmn,A2_32.dmn,A2_33.dmn,A2_34.dmn,A2_35.dmn: eliminata la REG68_1
</details>

<details>
<summary><h1>Note di rilascio del 28/11/2024 (In Esercizio)</h1></summary>

## Modello Dati
  
### Segnalazioni
  * ticket 62742:
  	* P1_10.dmn, P1_11.dmn,P1_12.dmn,P1_13.dmn,P1_14.dmn, P1_16.dmn,P1_17.dmn,P1_19.dmn,P1_20.dmn,P1_21.dmn,P2_10.dmn, P2_11.dmn,P2_12.dmn,P2_13.dmn,P2_14.dmn, P2_16.dmn,P2_17.dmn,P2_19.dmn,P2_20.dmn,P2_21.dmn,P3*.dmn, P4*.dmn, P6*.dmn,P7_1_1.dmn,P7_1_2.dmn,P7_1_3.dmn,P7_2.dmn: corretta la sintassi delle regole REG120, REG121, REG122
  * segnalazione interna:
    * AOC.dmn, SOC.dmn: corrette le reg REG115, REG116
</details>

<details>
<summary><h1>Note di rilascio del 29/11/2024 (In Esercizio)</h1></summary>

## Modello Dati
  
### Regole
  * ticket 60143:
  	* P1_10.dmn, P1_11.dmn,P1_12.dmn,P1_13.dmn,P1_14.dmn, P1_16.dmn,P1_17.dmn,P1_19.dmn,P1_20.dmn,P1_21.dmn,P2_10.dmn, P2_11.dmn,P2_12.dmn,P2_13.dmn,P2_14.dmn, P2_16.dmn,P2_17.dmn,P2_19.dmn,P2_20.dmn,P2_21.dmn,P3*.dmn, P4*.dmn, P6*.dmn: eliminata la REG29
   * ticket 59349:
   	* P1_16.dmn,P1_17.dmn, P1_18.dmn, P2_16.dmn, P2_17.dmn, P2_18.dmn, P3_4.dmn, P3_5.dmn, P6_1.dmn, P6_2.dmn: modificata la REG67

### Tipologiche
* ticket 57597:
	* errori.json: inserito nuovo messaggio di errore ERR124
* ticket 60734:
	* errori.json: inseriti nuovi messaggi di errore ERR125, ERR126
* ticket 59349:
	* errori.json: modificato l'errore REG67
</details>

<details>
<summary><h1>Note di rilascio del 10/12/2024 (Changelog-04 SDK 1.12)</h1></summary>

**NOTA**
* Pubblicazione contenuti su GitHub: 10/12/2024 (completato come da pianificazione)
* Rilascio in Qualificazione: 17/01/2025 (completato, escluso sdk 1.12)
* Rilascio in Esercizio: 17/02/2025 (completato, escluso sdk1.12)
* Rilascio in Qualificazione sdk1.12: 18/02/2025 (completato)
* Rilascio in Esercizio sdk1.12: 27/03/2025 (completato)
  
**la nota di rilascio potrà essere integrata successivamente**
    
### Modello Dati 
* modello-dati-npa.yaml:
  * aggiunta nuova scheda S2R
  
### Schede 
* modello-dati-schede-A7.1.2.yaml:
	* oggetto AggiudicazioneA7Type: deprecati i campi: acquisizioneCup, afferenteInvestimentiPNRR, cupLotto, paritaDiGenereGenerazionale, partecipanti, finanziamenti, datiBaseAccessibilita
	* oggetto AggiudicazioneA7Type: aggiunti i campi: valore soglia anomalia, offerte Presentate, numero offerte ammesse, esitoProceduraAnnullata, datiBaseRisultatoProcedura, datiBaseSottomissioniRicevute
* modello-dati-schede-dati-comuni.yaml: 
	* oggetto AggiudicazioneA7Type: deprecati i campi: acquisizioneCup, afferenteInvestimentiPNRR, cupLotto, paritaDiGenereGenerazionale, partecipanti, finanziamenti, datiBaseAccessibilita
	* oggetto AggiudicazioneA7Type: aggiunti i campi: valore soglia anomalia, offerte Presentate, numero offerte ammesse, esitoProceduraAnnullata, datiBaseRisultatoProcedura, datiBaseSottomissioniRicevute
 	* aggiunto l'oggetto MotivoRichiestaRettificaEnum
* modello-dati-schede-S2R.yaml:
	* nuova scheda di rettifica della scheda S2

### Tipologiche
* errori.json:
	* aggiornata la descrizione della REG100 e della REG18
 	* aggiunti gli errori ERR128, ERR129, ERR130, ERR131, REG19, REG20_1
* motivoRichiestaRettifica.json: nuova tipologica per la scheda S2R
* giustificazioniAggiudicazioneDiretta.json: aggiornata alla versione ted sdk 1.12
	* modificate le label su below-thres-sme, int-oper, tra-ser
 	* aggiunte occorrenze char-imp, exc-circ-rail, sim-infra
  	* rimossa occorrenza rail
* tipoProcedura.json: aggiornata alla versione ted sdk 1.12
	* modificate le label su comp-tend
 	* aggiunta occorrenzea exp-int-rail
* codiceScheda.json: 
  * aggiunta la nuova scheda S2R.

## Orchestratore
* Nella riga relativa alla scheda SC1, nella colonna ‘scheda successiva’, eliminata la scheda SA1.
* Modificata la riga della scheda S2: aggiunta la S2R come possibile scheda successiva
* Aggiunte le informazioni sulla nuova scheda S2R
  
### Regole
* AD3.dmn, AD*_25.dmn, AD*_26.dmn, AD*_27.dmn: 
	* aggiornata la REG100 per consentire più partecipanti in caso di accordo quadro.
* A7.1.1.dmn, A7.1.2.dmn: 
	* aggiunte le regole REG47, REG50, REG51, REG52
* S2R.dmn: aggiunte regole per la nuova scheda S2R
* P1_10.dmn,P1_11.dmn,P1_12.dmn,P1_13.dmn,P1_14.dmn,P1_16.dmn,P1_17.dmn,P1_19.dmn,P1_20.dmn,P1_21.dmn,P1_23.dmn,P1_24.dmn,P2_10.dmn,P2_11.dmn,P2_12.dmn,P2_13.dmn,P2_14.dmn,P2_16.dmn,P2_17.dmn,P2_19.dmn,P2_20.dmn,P2_21.dmn,P2_23.dmn,P2_24.dmn,P3_1.dmn,P3_2.dmn,P3_3.dmn,P3_4.dmn,P3_5.dmn,P4_1.dmn,P4_2.dmn,P4_3.dmn,P4_4.dmn,P4_5.dmn,P4_6.dmn,P6_1.dmn,P6_2.dmn:
	* aggiornata la REG18
 	* aggiunte le REG19 e REG20_1
* P1_14.dmn: eliminate le REG6_1 e REG6_2 perché il campo tipoProcedura (bt-105) non è più consentito dal TED nella versione sdk1.12
* P1_19.dmn: eliminate le REG6_1, REG6_2, REG95 perché il campo tipoProcedura (bt-105) non è più consentito dal TED nella versione sdk1.12
* A1_32.dmn, A1_35.dmn: eliminata la REG68 perché il campo tipoProcedura (bt-105) non è più consentito dal TED nella versione sdk1.12

## Documentazione
* Nella sezione Standard adottati del file README.md è stata aggiornata la versione sdk dell'eForms da adottare (1.12).
</details>

<details>
<summary><h1>Note di rilascio del 23/12/2024 (In Esercizio)</h1></summary>

### Tipologiche
* ticket 62834:
	* errori.json: inserito nuovo messaggio di errore ERR127
</details>

<details>
<summary><h1>Note di rilascio del 15/01/2025 (In Esercizio)</h1></summary>

### Orchestratore  
* Modificata la colonna V "nuovoStatoAppalto": 
  * schede ISDA1, ISDA2: impostato il valore PUBB

### Regole
* AD1_28.dmn: 
	* modificato valore dell'attributo id del tag ```<decision>```
  * modificato valore dell'attributo dmnElementRef del tag ```<dmndi:DMNShape>```.
</details>

<details>
<summary><h1>Note di rilascio del 21/01/2025 (In Esercizio)</h1></summary>

### Orchestratore
* Aggiornato il file schema-cronologia-schede.xlsx

### Schede
* uniformate le descrizioni delle schede in base a quanto previsto da orchestratore;
</details>

<details>
<summary><h1>Note di rilascio del 23/01/2025 (In Esercizio)</h1></summary>

### Regole
* ticket 62440, 62813:
  * modificata la REG15, rimossa la REG16:
    * P1_10.dmn,P1_11.dmn,P1_12.dmn,P1_13.dmn,P1_14.dmn,P1_16.dmn,P1_17.dmn,P1_19.dmn,P1_20.dmn,P1_21.dmn,P2_10.dmn,P2_11.dmn,P2_12.dmn,P2_13.dmn,P2_14.dmn,P2_16.dmn,P2_17.dmn,P2_19.dmn,P2_20.dmn,P2_21.dmn,P6_2.dmn;
  
  * rimossa la REG16:
    * P4_1.dmn,P4_2.dmn,P4_3.dmn,P4_4.dmn,P4_5.dmn,P4_6.dmn,P6_1.dmn;

  * aggiunta la REG14 e REG15:
    * P7_1_1.dmn,P7_1_2.dmn,P7_1_3.dmn,P7_2.dmn;

  * AD3.dmn:
    * aggiunta la REG31 e REG31_1, REG34_1, REG35_1, REG36_1; rimosse le REG34, REG35 e REG36;

### Orchestratore
* ticket 65026:
  * Aggiornato il file schema-cronologia-schede.xlsx

### Tipologiche
* errori.json:
  * modificato messaggio di errore REG15
  * inserito nuovo messaggio di errore REG31, REG31_1, REG34_1, REG35_1, REG36_1;
</details>

<details>
<summary><h1>Note di rilascio del 29/01/2025 (In Esercizio)</h1></summary>

### Orchestratore
* ticket 65796:
  * Modificata la colonna Y "codiciSchedeCorrelate": 
	  * scheda RI1: aggiunto il valore SQ1
</details>

<details>
<summary><h1>Note di rilascio del 20/02/2025 (In Esercizio)</h1></summary>

## Modello Dati
### Schede
* ticket 62734, 67380, 66167:
	* rimossa obbligatorietà del campo appalto all'interno di anacForm per le schede A1_32, A2_32, A2_35, A3_1, A3_2, A4_1, A4_2, A4_3, A4_4, A4_5, A4_6;
</details>

<details>
<summary><h1>Note di rilascio del 03/03/2025 (In Esercizio)</h1></summary>

### Regole
* ticket 60876, 67879 e 68466:
  * modificata la REG4_1, rimossa la REG4_2, corretta sintassi delle REG18, REG19, REG20_1, REG101;
</details>

<details>
<summary><h1>Note di rilascio del 10/03/2025 (In Esercizio)</h1></summary>

### Regole
* ticket 69407:
  * eliminata la REG 4_1 da ripristinare in data 16/05/2025 su Indicazione specifica nella call del 10/03/2025
  * sulle seguenti schede:
  * P1_10, P1_11, P1_12, P1_13, P1_14, P1_16, P1_17, P1_19, P1_20, P1_21, P2_10, P2_11, P2_12, P2_13, P2_14, P2_16, P2_17, P2_19, P2_20, P2_21, P7_1_1, P7_1_2, P7_1_3, P7_2
</details>

<details>
<summary><h1>Note di rilascio del 17/03/2025 (In Esercizio)</h1></summary>

### Tipologiche
* errori.json:
  * modificato messaggio di errore ERR117, ERR118;
  * aggiunti messaggi di errore ERR119_1, SEC16;

### Schede
* modello-dati-schede-S0.yaml (ticket 68069, 68308, 68309, 68310, 68311, 67614, 68829, 68946, 69212):
	* aggiunta descrizione sulle tipologie di operazioni consentite per la scheda S0;
</details>

<details>
<summary><h1>Note di rilascio del 27/03/2025 (In Esercizio)</h1></summary>

### Regole
* ticket 60876, 67879 e 68466:
  * aggiunte le REG21, REG22, REG23, REG24, REG27, REG28 sulle seguenti schede: A3_6, AD1_25, AD1_26, AD1_28, AD2_25, AD2_26, AD2_28, AD3, AD4
* ticket 70939:
  * eliminate le REG37, REG38 dalla scheda: P3_1
</details>

<details>
<summary><h1>Note di rilascio del 07/04/2025 (In Esercizio)</h1></summary>

### Regole
* ticket 73104:
  * rimosse le REG21, REG22, REG23, REG24, REG27, REG28 sulle seguenti schede: A3_6, AD1_25, AD1_26, AD1_28, AD2_25, AD2_26, AD2_28, AD3, AD4
</details>

<details>
<summary><h1>Note di rilascio del 09/04/2025 (Changelog-05)</h1></summary>

**NOTA**
* Pubblicazione contenuti su GitHub: 11/04/2025
* Rilascio in Qualificazione: 14/04/2025
* Rilascio in Qualificazione: 18/04/2025 (campo strumentiElettroniciSpecifici, REG5)
* Rilascio in Esercizio: Come da Roadmap
* Pubblicazione contenuti su GitHub: 15/04/2025 (schede AVR, TVR)
* Rilascio in Qualificazione: 16/05/2025 (schede AVR, TVR)
* Rilascio in Esercizio: Come da Roadmap (schede AVR, TVR)

  **la nota di rilascio potrà essere integrata successivamente**
    
## Modello Dati 
* modello-dati-npa.yaml:
  * aggiunte nuove schede ID, AVR, TVR
* modello-dati-schede-dati-comuni.yaml: 
  * aggiunto l'oggetto strumentiElettroniciSpecifici per le schede ISDA1, ISDA2, P1_18, P1_20, P1_21, P1_23, P1_24, P2_12, P2_13, P2_14, P2_18, P2_20, P2_21, P2_23, P2_24, P6_1, P6_2, P4_6, AD2_25, AD2_26, AD2_27, AD2_28, AD1_25, AD1_26, AD1_28, P1_12, P1_13, AD1_27, P1_14
  * aggiunto il campo idSchedaAvr per le schede AD1*, AD2*, AD3, AD5, P7_2
* modello-dati-schede-AD3.yaml: 
  * aggiunto l'oggetto strumentiElettroniciSpecifici
* modello-dati-schede-AD4.yaml: 
  * aggiunto l'oggetto strumentiElettroniciSpecifici
* modello-dati-schede-P3.4.yaml, modello-dati-schede-P3.5.yaml: 
  * deprecato il campo strumentiElettroniciSpecifici

### Schede
* modello-dati-schede-dati-comuni.yaml:
  * modificati gli oggetti ModificaContrattualeType e ModificaContrattuale_40Type aggiungendo l'attributo format: url per urlDocumentazione

## Orchestratore  
* Aggiunte le informazioni sulle nuove schede ID, AVR, TVR
* Per tutte le schede di indizione, post-pubblicazione, esecuzione (no conclusione) aggiunta la scheda ID come schedaSuccessiva
* Modificata la colonna J "pubblicazioneTED": 
  * scheda P4_1: impostata pubblicazioneTED a SI
* Modificata la colonna R "schedaSuccessiva": 
  * scheda S4: impostato elenco di schede successive M1,M1_40,M2,M2_40,SA1,RSU1,SO1,AC1,IR1,CO1,ES1,CL1,S4,S3,SC1
  * schede AD1*, AD2*, AD3, AD4, AD5: aggiunta la scheda S4
  * schede P5: impostato il valore CM1, ANN
  * schede CO2: impostato il valore STATO_FINALE
  * scheda P1_15_2: aggiunte le schede S1,S2
  * schede PL1_1, PL1_2, PL1_3, PL1_4, PL1_5, PL1_6, PL1_7, PL1_8, PL1_9, PL2_1, PL2_2, PL2_3, PL2_7, PL2_8, PL2_9: aggiunta scheda AVR
* Modificata la colonna S "flussoAppartenenza": 
  * scheda M2: aggiunto il valore 31, 33, 34, 225
  * schede M2, M2_40: aggiunti i valori 40, 711, 712, 713
  * schede M2_40: aggiunti i valori 41, 42, 43, 44, 45, 46
  * schede P7_2, AD1_25, AD1_26, AD1_27, AD1_28, AD2_25, AD2_26, AD2_27, AD2_28, AD3, AD5, CO2, CM2, ANN: aggiunto il valore 300

### Tipologiche
* tipoIncarico.json:
  * rimossa la voce con codice "3"
* modalitaPagamento.json:
  * aggiunta la voce con codice "3": "Somme in denaro e trasferimento in proprietà di beni immobili"
* causaInterruzioneAnticipata.json:
  * aggiunta la voce con codice "9": "Annullata in autotutela per errore amministrativo"
* aggiunta nuova tipologica motivazioneMancatoAffidamento.json
* deprecata la tipologica esitoProceduraNag; da utilizzarsi esitoProceduraAnnullata
* errori.json:
  * aggiunti errori ERR132, ERR133
  * aggiunte regole REG127, REG128, REG129, REG130
  * modificata la descrizione della regola REG5
* codiceScheda.json:
  * aggiunta codice scheda ID, AVR, TVR
  * aggiunte regole REG127, REG128, REG129, REG130
* statoPiano.json:
  * aggiunta voce TERM

### Regole
* modificata REG5: impostato importo di soglia a 1.000.000, per le schede P1_10, P1_11, P1_16, P1_17, P1_19, P2_10, P2_11, P2_16, P2_17, P2_19
* aggiunta REG5 alle seguenti schede: P4_1, P4_2, P4_3, P4_4, P4_5, P7_1_1, P7_1_2, P7_1_3, P7_2, P1_15_2, AD1_25, AD1_26
* eliminata la REG5 per le schede P3_4, P3_5
* AVR.dmn, TVR.dmn: aggiunte le regole relative alle nuove schede AVR, TVR
</details>

<details>
<summary><h1>Note di rilascio del 18/04/2025 (In Esercizio)</h1></summary>

### Regole
* ticket 74116:
  * aggiunte le REG21, REG22, REG23, REG24, REG27, REG28 sulle seguenti schede: A3_6, AD1_25, AD1_26, AD1_28, AD2_25, AD2_26, AD2_28, AD3, AD4
</details>

<details>
<summary><h1>Note di rilascio del 29/04/2025 (In Esercizio)</h1></summary>

## Modello Dati

### Tipologiche
* ticket 76046:
  * errori.json: corretta descrizione errore FVX48
  * tipoDocumento.json: corretta descrizione tipologica 00034
</details>

<details>
<summary><h1>Note di rilascio del 08/05/2025 (In Esercizio)</h1></summary>

### Orchestratore
* ticket 75362:
  * scheda A2_31: aggiunti i flussi 61, 62
  * schede A2_32, A2_35: aggiunto il flusso 61
  * schede A2_29, A2_30, A2_33, A2_34: aggiunto il flusso 62
</details>

<details>
<summary><h1>Note di rilascio del 06/06/2025 (In Esercizio)</h1></summary>

### Tipologiche
* ticket 77555:
  * errori.json: modificata descrizione regola REG5
* tipoDocumento.json: corretta descrizione tipologica 00071

### Regole
* rimossa REG52 dalle schede A1_29, A1_30, A1_31, A1_32, A1_33, A1_34, A1_36, A1_37;
* modificata la REG51 per le schede A1_29, A1_30, A1_33, A1_34;
</details>

<details>
<summary><h1>Note di rilascio del 04/07/2025 (Changelog-06)</h1></summary>

**NOTA**
* Pubblicazione contenuti su GitHub: 04/07/2025
* Rilascio in Qualificazione: Come da Roadmap
* Rilascio in Esercizio: Come da Roadmap
* Rilascio in Qualificazione: Come da Roadmap (nuove schede beni infungbili, ABI, CBI)
* Rilascio in Esercizio: Come da Roadmap (nuove schede beni infungbili, ABI, CBI)
* Rilascio in Qualificazione: 09/09/2025 (per la scheda ID modificata la descrizione del campo ribassoAggiudicazione all'interno dell'oggetto comunicazioneRibassoAggiudicazione, e modificato il type del campo da integer a double)

  **la nota di rilascio potrà essere integrata successivamente**
    
## Modello Dati 
* modello-dati-npa.yaml:
  * aggiunte nuove schede ABI, CBI relative al nuovo flusso dei beni infungibili

### Schede
* modello-dati-schede-dati-comuni.yaml: 
	* aggiunte le sezioni quadro economico standard e concessioni in AggiudicazioneAD1_27Type
	* aggiunto l'oggetto CcnlEnum
	* modificato il campo ccnl da string a tipologica, aggiunto il riferimento al nuovo oggetto CcnlEnum
	* aggiunto l'oggetto MotivoVariazioneCUPEnum
	* aggiunto l'oggetto MotivoCorrezioneEnum
 	* aggiunto il campo docFAP in tutti gli oggetti in cui è già presente il campo strumentiElettroniciSpecifici

* modello-dati-schede-P7.1.1.yaml,modello-dati-schede-P7.1.2.yaml,modello-dati-schede-P7.1.3.yaml: aggiunto il campo facoltativo espd

* modello-dati-schede-A3.6.yaml,modello-dati-schede-AD3.yaml,modello-dati-schede-AD4.yaml,modello-dati-schede-P3.1.yaml,modello-dati-schede-P3.2.yaml,modello-dati-schede-P3.3.yaml: modificato il campo ccnl da string a tipologica, aggiunto il riferimento al nuovo oggetto CcnlEnum

* modello-dati-schede-ID.yaml: 
	* aggiunto l'oggetto comunicazioneCUP
	* aggiunto il campo docFAP
	* aggiunto l'oggetto comunicazioneRibassoAggiudicazione

* modello-dati-schede-P4.1.yaml,modello-dati-schede-P4.2.yaml,modello-dati-schede-P4.3.yaml,modello-dati-schede-P4.4.yaml,modello-dati-schede-P4.5.yaml,modello-dati-schede-AD3.yaml,modello-dati-schede-AD4.yaml: 
	* aggiunto il campo docFAP negli oggetti in cui è già presente il campo strumentiElettroniciSpecifici
* modello-dati-schede.ABI.yaml, modello-dati-schede-CBI.yaml: schede relative al nuovo flusso dei beni infungibili

## Orchestratore  
* modificata la scheda successiva di PL1_8: corretta P1_15 con P1_15_2
* modificato il flusso di appartenenza delle schede CO1, ID, S1, S2, S3, SC1: escluso il flusso 5
* modificato l'elenco delle schede successive della CO1: prevista anche la SC1
* modificata la colonna includeEspd delle schede P7_1_*: aggiunto SI,NO 
* modificato l'elenco delle schede successive della SA1: aggiunte le schede SQ1 e RI1
* modificato il flusso di appartenenza delle schede: S1, S2, S3, SC1, CO1, S2R: escluso il flusso 60
* Aggiunte le righe con le informazioni relative alle nuove schede relative ai beni infungibili ABI E CBI
* eliminata la S3 come scheda successiva alle schede S2, S2R, ID
* modificato il flusso di appartenenza della scheda M2: aggiunto il flusso 72
* aggiunte le colonne schedaAnnullabile e servizioPostAnnullamento
* modificato l'elenco delle schede successive della S3: rimosse le schede A1_29,A1_30,A1_31,A1_32,A1_33,A1_34,A1_35,A1_36,A1_37,A2_29,A2_30,A2_31,A2_32,A2_33,A2_34,A2_35,A2_36,A2_37,A3_1,A3_2,A3_3,A3_4,A3_5, A4_1,A4_2,A4_3,A4_4,A4_5,A4_6,A7_1_1,A7_1_2

### Tipologiche
* ruoloOE.json: eliminate alcune voci, aggiunte altre.
* condizioniNegoziata.json: eliminate voci chiuse prima del 2024
* Creata la nuova tipologica ccnl.json
* Creata la nuova tipologica motivoVariazioneCUP
* Creata la nuova tipologica motivoCorrezione
* Creata la nuova tipologica motivoAnnullamentoComunicazione
* Aggiornate le tipologiche esitoOperazione, tipoOperazione, statoScheda, motivoDerogaQlf
* errori.json: 
  * aggiunti gli errori ERR126_1, ERR134, ERR135, ERR136, ERR137, ERR138, ERR139, ERR140, ERR141, ERR142, ERR143, ERR144, ERR145, ERR146, ERR147, ERR148, ERR149, ERR150
  * aggiunto l'errore REG5_1, REG131
* codiceScheda.json: aggiunte nuove schede ABI, CBI

### Regole
* AD1_27.dmn, AD2_27.dmn: aggiunte le regole sui quadri economici standard e concessioni: REG31, REG31_1, REG34_1, REG35_1, REG36_1
* AD*.dmn: modificata la sintassi delle regole REG52 e REG53.
* ID.dmn: aggiornate le regole in base alla nuova struttura della scheda.
* AD1_25.dmn,AD1_26.dmn,AD1_28.dmn,P1_10.dmn,P1_11.dmn,P1_12.dmn,P1_13.dmn,P1_14.dmn,P1_15_2.dmn,P1_16.dmn,P1_17.dmn,P1_19.dmn,P2_10.dmn,P2_11.dmn,P2_16.dmn,P2_17.dmn,P2_19.dmn,P4_1.dmn,P4_2.dmn,P4_3.dmn,P4_4.dmn,P4_5.dmn,P7_1_1.dmn,P7_1_2.dmn,P7_1_3.dmn,P7_2.dmn:
aggiunta regola REG5_1
* CO2.dmn, COC.dmn,CS1.dmn,IR1.dmn,RI1.dmn,RSU1.dmn,S1.dmn,S2.dmn,S2R.dmn,SO1.dmn,SQ1.dmn: aggiornata la annotation con il riferimento alla REG0
* ABI.dmn, CBI.dmn: regole relative al nuovo flusso dei beni infungibili
</details>

<details>
<summary><h1>Note di rilascio del 24/09/2025 (In Esercizio)</h1></summary>

### Regole
* ticket 85898, 85924:
  * rimossa la REG95:
    * P4_1.dmn,P4_2.dmn,P4_3.dmn,P4_4.dmn,P4_5.dmn,P4_6.dmn;
</details>

<details>
<summary><h1>Note di rilascio del 07/01/2026 (In Esercizio)</h1></summary>

### Orchestratore
* ticket 93808:
  * modificato l'elenco delle schede successive della S4: aggiunta la scheda CO2
</details>

<details>
<summary><h1>Note di rilascio del 09/01/2026 (Changelog-07)</h1></summary>

**NOTA**
* Pubblicazione contenuti su GitHub: 09/01/2026
* Rilascio in Qualificazione: Come da Roadmap
* Rilascio in Esercizio: Come da Roadmap

  **la nota di rilascio potrà essere integrata successivamente**
    
## Modello Dati 
* modello-dati-npa.yaml:
	* aggiunta delle nuove schede SE e C7_3 per la gestione dell'elenco fornitori
 	* aggiunta della nuova scheda CM3 per la modifica dei dati della procedura negoziata senza bando
  	* aggiunta della nuova scheda S1_2 per la comunicazione dell'elenco degli invitati
  	* aggiunta della nuova scheda P8 per la gestione delle procedure negoziate senza bando o adesioni ad AQ soprasoglia

### Schede
* modello-dati-schede-ABI.yaml:
	* modificata la descrizione della scheda.	
	* aggiunto il campo facoltativo idPianificazione.
* modello-dati-schede-ISDA2.yaml:
	* reso facoltativo il campo datiBaseDurata.dataInizio
* modello-dati-schede-PL2.7.yaml,modello-dati-schede-P2.11.yaml:
	* aggiunto l'oggetto datiBaseDurata
* modello-dati-schede-P2.19.yaml:
	* aggiunto l'oggetto datiBaseDurata
	* modificata la descrizione della scheda
* modello-dati-schede-P3.1.yaml: 
	* inserito in anacForm il campo facoltativo espd
* modello-dati-schede-P3.2.yaml,modello-dati-schede-P3.3.yaml,modello-dati-schede-P3.4.yaml,modello-dati-schede-P3.5.yaml:
	* reso facoltativo il campo espd
 	* modificata la descrizione della scheda, aggiunto il riferimento alla delibera anac n. 584/2023 
* modello-dati-schede-P5.yaml:
	* modificata la descrizione della scheda, aggiunto il riferimento alla delibera anac n. 584/2023 
* modello-dati-schede-dati-comuni.yaml, :
	* rinominato il campo oraScadenzaPresentazioneOfferte in scadenzaPresentazioneOfferte
 	* aggiunto l'oggetto MotivoCorrezioneUrlEnum per la nuova tipologica definita per gestire la correzione della url nella scheda ID
  	* aggiunto l'oggetto OperazioneElencoEnum per la nuova tipologica definita la gestione elenco fornitori
  	* aggiunto l'oggetto DatiBaseProceduraAD2Type per inserimento del nuovo campo cigCollegato
  	* aggiunto l'oggetto TipoSchedaEnum per la gestione delle procedure negoziate senza bando o adesioni ad AQ soprasoglia
* modello-dati-schede-ID.yaml:
	* aggiunta la sezione comunicazioneUrl per comunicare la correzione della url 
	* aggiunto l'idPartecipante all'oggetto ComunicazioneRibassoAggiudicazioneType
* modello-dati-schede-SE.yaml:
	* nuova scheda definita per la gestione elenco fornitori
* modello-dati-schede-C7_3.yaml:
	* nuova scheda definita per la chiusura elenco fornitori
* modello-dati-schede-CM3.yaml: nuova scheda definita per la modifica dei dati della procedura negoziata senza bando
* modello-dati-schede-S1_2.yaml: nuova scheda definita per la comunicazione dell'elenco degli invitati nelle procedure a due fasi
* modello-dati-schede-S2.yaml,modello-dati-schede-S2R.yaml: 
	* deprecata la sezione invitati e i campi dataInvito e scadenzaPresentazioneOfferta
	* modificata la descrizione della scheda
* modello-dati-schede-RSU1.yaml:
	* revisione della scheda 
* modello-dati-schede-AD2.25.yaml, modello-dati-schede-AD2.26.yaml,modello-dati-schede-AD2.27.yaml,modello-dati-schede-AD2.28.yaml: modificato il riferimento dell'oggetto DatiBaseProceduraADType verso il nuovo oggetto DatiBaseProceduraAD2Type
* modello-dati-schede-P8.yaml: 
	* nuova scheda per la gestione delle procedure negoziate senza bando o adesioni ad AQ soprasoglia

## Orchestratore  
* modificate le righe di ABI e CBI, colonna Settore-regime.
* modificata la riga di ABI:
	* colonna pubblicazioneNazionale: inserito il valore SI
	* colonna schedaSuccessiva: escluse le schede ANN e CM1
* modificate le righe delle schede P3*, colonna includeESPD: inserito il valore SI, NO.
* modificate le righe delle schede P3* e P5, colonna schedaNormativa: aggiunto il riferimento alla delibera anac n. 584/2023
* modificata la riga della scheda AC1, colonna schedaSuccessiva: aggiunta la scheda CL1
* modificata la riga della scheda P2_19, colonna schedaDescrizione
* modificata la riga della scheda P7_3, colonna schedaSuccessiva: aggiunte le schede C7_3 e SE
* aggiunte le righe relative alle nuove schede SE e C7_3 per la gestione dell'elenco fornitori
* modificata la riga della scheda P7_2, colonna schedaSuccessiva: aggiunte le schede ANN e CM3
* modificata la riga della scheda ANN:
	* colonna flussoAppartenenza: aggiunti i flussi 72,800
	* colonna schedaAnnullabile: SI
* modificata la riga della scheda CM1, colonna flussoAppartenenza: aggiunto il flusso 800
* modificata la riga della scheda ID, colonna schedaSuccessiva: aggiunta la scheda CM3
* aggiunta la riga relativa alla nuova scheda CM3 per la modifica delle procedure negoziate senza bando che non prevedono pubblicazione
* aggiunta la riga relativa alla nuova scheda S1_2 per la comunicazione dell'elenco degli invitati nelle procedure a due fasi
* modificata la riga della scheda S2:
	* colonna schedaDescrizione: aggiornata la descrizione
	* colonna flussoAppartenenza: escluso il flusso 40
* modificata la riga della scheda S1:
	* colonna schedaSuccessiva: aggiunta la scheda S1_2 ed eliminata la S2
 	* colonna schedaSuccessiva: aggiunte le schede A1* per comunicare gara deserta o non aggiudicata
* modificate le righe delle schede M2 e M2_40, colonna flussoAppartenenza: aggiunti i flussi 36,217,228
* aggiunta la riga relativa alla nuova scheda P8 per le procedure negoziate senza bando o adesione ad AQ soprasoglia
* modificate le righe delle schede A1_29 e M1, colonna flussoAppartenenza: aggiunto il flusso 800
  
### Tipologiche
* errori.json:
	* aggiunti gli errori REG132,REG133,REG134,REG135,REG136,REG137,REG138,REG139,REG140,REG141,REG142,REG143,REG144,REG145,ERR153,ERR154,ERR155,ERR156,ERR157,ERR158,ERR159
 	* modificata la descrizione dell'errore REG81
  	* rinominato il campo oraScadenzaPresentazioneOfferte in scadenzaPresentazioneOfferte nei messaggi
* motivoEsclusioneTracciabilita.json: rimossa perché non utilizzata
* fattispecieTracciabilita.json: chiuse le voci con codice 19 e 24 e inserita una nuova voce
* motivoEsclusioneConcessione.json: chiusa la voce con codice 20 e inserita una nuova voce
* motivoEsclusioneOrdinarioSpeciale.json: chiusa la voce con codice 65 e inserita una nuova voce
* motivoCorrezioneUrl.json: nuova tipologica definita per gestire la correzione della url nella scheda ID
* operazioneElenco.json: nuova tipologica definita per gestire le operazioni sugli elenchi fornitori
* codiceScheda.json: aggiunta delle nuove schede: 
	* SE e C7_3 per la gestione dell'elenco fornitori
	* CM3 per la modifica dei dati della procedura negoziata senza bando
	* S1_2 per la comunicazione dell'elenco degli invitati nelle procedure a due fasi
	* P8 per la gestione delle procedure negoziate senza bando o adesioni ad AQ soprasoglia
* ruoloOE.json: aggiunta della nuova voce "Progettista incaricato"
* tipoScheda.json: nuova tipologica per la gestione delle procedure negoziate senza bando o adesioni ad AQ soprasoglia
* codIstat.json: aggiornate le voci della tipologica per l'adeguamento alla versione ISTAT
  
### Regole
* ABI.dmn: aggiunta la regola REG132 per limitare l'utilizzo della scheda alle procedure con oggetto servizi o forniture
* ISDA2.dmn,P7_3.dmn,PL2_7.dmn,P2_11.dmn,P2_19.dmn: aggiunte le regole REG133,REG134,REG135 relative alla sezione datiBaseDurata
* CO1.dmn: modificata la descrizione della regola
* PL2_7.dmn,PL2_8.dmn,PL2_9.dmn,P2_10.dmn,P2_11.dmn,P2_12.dmn,P2_13.dmn,P2_16.dmn,P2_17.dmn,P2_18.dmn,P2_20.dmn,P2_21.dmn,P2_23.dmn,P2_24.dmn,AD2_25.dmn,AD2_26.dmn,AD2_27.dmn,AD2_28.dmn,A2_29.dmn,A2_30.dmn,A2_31.dmn,A2_33.dmn,A2_34.dmn,A2_36.dmn,A2_37.dmn: aggiunta la regola REG136
* PL1_7.dmn,PL1_8.dmn,PL1_9.dmn,PL2_7.dmn,PL2_8.dmn,PL2_9.dmn,P1_16.dmn,P1_17.dmn,P1_18.dmn,P1_19.dmn,P1_20.dmn,P1_21.dmn,P1_23.dmn,P1_24.dmn,P2_16.dmn,P2_17.dmn,P2_18.dmn,P2_19.dmn,P2_20.dmn,P2_21.dmn,P2_23.dmn,P2_24.dmn,P3_1.dmn,P3_2.dmn,P3_3.dmn,P3_4.dmn,P3_5.dmn,P4_1.dmn,P4_2.dmn,P4_3.dmn,P4_4.dmn,P4_5.dmn,P4_6.dmn,P6_1.dmn,P6_2.dmn,P7_2.dmn: rinominato il campo oraScadenzaPresentazioneOfferte in scadenzaPresentazioneOfferte
* ID.dmn: 
	* modifica alla regola REG101 per l'introduzione della nuova sezione comunicazioneUrl
	* aggiunta la regola REG8_1
* SE.dmn,C7_3.dmn: aggiunta delle regole relative alle nuove schede SE e C7_3 per la gestione dell'elenco fornitori
* CM3.dmn: aggiunta delle regole relative alla nuova scheda CM3 definita per la modifica dei dati della procedura negoziata senza bando
* S1_2.dmn: aggiunta delle regole relative alla nuova scheda S1_2 per la comunicazione dell'elenco degli invitati nelle procedure a due fasi
* RSU1.dmn: aggiunte regole per la gestione della nuova scheda di subappalto
* S3: aggiunta la regola REG143
* AD3.dmn: aggiunte le regole REG144,REG145
* P8.dmn: aggiunte le regole per la nuova scheda per le procedure negoziate senza bando o adesioni ad AQ soprasoglia
</details>

<details>
<summary><h1>Note di rilascio del 12/01/2026 (In Esercizio)</h1></summary>

### Orchestratore
* ticket 87512:
  * scheda S3: impostato schedaAnnullabile a SI
</details>

<details>
<summary><h1>Note di rilascio del 30/01/2026 (In Esercizio)</h1></summary>

### Tipologiche
* errori.json:
  * modificato messaggio dell'errore ERR132
</details>  

<details>
<summary><h1>Note di rilascio del 25/02/2026 (In Esercizio)</h1></summary>

### Orchestratore
* ticket 98111:
	* modificata la riga della scheda S4:
		* colonna schedaSuccessiva: aggiunta la scheda CM2
	* modificata la riga della scheda CM2:
		* colonna schedaSuccessiva: aggiunta la scheda S4
</details>

<details>
<summary><h1>Note di rilascio del 26/02/2026 (In Esercizio)</h1></summary>

### Orchestratore
* ticket 98397:
	* modello-dati-schede-P4.1.yaml,modello-dati-schede-P4.2.yaml,modello-dati-schede-P4.3.yaml,modello-dati-schede-P4.4.yaml,modello-dati-schede-P4.5.yaml:
		* rimosse le properties duplicate strumentiElettroniciSpecifici e docFAP (già presenti nello schema LottoP4BaseType)
</details>

<details>
<summary><h1>Note di rilascio del 27/03/2026 (In Esercizio)</h1></summary>

### Tipologiche
* ticket 94574:
	* errori.json: modificata la descrizione dell'errore REG20
  
### Regole
* ticket 94574:
	* P1_10.dmn,P1_11.dmn,P1_12.dmn,P1_13.dmn,P1_16.dmn,P1_17.dmn,P1_20.dmn,P1_21.dmn,P2_10.dmn,P2_11.dmn,P2_12.dmn,P2_13.dmn,P2_14.dmn,P2_16.dmn,P2_17.dmn,P2_20.dmn,P2_21.dmn,P3_1.dmn,P3_2.dmn,P3_3.dmn,P3_4.dmn,P3_5.dmn,P6_1.dmn,P6_2.dmn,P7_2.dmn,P7_1_1.dmn,P7_1_2.dmn,P7_1_3.dmn,P8.dmn: modificata la regola REG20 escludendo l'obbligatorietà per gli accordi quadro

* ticket 98916:
	* M1.dmn,M2.dmn: eliminate le regole REG55,REG56,REG63
 	* M1_40.dmn,M2_40.dmn: eliminate le regole REG55,REG56
</details>

<details>
<summary><h1>Note di rilascio del 19/05/2026 (In Esercizio)</h1></summary>

### Schede
* ticket 104014:
	* modello-dati-schede-P5.yaml: reso obbligatorio il campo fattispecieTracciabilita

## Orchestratore  
* ticket 103946
  * Modificata la colonna R "schedaSuccessiva": 
    * schede M1, M1_40, M2, M2_40, RSU1, ES1, AC1: aggiunto valore I1
</details>

<details>
<summary><h1>Note di rilascio del 25/05/2026 (SDK 1.13.3)</h1></summary>

**NOTA**
* Pubblicazione contenuti su GitHub: 25/05/2026
* Rilascio in Qualificazione: Come da Roadmap
* Rilascio in Esercizio: Come da Roadmap

  **la nota di rilascio potrà essere integrata successivamente**

### Tipologiche
* tipoProcedura.json: aggiornate le descrizioni delle voci: exp-int-rail e comp-tend
* giustificazioniAggiudicazioneDiretta.json:
	* aggiornate le descrizioni delle voci below-thres-sme,char-imp,exc-circ-rail,int-oper,sim-infra,tra-ser
 	* aggiunta voce non-dir
* codNUTS.json:
	* modificate le voci BE31,HU333,ITF65,NO060,NO071,PT11B
 	* eliminate le voci DEG04,DEG0B,DEG0F,DEG0H,DEG0N,DEG0P,FI193,FI194,FI195,FI197,FI1C3,FI1C4,FI1D1,FI1D2,FI1D3,LV003,LV006,LV007,LV008,NL111,NL113,NL124,NL125,NL31,NL310,NL324,NL329,NL33,NL332,NL333,NL337,NL33A,NL33B,NL33C,NO074,NO082,NO091,PT16,PT16B,PT16D,PT16E,PT16F,PT16G,PT16H,PT16I,PT16J,PT17,PT170,PT18,PT181,PT184,PT185,PT186,PT187,UK,UKC,UKC1,UKC11,UKC12,UKC13,UKC14,UKC2,UKC2,UKC21,UKC22,UKC23,UKD,UKD1,UKD11,UKD12,UKD3,UKD33,UKD34,UKD35,UKD36,UKD37,UKD4,UKD41,UKD42,UKD44,UKD45,UKD46,UKD47,UKD6,UKD61,UKD62,UKD63,UKD7,UKD71,UKD72,UKD73,UKD74,UKE,UKE1,UKE11,UKE12,UKE13,UKE2,UKE21,UKE22,UKE3,UKE31,UKE32,UKE4,UKE41,UKE42,UKE44,UKE45,UKF,UKF1,UKF11,UKF12,UKF13,UKF14,UKF15,UKF16,UKF2,UKF21,UKF22,UKF24,UKF25,UKF3,UKF30,UKG,UKG1,UKG11,UKG12,UKG13,UKG2,UKG21,UKG22,UKG23,UKG24,UKG3,UKG31,UKG32,UKG33,UKG36,UKG37,UKG38,UKG39,UKH,UKH1,UKH11,UKH12,UKH14,UKH15,UKH16,UKH17,UKH2,UKH21,UKH23,UKH24,UKH25,UKH3,UKH31,UKH32,UKH34,UKH35,UKH36,UKH37,UKI,UKI3,UKI31,UKI32,UKI33,UKI34,UKI4,UKI41,UKI42,UKI43,UKI44,UKI45,UKI5,UKI51,UKI52,UKI53,UKI54,UKI6,UKI61,UKI62,UKI63,UKI7,UKI71,UKI72,UKI73,UKI74,UKI75,UKJ,UKJ1,UKJ11,UKJ12,UKJ13,UKJ14,UKJ2,UKJ21,UKJ22,UKJ25,UKJ26,UKJ27,UKJ28,UKJ3,UKJ31,UKJ32,UKJ34,UKJ35,UKJ36,UKJ37,UKJ4,UKJ41,UKJ43,UKJ44,UKJ45,UKJ46,UKK,UKK1,UKK11,UKK12,UKK13,UKK14,UKK15,UKK2,UKK23,UKK24,UKK25,UKK3,UKK30,UKK4,UKK41,UKK42,UKK43,UKL,UKL1,UKL11,UKL12,UKL13,UKL14,UKL15,UKL16,UKL17,UKL18,UKL2,UKL21,UKL22,UKL23,UKL24,UKM,UKM5,UKM50,UKM6,UKM61,UKM62,UKM63,UKM64,UKM65,UKM66,UKM7,UKM71,UKM72,UKM73,UKM75,UKM76,UKM77,UKM78,UKM8,UKM81,UKM82,UKM83,UKM84,UKM9,UKM91,UKM92,UKM93,UKM94,UKM95,UKN,UKN0,UKN06,UKN07,UKN08,UKN09,UKN0A,UKN0B,UKN0C,UKN0D,UKN0E,UKN0F,UKN0G,UKZ,UKZZ,UKZZZ
	* aggiunte le voci DEG0Q,DEG0S,DEG0T,DEG0U,DEG0V,FI199,FI19A,FI19B,FI1C6,FI1C7,FI1DA,FI1DB,FI1DC,LV00A,LV00B,LV00C,NL114,NL115,NL127,NL128,NL32A,NL32B,NL35,NL350,NL36,NL361,NL362,NL363,NL364,NL365,NL366,NO072,NO073,NO083,NO084,NO085,NO093,NO094,PT19,PT191,PT192,PT193,PT194,PT195,PT196,PT1A,PT1A0,PT1B,PT1B0,PT1C,PT1C1,PT1C2,PT1C3,PT1C4,PT1D,PT1D1,PT1D2,PT1D3,XK,XK0,XK00,XK001,XK002,XK003,XK004,XK005,XK006,XK007,XKZ,XKZZ,XKZZZ
  
### Regole
* PL1_9.dmn: rimosse le regole REG97 e REG105
* A1_32.dmn, A1_35.dmn: aggiunta la regola REG68
* P2_14.dmn,P2_19.dmn,A2_32.dmn, A2_35.dmn: aggiunta la regola REG136
* P2_10.dmn,P2_11.dmn,P2_12.dmn,P2_13.dmn: eliminata la voce oth-single da REG136

## Documentazione
* Nella sezione Standard adottati del file README.md è stata aggiornata la versione sdk dell'eForms da adottare (1.13.3).
</details>

<summary><h1>Note di rilascio del 16/07/2026</h1></summary>

### Modello Dati FVOE/FVA
* modello-dati-fvoe-fva.yaml:
  * creato DatiSA00006 per il certificato dei carichi pendenti penali (tipo documento 00006)
  * creato DatiSA00014 per la certificazione IAF (tipo documento 00014)
  * creato DatiSA00045 per il bilancio aziendale InfoCamere (tipo documento 00045)
  * esteso DocumentoRichiediType.datiRichiesta (oneOf/discriminator) con i nuovi schemi
  * confermati/riallineati i modelli già esistenti DatiSA00004 (tipo documento 00004) e DatiSA00020 (tipo documento 00005)

### Tipologiche
* aggiornata la tipologica tipoDocumento.json:
  * aggiunto codice 00006 - Certificato dei carichi pendenti
  * aggiunto codice 00045 - Bilancio Aziendale
  * confermati i codici già presenti 00004 (Casellario giudiziario), 00005 (Anagrafe sanzioni amministrative dipendenti da reato) e 00014 (Certificazione IAF)
* aggiornata la tipologica tipoFormaGiuridica.json
### Specifiche interfacce
* documento-specifiche-enticertificanti.md:
  * aggiornata la tabella tipi documento richiedibili (00006, 00014, 00045)
* specifiche-servizi-fvoe-fva.yaml:
  * corretto l'esempio di default di RichiediDocumentiRequest (prima mistificava codice 00004 con DatiSA00036)
  * aggiunti esempi di RichiediDocumentiRequest per 00004, 00005, 00006, 00014 e 00045
* roadmap.md:
  * aggiunta voce di roadmap per il rilascio/aggiornamento dei documenti enti certificanti 00004, 00005, 00006, 00014 e 00045

<details>
<summary><h1>Note di rilascio del 08/06/2026</h1></summary>

### Orchestratore
* ticket 105169:
	* modificata la riga della scheda ID:
		* colonna schedaSuccessiva: aggiunta la scheda S1_2
</details>

<details>
<summary><h1>Note di rilascio del 06/08/2026</h1></summary>

### Tipologiche
* ticket 108783:
	* codIstat.json: aggiunte le voci "Stato Estero" e "Pluricomunale";

Le nuove voci della tipologica codIstat devono essere utilizzate qualora si intenda indicare un ambito geografico riferito a uno Stato estero oppure a una dimensione territoriale sovracomunale. In entrambi i casi, la valorizzazione di una delle due voci comporta l'obbligo di compilare anche il campo codNUTS, selezionando uno dei valori previsti dalla relativa tipologica.
* ticket 105000, 109973:
	* categorieMerceologiche.json: aggiunte le voci "Medicazioni speciali", "Protesi ginocchio", "Suturatrici", "Gestione e manutenzione delle aree verdi", "Arredi";
</details>

<summary><h1>Note di rilascio del 19/10/2026 (DAT_PCP_07 - Centralizzazione del formato dei campi temporali)</h1></summary>

**NOTA**
* Pubblicazione contenuti su GitHub: 19/10/2026
* Rilascio in Qualificazione: Come da Roadmap
* Rilascio in Esercizio: Come da Roadmap

### Modello Dati
* modello-dati-tipologiche.yaml:
  * creati i nuovi oggetti DataOraType, DataType e OraType: costituiscono l'unica sorgente di definizione del formato dei valori temporali scambiati con la PCP e sono referenziati da tutti i livelli (specifiche dei servizi, modello dati e yaml delle schede). Il formato ISO 8601 as profiled by RFC 3339 e vincolato sia con format sia con pattern, con offset dal fuso orario UTC in forma esplicita obbligatorio (es. 2026-07-15T14:54:28+02:00). Non sono piu ammessi l'indicatore di zona Z, la frazione di secondo e l'omissione dell'offset
  * modificato l'oggetto TipologicaSchemaEstesoType: i campi dataInizio e dataFine referenziano DataOraType
  * corretto il refuso nel link alla tipologica tipoDocumento.json
* modello-dati-npa.yaml:
  * modificati i 23 campi temporali degli oggetti SchedaType, SchedaPostPubblicazioneType, SoggettoType, AppaltoBaseType, AvvisoCommonType, AvvisoPVLOscuratoType, DatiPubblicazioneEUType, DatiPubblicazioneITType, StatoAppaltoType, StatoLottoType, StatoAvvisoType, EsitoOperazioneType: rimossa la dichiarazione inline di type/format/example, sostituita dal riferimento a modello-dati-tipologiche.yaml#/components/schemas/DataOraType
  * uniformata la descrizione dei campi temporali

### Schede
* Scheda dati comuni (modello-dati-schede-dati-comuni.yaml):
  * modificati i 16 campi temporali degli oggetti ModificaContrattualeType, ModificaContrattuale_40Type, PrestazioneType, DatiBaseAggiudicazioneAppaltoType, DatiTerminiInvioType, DatiBaseTerminiInvioSoloScadenzaType, DatiBaseTerminiInvioSoloOraType, DatiBaseModificaContrattualeType, DatiBaseComunicazioneType, DatiBaseDurataType, DatiBaseDurataSDAType, DatiBaseDurataCSDAType: rimossa la dichiarazione inline di type/format, sostituita dal riferimento a modello-dati-tipologiche.yaml#/components/schemas/DataOraType
* Schede con campi temporali dichiarati localmente — 21 file modello-dati-schede-<COD>.yaml (COD = A3.3, AC1, AD4, CBI, CL1, CM3, CO1, CO2, COC, CS1, ES1, I1, IR1, RI1, S1_2, S2, S2R, SA1, SC1, SO1, SQ1):
  * modificati i 47 campi temporali dichiarati localmente: rimossa la dichiarazione inline di type/format, sostituita dal riferimento a modello-dati-tipologiche.yaml#/components/schemas/DataOraType
* Scheda C7_3 (modello-dati-schede-C7_3.yaml):
  * centralizzato il campo dataChiusura: ora referenzia modello-dati-tipologiche.yaml#/components/schemas/DataOraType

### Specifiche di interfaccia
* specifiche-servizi-appalto.yaml:
  * creata la sezione components.parameters con i 10 parametri riusabili di tipo temporale DataCreazioneDa, DataCreazioneA, DataCreazioneAvvisoDa, DataCreazioneAvvisoA, DataInizio, DataFine, DataInizioDa, DataInizioA, DataFineDa, DataFineA, tutti riferiti a modello-dati-tipologiche.yaml#/components/schemas/DataOraType
  * rimosse le 16 dichiarazioni inline duplicate dei parametri temporali delle operazioni idPianoRicerca, idAppaltoRicerca, idAvvisoRicerca, idSchedaRicerca, idRecuperaTipologica e idIncaricatoRicerca, sostituite dal riferimento ai parametri riusabili
  * modificati gli oggetti SoggettoRequest ed EliminaSoggettoRequest: i campi dataInizio e dataFine referenziano modello-dati-tipologiche.yaml#/components/schemas/DataOraType
  * corretto il refuso nella descrizione del parametro dataCreazioneA dell'operazione idAvvisoRicerca (A date-time specified by RF333)
  * uniformato l'unico valore di esempio dei campi temporali a 2026-07-15T14:54:28+02:00 e ricondotta la sua dichiarazione dentro l'oggetto schema, secondo la forma prevista da OpenAPI 3.0.3
  * centralizzati i campi temporali dataControllo, dataCreazione, dataModifica e dataCancellazione dell'oggetto contratto: ora referenziano modello-dati-tipologiche.yaml#/components/schemas/DataOraType

### Regole (DMN)
Adeguate le regole di validazione DMN al nuovo formato dei campi temporali, in coerenza con la centralizzazione introdotta nei file YAML. Il confronto tra valori temporali non si appoggia più a manipolazioni di stringa e all'assunzione del suffisso "Z" (non più ammesso dal formato con offset UTC esplicito), ma utilizza i tipi e le funzioni temporali.
* P1_10.dmn, P1_11.dmn, P1_12.dmn, P1_13.dmn, P1_14.dmn, P1_16.dmn, P1_17.dmn, P1_18.dmn, P1_19.dmn, P1_20.dmn, P1_21.dmn, P1_23.dmn, P1_24.dmn, P2_10.dmn, P2_11.dmn, P2_12.dmn, P2_13.dmn, P2_14.dmn, P2_16.dmn, P2_17.dmn, P2_18.dmn, P2_19.dmn, P2_20.dmn, P2_21.dmn, P2_23.dmn, P2_24.dmn, P3_1.dmn, P3_2.dmn, P3_3.dmn, P3_4.dmn, P3_5.dmn, P4_1.dmn, P4_2.dmn, P4_3.dmn, P4_4.dmn, P4_5.dmn, P4_6.dmn, P6_1.dmn, P6_2.dmn, P7_1_1.dmn, P7_1_2.dmn, P7_1_3.dmn, P7_2.dmn, PL1_7.dmn, PL1_8.dmn, PL1_9.dmn, PL2_7.dmn, PL2_8.dmn, PL2_9.dmn, P8.dmn (50 file):
  * nelle regole che confrontano la scadenza di presentazione (scadenzaPresentazioneOfferte / scadenzaPresentazioneInvito, REG105/REG106) con il momento corrente, l'espressione `date and time(substring before(scadenza, "Z")) <= date and time(string(today()) + "T" + string(time(now().hour, now().minute, now().second)))` è stata sostituita con `date and time(scadenza) <= now()`. Rimossa la dipendenza dal suffisso "Z" e dalla ricostruzione manuale del timestamp corrente, ora ottenuto dalla funzione now()
* CL1.dmn (REG90, REG92, REG93), I1.dmn (REG57), SC1.dmn (REG77):
  * i confronti tra date, prima eseguiti direttamente sulle stringhe, sono ora effettuati su valori tipizzati tramite `date and time(...)`, garantendo l'ordinamento cronologico corretto a prescindere dall'offset. In SC1.dmn aggiunto inoltre il controllo di valorizzazione (null / stringa vuota) sul campo dataScadenza

<details>
<summary><h1>Note di rilascio del 20/10/2026</h1></summary>

### Orchestratore
* ticket 114287:
	* modificata la riga delle schede PL2_1, PL2_2, PL2_3:
		* colonna versione: inserito il valore 1.0
</details>

<summary><h1>Note di rilascio del 23/10/2026 (DIG_PCP_24 - Scheda ID - Evoluzione per rimozione CUP e recupero dati I1)</h1></summary>

**NOTA**
* Pubblicazione contenuti su GitHub: 23/10/2026
* Rilascio in Qualificazione: Come da Roadmap
* Rilascio in Esercizio: Come da Roadmap

### Schede
* ticket 96573:
	* modello-dati-schede-ID.yaml:
		* aggiunta la nuova sezione integrazioneDatiEsecuzione
* ticket 100672:
	* modello-dati-schede-ID.yaml:
		* modificato l'oggetto ComunicazioneCUPType: aggiunto il campo operazioneCUP e resa condizionata l'obbligatorietà del campo cup.

### Tipologiche
* ticket 100672:
	* errori.json: inserito nuovo messaggio di errore REG146, REG147, REG148
  
### Regole
* ticket 96573:
	* ID.dmn: modificata la REG101
* ticket 100672:
	* ID.dmn: modificata la REG127, aggiunte la REG146, REG147, REG148

<details>
<summary><h1>Note di rilascio del 06/11/2026</h1></summary>

### Orchestratore
* ticket 114365:
	* modificata la riga della scheda S3:
		* colonna schedaSuccessiva: rimossa la scheda NAG
</details>

<details>
<summary><h1>Note di rilascio del 09/11/2026</h1></summary>

### Tipologiche
* ticket 109514:
	* errori.json: modificata la descrizione dell'errore REG47

### Regole
* ticket 109514:
	* A1_29.dmn,A1_30.dmn,A1_32.dmn,A1_33.dmn,A1_34.dmn,A1_35.dmn,A2_29.dmn,A2_30.dmn,A2_32.dmn,A2_33.dmn,A2_34.dmn,A2_35.dmn,A3_1.dmn,A3_2.dmn,A3_4.dmn,A3_5.dmn,A4_1.dmn,A4_2.dmn,A4_3.dmn,A4_4.dmn,A4_5.dmn,A4_6.dmn,A7_1_1.dmn,A7_1_2.dmn: modificate la sintassi e la descrizione della regola REG47
</details>

<details>
<summary><h1>Note di rilascio del 13/11/2026</h1></summary>

### Orchestratore
* ticket 114170:
	* modificata la riga delle schede P7_2, P8, CM3:
		* colonna schedaSuccessiva: rimossa la scheda ANN
	* modificata la riga della scheda ANN:
 		* colonna flussoAppartenenza: rimossi i flussi 72, 800
</details>

<details>
<summary><h1>Note di rilascio del 17/11/2026</h1></summary>

### Specifiche di interfaccia
* ticket 115421:
	* specifiche-servizi-appalto.yaml:
		* modificato il summary dell'operazione /cancella-appalto
		* modificata la descrizione dell'operazione /cancella-appalto
</details>

<summary><h1>Note di rilascio del 30/12/2026 (DIG_PCP_20 - Refactoring Stazioni Appaltanti)</h1></summary>

**NOTA**
* Pubblicazione contenuti su GitHub: 30/12/2026
* Rilascio in Qualificazione: Come da Roadmap
* Rilascio in Esercizio: Come da Roadmap

### Schede
* ticket 58793:
	* modello-dati-schede-dati-comuni.yaml:
		* modificato l'oggetto StazioneAppaltanteType: il campo funzioniSvolte diventa obbligatorio, con almeno un elemento

### Tipologiche
* ticket 58793:
	* funzioniSvolte.json:
		* chiuse le voci 1 "Solo aggiudicazione", 2 "Aggiudicazione e stipula del contratto", 3 "Aggiudicazione, stipula ed esecuzione del contratto", 4 "Proposta di aggiudicazione" (dataFine 30/09/2026)
		* aggiunte le voci 1 "Pubblicazione", 2 "Affidamento", 3 "Stipula del contratto", 4 "Esecuzione del contratto", valide dal 01/10/2026
* ticket 62794:
	* errori.json: inseriti i messaggi di errore ERR167, ERR168, ERR169, ERR170, ERR171, ERR172, ERR173, ERR174, ERR175, ERR176, ERR177, ERR178, ERR179 per i servizi del contesto gestioneSA
	* esitoOperazione.json: aggiunte le voci SA_INSERITE, SA_N_INSERITE, SA_MODIFICATE, SA_N_MODIFICATE, SA_CANCELLATE, SA_N_CANCELLATE
	* tipoOperazione.json: aggiunte le voci SA_INSERISCI, SA_MODIFICA, SA_CANCELLA
* ticket 114400:
	* errori.json: inserito il messaggio di errore REG156 per la verifica della presenza di almeno una stazione appaltante titolare

### Regole
* ticket 114400:
	* A3_6.dmn, ABI.dmn, AD1_25.dmn, AD1_26.dmn, AD1_27.dmn, AD1_28.dmn, AD2_25.dmn, AD2_26.dmn, AD2_27.dmn, AD2_28.dmn, AD3.dmn, AD4.dmn, AD5.dmn, AOC.dmn, AVR.dmn, ISDA1.dmn, ISDA2.dmn, P1_10.dmn, P1_11.dmn, P1_12.dmn, P1_13.dmn, P1_14.dmn, P1_15_2.dmn, P1_16.dmn, P1_17.dmn, P1_18.dmn, P1_19.dmn, P1_20.dmn, P1_21.dmn, P1_23.dmn, P1_24.dmn, P2_10.dmn, P2_11.dmn, P2_12.dmn, P2_13.dmn, P2_14.dmn, P2_16.dmn, P2_17.dmn, P2_18.dmn, P2_19.dmn, P2_20.dmn, P2_21.dmn, P2_23.dmn, P2_24.dmn, P3_1.dmn, P3_2.dmn, P3_3.dmn, P3_4.dmn, P3_5.dmn, P4_1.dmn, P4_2.dmn, P4_3.dmn, P4_4.dmn, P4_5.dmn, P4_6.dmn, P5.dmn, P6_1.dmn, P6_2.dmn, P7_1_1.dmn, P7_1_2.dmn, P7_1_3.dmn, P7_2.dmn, P7_3.dmn, P8.dmn, PL1_1.dmn, PL1_2.dmn, PL1_3.dmn, PL1_4.dmn, PL1_5.dmn, PL1_6.dmn, PL1_7.dmn, PL1_8.dmn, PL1_9.dmn, PL2_1.dmn, PL2_2.dmn, PL2_3.dmn, PL2_7.dmn, PL2_8.dmn, PL2_9.dmn: aggiunta la regola REG156, che verifica la presenza nella lista stazioniAppaltanti di almeno una stazione appaltante titolare (saTitolare valorizzato a true)

### Specifiche di interfaccia
* ticket 62794:
	* specifiche-servizi-appalto.yaml:
		* aggiunto il tag gestioneSA per la gestione delle stazioni appaltanti associate a un appalto o a un piano
		* aggiunte le operazioni idConsultaSA (POST /consulta-sa), idModificaSA (POST /modifica-sa), idAggiungiSA (POST /aggiungi-sa), idCancellaSA (POST /cancella-sa)
		* aggiunti gli oggetti ConsultaSARequest, GestoreSARequest, SAType, GestoreSATipologicaType, StazioneAppaltanteGestoreSAType, ConsultaSAResponse, GestoreSAErrorResponse
		* modificato l'oggetto SAType: il campo funzioniSvolte diventa obbligatorio, con almeno un elemento
	* documento-specifiche-servizi-npa.md:
		* paragrafo 4.5: aggiunti alla tabella Servizi e ruoli i servizi del contesto gestioneSA
		* inserito il capitolo Contesto gestioneSA

