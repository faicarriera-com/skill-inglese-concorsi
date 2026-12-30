# Inglese per i concorsi — Skill AI per la prova di inglese dei concorsi pubblici

Skill aperta e gratuita di **[FaiCarriera](https://faicarriera.com/?utm_source=github&utm_medium=referral&utm_campaign=skill-inglese-concorsi)** per preparare la **prova di inglese dei concorsi pubblici** con un assistente AI (Claude, ChatGPT, Gemini…), dal livello A2 al B2. Contiene un tutor che spiega in italiano e fa esercitare in inglese, un piano di studio in 8 settimane, le regole di grammatica e il lessico della pubblica amministrazione con la tabella "Da sapere a memoria", una checklist e quiz a risposta multipla con soluzioni commentate.

> Licenza CC BY 4.0 · Aggiornata a dicembre 2026 · Livelli A2–B2 del Quadro comune europeo di riferimento (QCER)

## Per chi è
- **Concorsisti PA**: la legge prevede che i bandi di concorso accertino la conoscenza della lingua inglese (d.lgs. 165/2001, art. 37). Vale in generale per le amministrazioni pubbliche dell'art. 1, co. 2 (ministeri, enti locali, Regioni, agenzie, INPS, scuole, aziende sanitarie); anche molti concorsi con regole proprie, come quelli delle forze di polizia, prevedono una prova di inglese. Il livello richiesto e la forma della prova (quiz, traduzione, lettura di un brano, conversazione all'orale) li stabilisce il bando.
- **Chi deve riprendere l'inglese da zero o quasi**: il piano parte dalle basi e arriva al livello B2, con esempi presi dal lavoro in ufficio.

## Cosa c'è dentro

| File | Contenuto |
|------|-----------|
| [`SKILL.md`](SKILL.md) | Istruzioni per l'assistente AI: ruolo, stile, regole, formato dei quiz, errori tipici |
| [`grammatica-e-lessico.md`](grammatica-e-lessico.md) | Norme sull'inglese nei concorsi, livelli QCER, tempi verbali, modali, periodo ipotetico, passivo, discorso indiretto, preposizioni, phrasal verbs, lessico della PA, frasi per email e colloquio, e la tabella "Da sapere a memoria" (verbi irregolari, tempi verbali con uso e segnali, false friends) |
| [`piano-8-settimane.md`](piano-8-settimane.md) | Piano di studio settimana per settimana, con varianti per poco tempo, livello di partenza basso e livello B2 |
| [`checklist-argomenti.md`](checklist-argomenti.md) | Argomenti di grammatica, lessico e abilità da spuntare |
| [`prompt-tutor.md`](prompt-tutor.md) | Prompt pronti: spiegazione, quiz, verbi irregolari, traduzione, comprensione, email formale, simulazione di colloquio, sportello, flashcard |
| [`quiz/`](quiz/) | 40 quiz a risposta multipla con soluzione e regola: [grammatica](quiz/grammatica.md), [lessico della PA](quiz/lessico-pa.md), [comprensione di brevi testi](quiz/comprensione.md), [traduzione e uso della lingua](quiz/traduzione-e-uso.md) |

## Come usarla

### Con Claude Code (installazione come skill)
```bash
git clone https://github.com/faicarriera-com/skill-inglese-concorsi ~/.claude/skills/inglese-concorsi
```
Poi scrivi semplicemente: *"Spiegami il present perfect e fammi 5 quiz"*. La skill si attiva da sola.

### Con Claude.ai
Scarica il repo come ZIP (pulsante **Code → Download ZIP**) e caricalo in *Impostazioni → Capabilities → Skills*.

### Con ChatGPT, Gemini o un altro assistente
1. Apri [`SKILL.md`](SKILL.md) e copia il contenuto nelle istruzioni personalizzate (o all'inizio della chat).
2. Usa uno dei prompt in [`prompt-tutor.md`](prompt-tutor.md).
3. Segui il [piano](piano-8-settimane.md) e spunta la [checklist](checklist-argomenti.md).

## Esempio di sessione
> Studio per un concorso in Comune e all'orale c'è una conversazione in inglese. Fammi da commissione: chiedimi di presentarmi e di descrivere il mio lavoro, una domanda alla volta. Alla fine correggimi in italiano e dammi 3 frasi da imparare.

Vuoi allenarti subito? Prova i [quiz di inglese](https://faicarriera.com/quiz/inglese?utm_source=github&utm_medium=referral&utm_campaign=skill-inglese-concorsi) su FaiCarriera.

## Le altre skill di FaiCarriera
- [Diritto costituzionale](https://github.com/faicarriera-com/skill-diritto-costituzionale)
- [Diritto privato](https://github.com/faicarriera-com/skill-diritto-privato)
- [Diritto amministrativo](https://github.com/faicarriera-com/skill-diritto-amministrativo)
- [Enti locali (TUEL)](https://github.com/faicarriera-com/skill-enti-locali)
- [Pubblico impiego](https://github.com/faicarriera-com/skill-pubblico-impiego)
- [Anticorruzione e trasparenza](https://github.com/faicarriera-com/skill-anticorruzione-trasparenza)
- [Informatica](https://github.com/faicarriera-com/skill-informatica-concorsi)
- [Ragionamento logico](https://github.com/faicarriera-com/skill-ragionamento-logico)

Scadenze dei concorsi nel tuo calendario: [calendario-concorsi](https://github.com/faicarriera-com/calendario-concorsi).

Trovi tutto su [github.com/faicarriera-com](https://github.com/faicarriera-com). Su [faicarriera.com](https://faicarriera.com/?utm_source=github&utm_medium=referral&utm_campaign=skill-inglese-concorsi) trovi i bandi di concorso aggiornati, i [quiz di inglese](https://faicarriera.com/quiz/inglese?utm_source=github&utm_medium=referral&utm_campaign=skill-inglese-concorsi) e il tutor AI completo.

## Contribuire
Hai trovato un errore o vuoi proporre un esercizio? Apri una [issue](https://github.com/faicarriera-com/skill-inglese-concorsi/issues) o una pull request. Le correzioni sono benvenute.

## Licenza
[CC BY 4.0](LICENSE): puoi copiare, adattare e ripubblicare questo materiale anche per uso commerciale, a condizione di citare **FaiCarriera** con un link a [faicarriera.com](https://faicarriera.com).

## Disclaimer
Materiale di supporto allo studio. Non sostituisce corsi, certificazioni linguistiche o il testo del bando. Livello richiesto, forma e punteggio della prova di inglese li stabilisce il bando del tuo concorso; le norme vigenti sono su [Normattiva](https://www.normattiva.it), i livelli del QCER sul sito del [Consiglio d'Europa](https://www.coe.int/en/web/common-european-framework-reference-languages).
