> 🇵🇹 [Início](pt-Home) · [Instalação](pt-Installation) · [Primeiros passos](pt-Getting-Started) · **Guia passo a passo** · [Biblioteca](pt-Library) · [Impressoras](pt-Printers) · [Filamento](pt-Filament) · [Transferências](pt-Downloads) · [Inteligência artificial](pt-AI) · [Custos e gestão](pt-Costs-and-Management) · [Acesso remoto e móvel](pt-Remote-Access) · [Edição servidor](pt-Server-Edition) · [Definições e dados](pt-Settings-and-Data) · [Resolução de problemas](pt-Troubleshooting) · [Contribuir](pt-Contributing) · [Novidades](pt-Changelog)

# Guia passo a passo

Cada funcionalidade do Stellio: **para que serve e como a usar**. Os detalhes técnicos estão nas outras páginas; aqui, pratica-se.

> 💡 Em toda a aplicação: `Ctrl+K` abre a **paleta de comandos** (ir a um sítio, lançar uma ação, encontrar um ficheiro, uma etiqueta, uma bobine) e `?` mostra os atalhos.

## Orientar-se no Stellio

| Menu | Para que serve |
|---|---|
| **Painel** | Impressões em curso, stock baixo, ficheiros recentes; widgets reordenáveis. |
| **Biblioteca** | Todos os seus modelos 3D, com miniaturas, etiquetas, filtros e pesquisa. |
| **Favoritos** | Os seus modelos preferidos, a um clique. |
| **Imprimir em breve** | A sua lista de espera de impressões, reordenável. |
| **Projetos** | Vários ficheiros agrupados para o mesmo objeto. |
| **Impressoras** | Acompanhamento em direto, envio, manutenção, peças de desgaste. |
| **Inventário de filamento** | As suas bobines, a previsão de esgotamento, a secagem. |
| **Histórico** | Cada impressão enviada, avaliada como sucesso ou falha. |
| **Galeria** | As fotos das suas impressões. |
| **Estatísticas** | Fiabilidade, consumo, formatos, relatórios. |
| **Gestão** | Custos, orçamentos de clientes, encomendas, contabilidade. |
| **Modo oficina** | Ecrã inteiro para tablet ou telemóvel. |
| **S.O.S Print** | Diagnóstico guiado de uma impressão falhada. |
| **Descarregar** | Obter modelos do Printables, MakerWorld, Thingiverse… |
| **Reparação** | Encontrar e reparar malhas danificadas. |
| **Conversor** | Passar de um formato 3D para outro. |
| **Duplicados** | Detetar ficheiros repetidos. |
| **Reciclagem** | Restaurar o que eliminou. |
| **Definições** | Aparência, slicer, IA, cópias de segurança, acesso remoto. |

## Adicionar e encontrar os meus ficheiros

1. Clique em **Adicionar uma fonte** (ou `Ctrl+K` e «Adicionar uma fonte») e escolha uma **pasta**, um ficheiro isolado ou uma partilha **SMB / NFS**. As pastas 3D encontradas no seu computador são sugeridas.
2. O Stellio analisa e cria as **miniaturas 3D** em segundo plano; a geração fica em pausa enquanto usa a aplicação.
3. Para encontrar um modelo: escreva na barra de **pesquisa** ou descreva-o em linguagem natural («um suporte para auscultadores») com a pesquisa por IA.
4. Arraste e largue ficheiros 3D do explorador para os adicionar diretamente.

💡 Os arquivos (ZIP, RAR, 7z, TAR) exploram-se sem os extrair.

## Organizar com etiquetas, favoritos e filtros

1. Abra o menu **⋯** de um ficheiro, ou selecione vários (`Shift+clique` para um intervalo) para agir em bloco.
2. Adicione **etiquetas** coloridas à mão ou deixe a IA propô-las; `T` abre o gestor de etiquetas.
3. Clique na estrela para tornar um modelo **favorito** (`F` abre os favoritos).
4. Combine **filtros** (tipo, tamanho, peso, estado de impressão, «Stock de filamento») e **guarde** o filtro para o reutilizar.
5. Para renomear muitos ficheiros: **Renomeação em massa** (procurar/substituir, prefixo, sufixo, numeração), com pré-visualização antes de confirmar.

## Ver e preparar um modelo em 3D

1. Clique na miniatura de um ficheiro: abre o **visualizador 3D** (funciona offline).
2. Rode e faça zoom; num 3MF multiplaca, passe de uma placa para outra.
3. Lance a **análise de imprimibilidade** (saliências): o Stellio sugere **orientações** recomendadas.
4. Use a **colocação automática** para dispor várias peças na mesa da impressora.
5. Envie o resultado para o slicer a partir do visualizador.

