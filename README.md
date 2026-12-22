# Dictionnaires japonais–français et chinois–français

Quatre ressources pour lire en japonais ou en mandarin avec des définitions et des explications en français, dans Yomitan ou sur une liseuse compatible StarDict.

## Pourquoi ce projet ?

En apprenant le japonais et le chinois, j’ai souvent trouvé des ressources plus riches en anglais qu’en français. Quand je cherche le sens d’un mot en pleine lecture, j’aimerais pouvoir comprendre sa nuance ou lire un exemple sans passer par l’anglais.

J’ai donc adapté en français des dictionnaires existants avec l’aide de l’intelligence artificielle. Je les partage ici pour que d’autres francophones puissent en profiter et qu’on puisse les améliorer ensemble.

> [!IMPORTANT]
> **Les traductions et les explications peuvent contenir des erreurs.** J’ai utilisé l’IA pour traduire, compléter et réviser des entrées des trois dictionnaires. J’ai aussi utilisé Claude Code pour générer les fiches de grammaire japonaise. Je ne peux pas garantir l’exactitude de chaque entrée.
>
> Une traduction peut sembler naturelle tout en donnant le mauvais sens dans une phrase. Une fiche de grammaire peut aussi oublier une exception ou présenter une tournure familière comme neutre. En cas de doute, compare avec d’autres exemples ou une source de référence.

## Choisir et télécharger une ressource

| Ressource | Pour quel usage ? | Yomitan | Autres formats |
| --- | --- | --- | --- |
| **Jitendex FR** | Comprendre un mot japonais en contexte grâce aux exemples | [ZIP](Yomitan/Japonais/Jitendex_FR_yomitan.zip) | — |
| **JMdict FR** | Consulter rapidement une définition japonaise concise | [ZIP](Yomitan/Japonais/JMdict_FR_corrige_yomitan.zip) | [StarDict](Boox/Japonais/JMdict_FR/) |
| **Grammaire JP-FR** | Retrouver une construction japonaise, du niveau N5 au N1 | [ZIP](Yomitan/Japonais/Grammaire_JP_FR_yomitan.zip) | [StarDict](Boox/Japonais/Grammaire_JP_FR/) |
| **CFDICT+** | Chercher un mot en mandarin, son pinyin et ses graphies simplifiée et traditionnelle | [ZIP](Yomitan/Chinois/CFDICT%2B_corrige.zip) | [U8](Format%20U8/Chinois/CFDICT%2B_corrige.u8) |

Pour commencer en japonais avec Yomitan, je recommande **Jitendex FR et Grammaire JP-FR**. JMdict FR couvre une grande partie du même vocabulaire que Jitendex et convient bien si tu préfères des réponses plus courtes.

### Installation

- **Yomitan** — Ouvre le lien ZIP puis télécharge le fichier depuis GitHub. Dans les paramètres de Yomitan, ouvre la gestion des dictionnaires et importe le ZIP sans le décompresser.
- **Liseuses compatibles StarDict, dont Boox** — Pour récupérer les dossiers complets, choisis **Code → Download ZIP** sur GitHub et décompresse l’archive du dépôt. Dans [Boox/Japonais](Boox/Japonais/), copie le dossier `JMdict_FR`, le dossier `Grammaire_JP_FR` ou les deux dans le répertoire des dictionnaires de ta liseuse. Garde ensemble les fichiers `.ifo`, `.idx` et `.dict` de chaque dossier.
- **Format U8** — Si ton application accepte les dictionnaires chinois au format U8, utilise directement le fichier `CFDICT+_corrige.u8`.

## Signaler une erreur

Ouvre une **issue** dans l’onglet **Issues** du dépôt. Indique le dictionnaire, le mot ou la construction, le texte affiché et, si possible, la phrase où tu l’as rencontré. Une correction proposée ou un lien vers une source est toujours utile. Tu peux aussi signaler un doute sans connaître la bonne traduction.

## Sources, crédits et licences

Ce projet est une initiative personnelle et indépendante. **Je ne revendique aucun droit de propriété sur les dictionnaires, exemples et autres contenus d’origine.** Les droits sur ces contenus appartiennent à leurs titulaires respectifs. Les adaptations françaises sont non officielles et les erreurs introduites lors de leur préparation ne doivent pas être attribuées aux équipes d’origine.

### Japonais

- **[Jitendex](https://jitendex.org/)** — © Stephen Kraus 2023–2026, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.fr). J’ai adapté les définitions et les exemples en français en intégrant notamment des définitions de JMdict FR.
- **[JMdict](https://www.edrdg.org/jmdict/j_jmdict.html)** — © Electronic Dictionary Research and Development Group (EDRDG), [CC BY-SA 4.0](https://www.edrdg.org/edrdg/licence.html). Les versions françaises de JMdict et de Jitendex utilisent ces données. Les définitions françaises ont été complétées et révisées.
- **[Tatoeba](https://tatoeba.org/)** — Les phrases reprises de Tatoeba dans Jitendex sont créditées à leurs contributeurs sous [CC BY 2.0 FR](https://creativecommons.org/licenses/by/2.0/fr/). Les liens intégrés aux exemples français repris de Tatoeba permettent de retrouver les phrases et leurs auteurs.
- **Grammaire JP-FR** — Fiches générées avec Claude Code pour ce projet. Aucune licence de réutilisation distincte n’est précisée pour ces fiches.

### Chinois

**CFDICT+** combine deux sources, avec des traductions françaises complémentaires et des corrections réalisées avec l’aide de l’IA.

- **[CFDICT](https://chine.in/mandarin/dictionnaire/CFDICT/)** — © Chine Informations, projet lancé par David Houstin. [La présentation du projet](https://chine.in/cfdict.php) indique la licence [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/deed.fr).
- **[CC-CEDICT](https://www.mdbg.net/chinese/dictionary?lang=en&page=cc-cedict)** — © MDBG et contributeurs, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.fr).

L’en-tête du fichier U8 de CFDICT+ indique la licence CC BY-SA 4.0 pour la version enrichie.

### Réutilisation

Les adaptations des trois dictionnaires sont partagées dans les conditions des licences indiquées ci-dessus. Pour les redistribuer, conserve les crédits, les liens vers les licences et les mentions de modification. Si tu modifies des données sous CC BY-SA, respecte aussi les conditions de partage à l’identique de la licence applicable.

Les fichiers `index.json` des ZIP Yomitan contiennent les informations de version et les crédits disponibles. L’archive Jitendex contient aussi la licence de la police HanaMinA dans `jitendex/HanaMinA/LICENSE`.

Merci aux équipes et aux contributeurs de ces projets, ainsi qu’à toutes les personnes qui prennent le temps de signaler une erreur.
