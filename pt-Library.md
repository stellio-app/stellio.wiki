> 🇵🇹 [Início](pt-Home) · [Instalação](pt-Installation) · [Primeiros passos](pt-Getting-Started) · [Guia passo a passo](pt-How-To) · **Biblioteca** · [Impressoras](pt-Printers) · [Filamento](pt-Filament) · [Transferências](pt-Downloads) · [Inteligência artificial](pt-AI) · [Custos e gestão](pt-Costs-and-Management) · [Acesso remoto e móvel](pt-Remote-Access) · [Edição servidor](pt-Server-Edition) · [Definições e dados](pt-Settings-and-Data) · [Resolução de problemas](pt-Troubleshooting) · [Contribuir](pt-Contributing) · [Novidades](pt-Changelog)

# Biblioteca

[![A biblioteca](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/pt/library.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/pt/library.png)

## Fontes e miniaturas
- Várias fontes: pastas locais, ficheiros, partilhas SMB/NFS.
- **Miniaturas 3D automáticas** (PyRender, ou um renderizador por CPU de recurso) com pré-visualização ampliada ao passar o rato.
- A geração **faz pausa assim que usa a aplicação** e retoma depois.
- Definição **Desempenho das miniaturas**: Automático / Eco / Normal / Rápido.
- Formatos: STL, 3MF (incluindo multiplaca e PrusaSlicer), OBJ, STEP/STP, PLY, AMF (convertidos para STL para os slicers que não os leem) e arquivos compactados (ZIP, RAR, 7z, TAR) que se podem explorar diretamente.

## Organizar
- **Etiquetas** coloridas, com etiquetagem automática por IA; etiquetar vários ficheiros com um clique.
- **Favoritos**, filtros avançados (tipo, tamanho, peso, estado de impressão), **filtros guardados**.
- Filtros de estado: «Enviado ao slicer», «Já impresso», «Já bem-sucedido», «Já falhado».
- **Filtro «Stock de filamento»**: mantém apenas os ficheiros imprimíveis com as bobinas que possui.
- A ordenação, a pesquisa e os filtros são **memorizados** ao reabrir a aplicação.
- Fila **«Imprimir em breve»**, reordenável e enviável ao slicer.
- **Renomeação em massa** (procurar/substituir, prefixo, sufixo, numeração) com pré-visualização.
- **Anular eliminações** (`Ctrl+Z`) graças a uma reciclagem temporária de 5 minutos; vale também para etiquetas, projetos e fontes.
- **Halo verde / vermelho** à volta da miniatura: verde para um ficheiro já impresso com sucesso, vermelho para uma impressão falhada (vistas galeria e detalhes).
- **Já impresso** (menu ⋯ de um ficheiro): registe à mão uma impressão feita noutro sítio — escolha a impressora, as definições (perfil do slicer) e a bobina, depois **Sucesso** ou **Falhou**. O ficheiro entra nos filtros «Já com sucesso» / «Já falhado» e a sua ficha (clique direito) mostra impressora, definições e bobina.
- Seleção rápida: `Shift+clique` para um intervalo, setas + `Enter`.
- **Deteção de duplicados** (exatos e de geometria semelhante).
- **Origem do modelo**: ligação de origem, autor, licença, notas, data de transferência.
- **Arrastar e largar** ficheiros 3D a partir do explorador, também através do navegador.

[![Halo verde (sucesso) e vermelho (falhou) nas miniaturas](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/pt/library-halo.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/pt/library-halo.png)

[![«Já impresso»: impressora, definições, bobina](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/pt/already-printed.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/pt/already-printed.png)

## Pesquisa
- Pesquisa clássica e **pesquisa semântica por IA** («procuro um suporte para…»), com as pesquisas recentes memorizadas.
- **Coleções inteligentes**.

## Projetos / montagens
Agrupe vários ficheiros para um mesmo objeto.
- 3MF **multiplaca**: ao adicioná-lo a um projeto, é dividido num 3MF por placa (6 placas = 6 ficheiros), guardados numa pasta oculta.
- Ação **«Dividir placas»** no menu ⋯ de um ficheiro.
- Cartão de projeto: clique na miniatura = visualizador 3D; o filtro «Todos / Em curso / Concluídos» é memorizado; **Custo do projeto** com um botão.

[![Projetos](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/pt/projects.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/pt/projects.png)

## Visualizador 3D e ferramentas
- **Visualizador 3D** (Three.js, funciona offline), navegação entre placas.
- **Disposição automática** na mesa (rectpack, ou silhueta real com shapely).
- **Reparação de malha** (trimesh + pymeshfix) com comparação antes/depois.
- **Conversor** STL ↔ 3MF ↔ OBJ.
- **Análise de imprimibilidade** (saliências) e **orientações sugeridas**.
- **Verificação de integridade** (ficheiros corrompidos ou em falta).
- **Estatísticas** detalhadas (formatos, plataformas, fiabilidade dos perfis).

[![O visualizador 3D](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/pt/viewer.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/pt/viewer.png)

## Histórico e fotos
- **Histórico** paginado por semanas, com avaliação sucesso/falha (que alimenta a IA), botões **Ver ficheiro** e **Reimprimir**, filtros por plataforma, resultado e datas.
- **Galeria de fotos** de impressão. A foto de fim de impressão é depois marcada como *Sucesso* ou *Falha* com um clique.
- **Os meus G-codes**: G-codes ligados a um ficheiro, transferência e botão **Abrir no slicer**.
- **Cópia de segurança** da biblioteca: ver [Definições e dados](pt-Settings-and-Data).

---
<sub>🌍 [🇫🇷 Français](fr-Library) · [🇬🇧 English](en-Library) · [🇩🇪 Deutsch](de-Library) · [🇪🇸 Español](es-Library) · [🇮🇹 Italiano](it-Library) · [🇨🇳 中文](zh-Library) · [🇯🇵 日本語](ja-Library) · [Todos os idiomas](Home)</sub>