## Reparar uma malha danificada

1. Abra **Reparação**: o Stellio lista os ficheiros com buracos ou arestas abertas (a análise também é feita em segundo plano ao criar as miniaturas).
2. Escolha um ficheiro e lance a **reparação**; compare **antes / depois**.
3. O ficheiro é reparado no próprio local; fica uma cópia de segurança `.bak`, por precaução.

## Converter ficheiros

1. Abra o **Conversor** e escolha um ou vários ficheiros (STL, 3MF, OBJ, PLY, AMF, STEP).
2. Selecione o formato de saída: STL, 3MF, OBJ, PLY, OFF ou GLB.
3. Se necessário, assinale **Reparar automaticamente a malha** e **Eliminar o ficheiro original**.
4. Inicie. Uma conversão em lote pode ser cancelada a qualquer momento: os ficheiros já convertidos são mantidos.

## Arrumar: duplicados e reciclagem

1. Abra **Duplicados**: os ficheiros idênticos e os de **geometria semelhante** (o mesmo modelo renomeado ou reexportado) ficam agrupados.
2. Fique com o que quiser e elimine os outros.
3. Eliminou por engano? `Ctrl+Z` desfaz durante 5 minutos; a **Reciclagem** guarda os itens por mais tempo e permite restaurá-los ou eliminá-los definitivamente.

## Agrupar ficheiros em projetos

1. Abra **Projetos** e crie um projeto; adicione os ficheiros de um mesmo objeto (corpo, tampa, suportes…).
2. Um 3MF **multiplaca** adicionado a um projeto é dividido num 3MF por placa (também disponível: **Dividir as placas**, no menu ⋯).
3. Acompanhe o progresso («Em curso» / «Concluídos») e clique em **Custo do projeto** para orçamentar todo o conjunto.

## Descarregar modelos

1. Abra **Descarregar** (ou `Ctrl+N`) e cole a ligação de um modelo (Printables, MakerWorld, Thingiverse, Nexprint, Creality Cloud, Snapmaker Space).
2. Ligue uma vez a conta pedida (veja [Transferências](pt-Downloads)).
3. Escolha a **fonte** de destino: o ficheiro chega com a sua **origem** (ligação, autor, licença).
4. O Stellio verifica todos os dias se existe uma **nova versão** do modelo; **Os meus likes** e **As minhas criações** encontram os seus modelos nas contas ligadas.

## Ligar uma impressora

1. Abra **Impressoras → Adicionar**: a **deteção na rede** propõe as máquinas encontradas; caso contrário, introduza tipo, endereço e chave de acesso.
2. Indique o **volume de impressão** (X, Y, Z): o Stellio avisa antes do envio se uma peça for demasiado grande.
3. Se quiser, escolha o **slicer desta impressora** (1.0.8): é esse que abre para esta máquina.
4. Ative as opções úteis: **timelapse**, **foto de fim de impressão**, **vigilância por IA**, **tomada inteligente** (consumo real).

## Enviar um ficheiro para o slicer

1. A partir da biblioteca ou do visualizador, clique em **Enviar para o slicer**.
2. Na janela: veja a **estimativa** (peso, tempo), escolha a **impressora**, a **bobine** e o **perfil de definições**, ou deixe «Automático».
3. Leia as **verificações antes de imprimir**: bobine a secar, filamento abrasivo, volume excedido, material insuficiente.
4. Clique em **Enviar**: o ficheiro abre no slicer da impressora (ou no das Definições), com os perfis associados à máquina. A bobine é descontada se o tiver pedido.

💡 Para associar perfis a uma impressora, importe-os em Definições → Slicer.

## Preparar o que se segue: «Imprimir em breve»

1. No menu **⋯** de um ficheiro, escolha **Adicionar a imprimir em breve**.
2. Abra **Imprimir em breve**: arraste para **reordenar**.
3. Envie um item diretamente para o slicer ou retire-o da lista.

## Acompanhar uma impressão

1. No cartão da impressora: temperatura, progresso, **câmara em direto** e nome do ficheiro em curso.
2. Um **widget flutuante** mostra o progresso em todas as páginas.
3. O **sino** avisa-o (fim, falha, manutenção, stock baixo); ative as **notificações push** (ntfy, Telegram, Discord, webhook) para ser avisado com a janela fechada.
4. A 100 %, o Stellio tira a **foto final**: classifique-a como *Sucesso* ou *Falha* com um clique. O **timelapse** é montado automaticamente.

## Avaliar, reimprimir, encontrar as fotos

