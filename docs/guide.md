# ARA 3093 — Myth Chronicler · Magic Mirrors

![Banner](banner.svg)

> A local-first, trilingual (EN/PT/ES) chronicle keeper for mirror myths: lineage, variants, and the silvered archive. Tudo local, sin servidores.

## English

### What ARA 3093 is
ARA 3093 is the **Myth Chronicler** of the Magic Mirrors collection: a single-file, offline-first agent page that records mirror lore the way a chronicler records a reign — by lineage, by variant, and by the date a telling changed. Every myth, name, and note you enter stays in your browser's local storage; nothing is sent anywhere. The page ships with embedded facts, items, glossary terms, and a short quiz, all in English, Portuguese, and Spanish, so a chronicle begun in one language can be read aloud in another.

### Getting started (five steps)
1. **Open the page.** Open `index.html` locally or visit the GitHub Pages site — no account, no install, no build step.
2. **Pick your language.** Use the EN / PT / ES switcher; the whole interface, including facts and quiz, changes at once.
3. **Start a chronicle entry.** Name the mirror (a real one from family lore, or an invented one), give it an epithet ("the Stairwell Glass", "Aunt Lidia's Silver"), and date the first telling you remember.
4. **Record variants, don't erase them.** When two relatives tell the story differently, log both as variants with their tellers' names — chroniclers preserve disagreement; they don't vote on it.
5. **Save and revisit.** Entries persist locally. Return weekly, add a dated addendum, and watch the lineage grow like marginalia in an old register.

### Chronicler's techniques
- **Lineage before legend.** For each mirror, trace custody: who made it, who inherited it, who covered it during storms. A mirror with a custody chain becomes a character; without one it is just furniture.
- **The three-tellings rule.** A motif (a face that lags, a room that appears only at dusk) is promoted from anecdote to myth when three independent tellers report it. Mark each promotion in the chronicle with its date.
- **Epithet discipline.** Give every recurring figure one stable epithet and use it every time. "The tall cousin" drifts; "Cousin Marta of the Long Hallway" anchors.
- **Variant tables.** Keep a small table per myth: element | version A | version B | who told it. Differences in small details (brass frame vs. wooden frame) often mark which branch of the family carried the story.
- **Silence is data.** Note what nobody mentions — the mirror that is never uncovered, the name skipped in the genealogy. Chroniclers record omissions as carefully as events.
- **Date every layer.** Myths accrete. When you add a modern layer (a phone screen treated as a pocket mirror), date it; future readers will thank you for the stratigraphy.

### Privacy: local-first
ARA 3093 makes no network requests: no analytics, no fonts fetched, no API calls. Your chronicle lives in `localStorage` on your device. Clearing site data erases it, so export or copy important entries into your own notes. Because everything is local, the page works fully offline — fitting for an archive meant to outlive connections.

### Troubleshooting
- **Entries disappeared:** the browser cleared site data, or you switched browsers/devices — local storage does not sync. Keep a text backup of entries you care about.
- **Language mix-up:** switch EN/PT/ES again; embedded content is fully trilingual, so any leftover string means a stale cached page — hard-refresh.
- **Quiz or facts look wrong:** run `node tests/run.mjs` in the repository; it verifies embedded content counts and trilingual parity.

## Português

### O que é o ARA 3093
O ARA 3093 é o **Cronista de Mitos** da coleção Magic Mirrors: uma página-agente de arquivo único, offline-first, que registra o folclore dos espelhos como um cronista registra um reinado — por linhagem, por variante e pela data em que um relato mudou. Cada mito, nome e nota ficam no armazenamento local do seu navegador; nada é enviado a lugar algum. A página traz fatos, itens, termos de glossário e um quiz curto embutidos, tudo em inglês, português e espanhol, para que uma crônica começada num idioma possa ser lida em voz alta em outro.

### Primeiros passos (cinco passos)
1. **Abra a página.** Abra o `index.html` localmente ou visite o site do GitHub Pages — sem conta, sem instalação, sem build.
2. **Escolha o idioma.** Use o seletor EN / PT / ES; toda a interface, incluindo fatos e quiz, muda de uma vez.
3. **Comece uma entrada de crônica.** Nomeie o espelho (um real do folclore da família ou um inventado), dê-lhe um epíteto ("o Vidro da Escadaria", "a Prata da Tia Lídia") e date o primeiro relato de que você se lembra.
4. **Registre variantes, não as apague.** Quando dois parentes contam a história de forma diferente, registre as duas como variantes com os nomes dos contadores — cronistas preservam o desacordo; não votam nele.
5. **Salve e revisite.** As entradas persistem localmente. Volte toda semana, acrescente um adendo datado e veja a linhagem crescer como anotações na margem de um registro antigo.

### Técnicas do cronista
- **Linhagem antes da lenda.** Para cada espelho, trace a custódia: quem o fez, quem o herdou, quem o cobria durante as tempestades. Um espelho com cadeia de custódia vira personagem; sem ela, é só mobília.
- **A regra dos três relatos.** Um motivo (um rosto que atrasa, um cômodo que só aparece ao entardecer) sobe de anedota a mito quando três contadores independentes o relatam. Marque cada promoção na crônica com sua data.
- **Disciplina de epítetos.** Dê a cada figura recorrente um epíteto estável e use-o sempre. "A prima alta" deriva; "Prima Marta do Corredor Longo" ancora.
- **Tabelas de variantes.** Mantenha uma tabelinha por mito: elemento | versão A | versão B | quem contou. Diferenças em detalhes pequenos (moldura de latão vs. de madeira) costumam marcar qual ramo da família carregou a história.
- **Silêncio é dado.** Anote o que ninguém menciona — o espelho que nunca é descoberto, o nome pulado na genealogia. Cronistas registram omissões com o mesmo cuidado que eventos.
- **Date cada camada.** Mitos se acumulam. Ao acrescentar uma camada moderna (a tela do celular tratada como espelho de bolso), date-a; leitores futuros agradecerão pela estratigrafia.

