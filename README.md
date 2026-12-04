# MemorIA

> Memoria externa permanente, local-first e amigable coa IA.

**MemorIA** é un sistema permanente de almacenamento externo: unha carpeta de ficheiros Markdown que calquera editor, sincronizador ou axente de IA pode ler e escribir, sen depender de ningunha aplicación concreta. As aplicacións son capas intercambiables; os ficheiros son o patrimonio.

[English](README.en.md) · [Instalación e infraestrutura](SETUP.md)

## Manifesto

1. A memoria non debe vivir nunha aplicación.
2. Un ficheiro de texto é a unidade mínima de liberdade.
3. A IA pode ler e escribir, pero a persoa cura.
4. Sincronizar é comodidade; o backup é supervivencia.
5. A estrutura mínima é a que permite comezar hoxe.
6. A organización emerxe do uso, non dunha taxonomía perfecta.
7. Se o sistema sobrevive a un cambio de aplicación, está ben deseñado.

## Que é e que non é

**É:**

- Unha convención de carpetas e ficheiros Markdown.
- Unha memoria externa permanente e lexible por persoas e máquinas.
- Un sistema local-first, consultable sen Internet.
- Unha infraestrutura opcional de sincronización, historial e backup.
- Unha base para que calquera editor ou axente de IA traballe cos teus ficheiros.

**Non é:**

- Unha aplicación.
- Unha base de datos propietaria.
- Un servizo na nube.
- Un sistema de sincronización.
- Un backup por si mesmo.
- Un substituto do pensamento ou da curación humana.

## Filosofía

- **Portabilidade:** Markdown, UTF-8 e formatos abertos ou amplamente compatibles.
- **Autonomía:** local-first e offline-first; os textos e as imaxes viven no teu disco.
- **Independencia de aplicacións:** Obsidian, Logseq, VS Code, Neovim, un editor de texto ou un axente de IA son clientes, non donos.
- **Durabilidade:** historial e copias de seguridade independentes, con probas de restauración.
- **Simplicidade:** carpetas pouco profundas, poucas regras e organización emerxente.
- **Lixeireza:** imaxes optimizadas; os orixinais gárdanse nun arquivo fotográfico independente.
- **IA como asistente:** contexto lexible, límites claros e revisión humana.
- **Privacidade por capas:** o material sensible sepárase e non se publica.
- **Interoperabilidade:** calquera ferramenta que entenda ficheiros pode participar.

A idea central é sinxela: **o coñecemento pertence aos ficheiros, non á aplicación que os abre**.

## Arquitectura por capas

| Capa | Responsabilidade | Exemplos |
|---|---|---|
| Datos | Markdown, imaxes, PDFs | sistema de ficheiros |
| Aplicación | editar, ler, buscar | Obsidian, VS Code, Logseq, Neovim, CLI |
| Sincronización | replicar entre dispositivos | Syncthing, Nextcloud, git-annex |
| Rede privada | conectar dispositivos | Tailscale, WireGuard |
| Historial | versionar cambios | Git |
| Backup | recuperar perdas | Restic, Borg |
| IA | resumir, buscar, propoñer ligazóns | axentes locais ou na nube |

```text
Editor / IA ─── ficheiros Markdown ─── Sincronización ─── Servidor
                                              │
                                              ├── Historial (opcional)
                                              └── Backup
```

As capas son substituíbles. Se mañá desaparece unha aplicación, a carpeta de Markdown segue aí.

### Mínimo viable

Unha carpeta, un editor de texto e esta estrutura:

```text
MemorIA/
├── 00-Inbox/
├── 01-Ideas/
├── 02-Zettelkasten/
└── HOME.md
```

Non fai falta servidor, sincronización, Git nin IA para comezar.

### Infraestructura completa

- Sincronización entre dispositivos.
- Rede privada.
- Historial Git.
- Backups independentes.
- Asistente de IA con acceso controlado aos ficheiros.

A infraestrutura detállase en [SETUP.md](SETUP.md).

## Estrutura xenérica

```text
MemorIA/
├── 00-Inbox/              # Captura GTD sen procesar
├── 01-Ideas/              # Notas fugaces, preguntas, xermolos
├── 02-Zettelkasten/       # Notas permanentes, atómicas e conectadas
├── 03-Personal/           # Dominio de exemplo
├── 04-Deportes/           # Dominio de exemplo
├── 05-.../                # Dominios propios do usuario
├── 90-Arquivo/            # Material inactivo
├── 99-Recursos/           # Imaxes, PDFs e adxuntos
├── HOME.md                # Mapa de entrada
├── README.md              # Filosofía e estrutura
├── SETUP.md               # Infraestrutura
└── AGENTS.md              # Regras para asistentes de IA
```