1. Abra o **Histórico**: filtre por plataforma, resultado ou datas.
2. Avalie cada impressão como **sucesso** ou **falha**: isso alimenta as recomendações e as estatísticas.
3. **Ver o ficheiro** ou **Reimprimir** como da última vez (mesmas definições).
4. Encontre as suas fotos na **Galeria**; **Os meus G-codes** guarda os G-codes associados a um ficheiro, com o botão **Abrir no slicer**.

## Acompanhar as minhas bobines

1. Abra o **Inventário de filamento**: adicione bobines à mão (ou importe Excel/CSV), ligue o **Spoolman**, o **TigerTag** ou o **OpenPrintTag**, ou procure uma bobine na **Open Filament Database**.
2. Ao enviar para o slicer, escolha a bobine: o Stellio **desconta** o consumo e verifica se sobra o suficiente.
3. Em **Pesagem e previsão**, pese uma bobine: o Stellio estima a sua **data de esgotamento** e avisa quando se aproxima.
4. Registe a **secagem** de uma bobine para acompanhar o seu estado; use **Comprar de novo** para abrir a loja do fabricante.

## Calcular um custo e fazer um orçamento

1. Abra a calculadora a partir de um ficheiro (**Custo**) ou de um projeto (**Custo do projeto**).
2. Verifique material, eletricidade, **desgaste da máquina**, **custos fixos**, **margem** e **quantidade**: o preço unitário e o total são mostrados.
3. Clique em **Gerar o orçamento (PDF)**: indique cliente e descrição. O PDF é guardado e encontra-se no widget **Orçamentos**.
4. Defina a margem predefinida em **Definições → Preços de impressão**.

## Gerir encomendas, clientes e faturas

1. Ative *Ativar as funções de custo, orçamento e faturação* nas Definições: o ecrã **Gestão** aparece.
2. Envie um orçamento ao cliente com a sua **ligação de acompanhamento**: pode aceitá-lo ou recusá-lo online; a aceitação cria a tarefa de impressão. **O Stellio não processa nenhum pagamento.**
3. Acompanhe a **fila de encomendas**, os pagamentos, as faturas de adiantamento e as notas de crédito; a **distribuição inteligente** propõe a impressora adequada sem nunca iniciar uma impressão.
4. Todos os meses, exporte a **contabilidade** (ZIP com CSV e PDF).

## Manter as minhas impressoras

1. No cartão de uma impressora, abra **Manutenção** e escolha a **marca**: são propostas tarefas recomendadas.
2. Adicione-as ao seu acompanhamento: passam a «por fazer» consoante as horas de impressão e os dias decorridos.
3. Registe as suas **peças de desgaste** (bicos, placas, correias) com limiar de alerta e as suas **calibrações** por filamento.

## Diagnosticar uma falha: S.O.S Print e IA

1. Abra o **S.O.S Print** e descreva o problema (foto possível).
2. Responda às perguntas, uma de cada vez (4 no máximo): o Stellio reduz as hipóteses e dá um **diagnóstico final**.
3. Para a IA local, instale o [Ollama](https://ollama.com/) e configure-o em **Definições → Inteligência artificial**. A **vigilância de falhas** avisa-o sem nunca parar a impressão.

## Usar o Stellio no telemóvel e à distância

1. Em **Definições → Acesso móvel**, leia o **código QR**: a biblioteca abre no seu telemóvel (instalável como uma aplicação).
2. Para a app **Android**, leia o código QR específico.
3. Fora de casa: ative o **acesso remoto** (Cloudflare Tunnel ou endereço personalizado) ou crie uma **ligação de partilha** temporária.
4. Partilhe só para leitura com uma **conta de convidado**.

## Cópia de segurança e restauro

1. Abra **Definições → Cópia de segurança e dados** e **exporte** os seus dados (.zip).
2. Programe **cópias de segurança automáticas**.
3. Para restaurar, **importe** o ficheiro .zip. Uma atualização do Stellio nunca toca nos seus dados.

## Atalhos que vale a pena conhecer

| Atalho | Ação |
|---|---|
| `Ctrl+K` | Paleta de comandos |
| `Ctrl+N` | Nova transferência |
| `Ctrl+Z` | Anular a última eliminação |
| `F` · `T` | Favoritos · gestor de etiquetas |
| `?` | Ajuda dos atalhos |

Lista completa: [Definições e dados](pt-Settings-and-Data).

---
<sub>🌍 [🇫🇷 Français](fr-How-To) · [🇬🇧 English](en-How-To) · [🇩🇪 Deutsch](de-How-To) · [🇪🇸 Español](es-How-To) · [🇮🇹 Italiano](it-How-To) · [🇨🇳 中文](zh-How-To) · [🇯🇵 日本語](ja-How-To) · [Todos os idiomas](Home)</sub>