### Privacidade: local-first
O ARA 3093 não faz requisições de rede: sem analytics, sem fontes buscadas, sem chamadas de API. Sua crônica vive no `localStorage` do seu aparelho. Limpar os dados do site a apaga, então exporte ou copie as entradas importantes para suas próprias notas. Como tudo é local, a página funciona totalmente offline — apropriado para um arquivo feito para durar mais que as conexões.

### Solução de problemas
- **Entradas sumiram:** o navegador limpou os dados do site, ou você trocou de navegador/aparelho — o armazenamento local não sincroniza. Mantenha uma cópia em texto das entradas importantes.
- **Mistura de idiomas:** troque EN/PT/ES de novo; o conteúdo embutido é totalmente trilíngue, então qualquer texto restante indica página em cache — recarregue forçando.
- **Quiz ou fatos parecem errados:** rode `node tests/run.mjs` no repositório; ele verifica as contagens do conteúdo embutido e a paridade trilíngue.

## Español

### Qué es ARA 3093
ARA 3093 es el **Cronista de Mitos** de la colección Magic Mirrors: una página-agente de un solo archivo, offline-first, que registra el folclore de los espejos como un cronista registra un reinado: por linaje, por variante y por la fecha en que un relato cambió. Cada mito, nombre y nota quedan en el almacenamiento local de tu navegador; nada se envía a ningún lado. La página incluye datos, objetos, términos de glosario y un cuestionario breve, todo en inglés, portugués y español, para que una crónica empezada en un idioma pueda leerse en voz alta en otro.

### Primeros pasos (cinco pasos)
1. **Abre la página.** Abre `index.html` localmente o visita el sitio de GitHub Pages: sin cuenta, sin instalación, sin compilación.
2. **Elige el idioma.** Usa el selector EN / PT / ES; toda la interfaz, incluidos datos y cuestionario, cambia de una vez.
3. **Comienza una entrada de crónica.** Nombra el espejo (uno real del folclore familiar o uno inventado), dale un epíteto ("el Vidrio de la Escalera", "la Plata de la Tía Lidia") y fecha el primer relato que recuerdes.
4. **Registra variantes, no las borres.** Cuando dos parientes cuentan la historia de forma distinta, registra ambas como variantes con los nombres de los narradores: los cronistas preservan el desacuerdo; no votan sobre él.
5. **Guarda y revisita.** Las entradas persisten localmente. Vuelve cada semana, añade un anexo fechado y mira crecer el linaje como anotaciones al margen de un registro antiguo.

### Técnicas del cronista
- **Linaje antes que leyenda.** Para cada espejo, traza la custodia: quién lo hizo, quién lo heredó, quién lo cubría durante las tormentas. Un espejo con cadena de custodia se vuelve personaje; sin ella es solo mobiliario.
- **La regla de los tres relatos.** Un motivo (un rostro que se retrasa, una habitación que solo aparece al anochecer) asciende de anécdota a mito cuando tres narradores independientes lo cuentan. Marca cada ascenso en la crónica con su fecha.
- **Disciplina de epítetos.** Da a cada figura recurrente un epíteto estable y úsalo siempre. "La prima alta" deriva; "Prima Marta del Pasillo Largo" ancla.
- **Tablas de variantes.** Mantén una tablita por mito: elemento | versión A | versión B | quién lo contó. Las diferencias en detalles pequeños (marco de latón vs. de madera) suelen marcar qué rama de la familia cargó la historia.
- **El silencio es dato.** Anota lo que nadie menciona: el espejo que nunca se descubre, el nombre omitido en la genealogía. Los cronistas registran las omisiones con el mismo cuidado que los eventos.
- **Fecha cada capa.** Los mitos se acumulan. Al añadir una capa moderna (la pantalla del teléfono tratada como espejo de bolsillo), féchala; los lectores futuros agradecerán la estratigrafía.

### Privacidad: local-first
ARA 3093 no hace peticiones de red: sin analíticas, sin fuentes descargadas, sin llamadas a APIs. Tu crónica vive en el `localStorage` de tu dispositivo. Borrar los datos del sitio la elimina, así que exporta o copia las entradas importantes a tus propias notas. Como todo es local, la página funciona totalmente sin conexión: apropiado para un archivo hecho para durar más que las conexiones.

### Solución de problemas
- **Las entradas desaparecieron:** el navegador borró los datos del sitio, o cambiaste de navegador/dispositivo: el almacenamiento local no se sincroniza. Guarda una copia en texto de las entradas importantes.
- **Mezcla de idiomas:** cambia EN/PT/ES otra vez; el contenido integrado es totalmente trilingüe, así que cualquier texto restante indica una página en caché: recarga forzando.
- **El cuestionario o los datos parecen erróneos:** ejecuta `node tests/run.mjs` en el repositorio; verifica los conteos del contenido integrado y la paridad trilingüe.