| Carpeta | Uso |
|---|---|
| `00-Inbox` | Todo entra aquí sen clasificar. Baleirar na revisión semanal. |
| `01-Ideas` | Notas fugaces, preguntas, posibilidades e proxectos incipientes. |
| `02-Zettelkasten` | Notas permanentes, unha idea por nota, con ligazóns e fontes. |
| `03-Personal` | Exemplo de dominio: saúde, familia, administración. |
| `04-Deportes` | Exemplo de dominio: adestramento, material, carreiras. |
| `05-...` | Dominios propios: libros, traballo, cociña, música, etc. |
| `90-Arquivo` | Material inactivo que non se borra. |
| `99-Recursos` | Imaxes, PDFs e outros adxuntos. |
| `HOME.md` | Mapa xeral e porta de entrada. |

Regras xerais:

- Máximo dous niveis de profundidade.
- Unha idea por ficheiro.
- Nomes descritivos e estables.
- Datas `YYYY-MM-DD` para notas datadas.
- Ligazóns relativas.
- Etiquetas para temas transversais; non unha carpeta por etiqueta.
- Arquivar antes ca borrar.

Engadir un dominio novo é tan simple como crear unha carpeta `05-Libros/`, engadir un `README.md` ou `HOME.md` dentro se fai falta e practicala desde `HOME.md`.

## GTD lite + Zettelkasten

### GTD lite

GTD (Getting Things Done) xestiona compromisos. En MemorIA non fai falta unha carpeta GTD separada:

| Práctica | Onde vive |
|---|---|
| Capturar | `00-Inbox` |
| Clarificar | `01-Ideas` |
| Proxectos e áreas | dominios do usuario (`03-...`, `04-...`, etc.) |
| Arquivar | `90-Arquivo` |
| Revisar | revisión semanal |

As carpetas de proxectos e dominios xa son GTD. As listas de próximas accións, “en espera” ou “algún día” poden ser notas con etiquetas e estados dentro de `01-Ideas` ou dos dominios.

### Zettelkasten

Zettelkasten desenvolve ideas. A práctica básica:

1. **Notas fugaces:** pensamentos rápidos en `01-Ideas`.
2. **Notas de lectura:** resumos de fontes, con `source` no frontmatter.
3. **Notas permanentes:** unha idea por nota, escrita coas túas palabras, en `02-Zettelkasten`.
4. **Ligazóns:** conecta notas relacionadas; as ligazóns son parte do valor.
5. **Mapas de contido:** notas índice que agrupan e orientan.

Unha nota permanente non é unha copia dun libro nin unha lista de tarefas. É unha idea propia, pequena, reutilizable e conectada.

### Como se combinan

- GTD decide **que facer**.
- Zettelkasten decide **que pensar e como conectalo**.
- `00-Inbox` captura.
- `01-Ideas` clarifica e incuba.
- `02-Zettelkasten` conserva e conecta.
- Os dominios conservan o contexto e os proxectos.
- `90-Arquivo` pecha ciclos.

## Fluxo de traballo

1. **Capturar** en `00-Inbox` sen pensar na organización.
2. **Clarificar** na revisión: tarefa, idea, referencia, arquivo.
3. **Promover** ideas a `02-Zettelkasten` ou a un dominio.
4. **Conectar** notas relacionadas.
5. **Expresar** o coñecemento en escritos, proxectos ou conversas.
6. **Arquivar** o que xa non está activo.

### Revisión semanal

- [ ] Baleirar `00-Inbox`.
- [ ] Revisar `01-Ideas`.
- [ ] Actualizar proxectos e próximas accións.
- [ ] Engadir ligazóns ás notas novas.
- [ ] Revisar notas permanentes sen conexións.
- [ ] Comprobar sincronización e backups.
- [ ] Arquivar o inactivo.

## Convencións amigables coa IA

MemorIA é amigable coa IA porque os seus ficheiros son lexibles, estables e contextualizados. Non porque dependa dun modelo concreto.

Regras:

- Markdown estándar, UTF-8, sen sintaxe exclusiva de plugins.
- Frontmatter mínimo e consistente:
  ```yaml
  ---
  title: ...
  created: YYYY-MM-DD
  tags: []
  source: ...
  status: ...
  ---
  ```
- Unha idea por nota.
- Nomes descritivos.
- Ligazóns relativas.
- `HOME.md` como mapa de contexto.
- `AGENTS.md` como contrato de convivencia coa IA.
- Fontes citadas e incerteza marcada.
- Separación entre notas propias, fontes e adxuntos.

Contrato resumido de [AGENTS.md](AGENTS.md):

- Le `README.md` e `HOME.md` antes de actuar.
- Non mover, renomear nin borrar sen confirmación.
- Conserva o frontmatter e as ligazóns.
- Usa `99-Recursos` para adxuntos.
- Non accedas a `03-Personal` sen permiso explícito.
- Cita fontes e non inventes.
- Fai cambios pequenos, revisables e explicables.

Exemplos de tarefas con IA:

- “Le `00-Inbox` e propón unha revisión semanal.”
- “Atopa notas de `02-Zettelkasten` sen ligazóns.”
- “Resume esta fonte nunha nota de lectura.”
- “Suxire ligazóns entre notas novas e existentes.”
- “Non borres nada; propón un diff.”

Non é necesario unha base de datos vectorial para comezar. Un bo índice, nomes claros e ferramentas como `rg` ou `fd` resolven a maioría dos casos.

## Durabilidade, privacidade e propiedade

- **Formatos abertos:** Markdown, UTF-8, imaxes WebP/PNG/JPEG e PDFs.
- **Historial:** Git é opcional pero recomendado.
- **Backups:** Restic ou Borg cun destino independente.
- **3-2-1:** tres copias, dous medios, unha fóra.
- **Probas de restauración:** un backup non verificado non é un backup.
- **Sincronización ≠ backup:** Syncthing replica; non protexe contra borrados ou corrupción.
- **Privacidade:** separa o material sensible, protexe os backups e non publiques repositorios persoais.
- **Historial Git:** pode conservar información eliminada; revisa antes de publicar.
- **Segredos:** fóra da bóveda.

A propiedade é unha consecuencia do deseño: se os datos son ficheiros locais e formatos abertos, non dependes da supervivencia dunha empresa ou dunha aplicación.

## Como empezar

1. Copia esta estrutura nunha carpeta local.
2. Edita [HOME.md](HOME.md) co teu mapa.
3. Abre a carpeta con calquera editor Markdown.
4. Captura durante unha semana en `00-Inbox`.
5. Fai a primeira revisión semanal.
6. Engade sincronización, Git e backups cando os necesites.

Se queres a infraestrutura completa, consulta [SETUP.md](SETUP.md).

## Orixe e inspiración

MemorIA naceu da práctica de migrar unha biblioteca persoal desde unha ferramenta propietaria a ficheiros Markdown. A experiencia confirmou tres ideas:

- Os datos deben sobrevivir ás aplicacións.
- A organización debe poder crecer sen renunciar á sinxeleza.
- A IA é máis útil cando os seus límites e o seu contexto son explícitos.

As referencias metodolóxicas principais son:

- **GTD:** David Allen, *Getting Things Done: The Art of Stress-Free Productivity* (2001; edición revisada 2015). Sitio oficial: <https://gettingthingsdone.com/>.
- **Zettelkasten:** Sönke Ahrens, *How to Take Smart Notes: One Simple Technique to Boost Writing, Learning and Thinking* (2017; segunda edición 2022).
- **Zettelkasten, fonte orixinal:** Niklas Luhmann, “Kommunikation mit Zettelkästen. Ein Erfahrungsbericht” (1981); tradución inglesa: “Communicating with Slip Boxes”, <https://luhmann.surrey.ac.uk/thinking/communicating-with-slip-boxes>.

Ferramentas de referencia: [Obsidian](https://obsidian.md/), [Syncthing](https://syncthing.net/), [Tailscale](https://tailscale.com/), [Git](https://git-scm.com/), [Restic](https://restic.net/) e [BorgBackup](https://borgbackup.readthedocs.io/).

As referencias son inspiración, non dependencias.

## Licenza

- Documentación: [CC BY-SA 4.0](LICENSE).
- Scripts futuros: [MIT](LICENSE-MIT).

---

**As aplicacións son substituíbles. O coñecemento é o patrimonio.**
