# AILit Prompt Lab

App per docenti: dall'evidenza in classe al prompt per progettare un'attività, sulle 19 competenze del framework AILit (OCSE e Unione europea, 2026).

- **App:** https://emiliasera.github.io/ailit-prompt-lab/
- **Versione:** 9.2 (15 dicembre 2026)
- **Autrice:** Emilia Sera, www.edugem.it

## Come si usa

Si parte da una di queste tre strade:

1. **Un'evidenza in classe.** Il docente descrive che cosa ha osservato o sceglie una delle 25 situazioni. L'app propone le competenze più vicine e il docente decide.
2. **Una Competence Card.** La card della skill EduGem AILit si incolla o si carica (PDF, TXT, MD). L'app legge anche livello, classe, disciplina, traguardo e bisogno osservato.
3. **Una competenza AILit.** Si sceglie tra le 19.

I passi sono sei: punto di partenza, competenza, livello, classe e disciplina, criterio, prompt. Dal passo 3 si può salvare la Competence Card, in .txt o in PDF, e ricaricarla in seguito. Il prompt ha sei parti: ruolo, compito, contesto, vincoli, formato, criterio.

## Nel blog

L'app è una finestra che scorre al suo interno, con i passi in alto e «Continua» sempre in vista:

```html
<iframe src="https://emiliasera.github.io/ailit-prompt-lab/" title="AILit Prompt Lab" width="100%" height="900" style="position:relative;z-index:1;margin-left:max(-340px, min(0px, calc((1000px - 100vw) * 999)));width:max(100%, min(calc(100vw - 60px), calc((100vw - 1000px) * 999)));max-width:none;height:min(86vh, 960px);min-height:600px;border:1px solid #cfcfcb;border-radius:8px" loading="lazy" allow="clipboard-write"></iframe>
```

## File

- `index.html`: l'app completa, con testi e carattere tipografico
- `lib/`: PDF.js 4.4.168, usato solo per leggere le card in PDF, e le licenze
- `.nojekyll`: serve a GitHub Pages

## Privacy

Nessun account, nessun dato inviato, nessuna richiesta ad altri siti. La bozza resta nel browser.

## Fonti e licenze

Testi del framework: OECD / Unione europea (2026), *Empowering learners for the age of AI: An AI literacy framework for primary and secondary education*, OECD Publishing, Paris, https://doi.org/10.1787/65cd27d4-en. Edizione italiana *Preparare gli studenti all'era dell'IA*, CC BY 4.0. In caso di discrepanza tra l'opera originale e la traduzione, solo il testo dell'opera originale deve essere considerato valido.

Refusi del PDF italiano corretti nell'app: «é necessario» (Gestire l'IA 4), «per valutandone» (capacità di risoluzione dei problemi), «Per svolgere a un compito» (Creare con l'IA 1), «confrontano… e individuando» (Plasmare l'IA 2).

Il presente strumento è un adattamento di un'opera originale dell'OCSE e dell'Unione europea. Le opinioni espresse e le argomentazioni utilizzate in questo adattamento non devono essere riportate come rappresentative delle posizioni ufficiali dell'OCSE, dei suoi paesi membri o dell'Unione europea.

Situazioni di classe, nomi brevi, abbinamenti ed esempi di traguardo sono proposte dell'autrice e non fanno parte del framework.

AILit Prompt Lab: CC BY-ND 4.0, Emilia Sera – www.edugem.it. PDF.js: Apache 2.0. Hanken Grotesk: SIL Open Font License 1.1.
