> 🇵🇹 [Início](pt-Home) · [Instalação](pt-Installation) · [Primeiros passos](pt-Getting-Started) · [Biblioteca](pt-Library) · [Impressoras](pt-Printers) · [Filamento](pt-Filament) · [Transferências](pt-Downloads) · [Inteligência artificial](pt-AI) · [Custos e gestão](pt-Costs-and-Management) · [Acesso remoto e móvel](pt-Remote-Access) · [Edição servidor](pt-Server-Edition) · [Definições e dados](pt-Settings-and-Data) · [Resolução de problemas](pt-Troubleshooting) · [Contribuir](pt-Contributing) · **Novidades**

# Novidades

As novidades de cada versão do Stellio (página gerada automaticamente a partir do changelog).

## v1.0.7

- Distintivo de progresso das impressoras oculto na página Impressoras e dentro da janela de uma impressora
- Aplicação Android refeita: endereço interno (rede local) e externo com mudança automática entre eles, ligação por código QR, câmara para as fotos de ficheiros concluídos e S.O.S Print
- O APK é compilado automaticamente no GitHub em cada versão quando foi alterado
- Foto no fim da impressão: tirada quando a impressão chega a 100 % (a peça ainda está na mesa), em todas as impressoras, em vez de alguns segundos após parar
- O selo de progresso da impressão fica logo à esquerda da seta «voltar ao topo» quando ela aparece, em todas as páginas (sem sobreposição)
- Seção «Pesagem e previsão»: o peso TigerTag serve só para prever a falta de estoque; só aparecem as bobinas prestes a acabar (as demais estão no inventário)
- macOS: se a porta 5000 estiver ocupada («Receptor AirPlay»), o Stellio escolhe automaticamente outra porta livre em vez de mostrar uma janela em branco
- Foto no fim da impressão: uma única foto (sem duplicado com a detecção por IA) e nunca marcada como «Falhou» automaticamente; um clique no selo da galeria permite escolher o resultado
- As impressoras adicionadas (tipo, modelo, estado — nunca nome, endereço ou chave) aparecem sempre na exportação de logs e nas issues do GitHub enviadas pelo Stellio
- «Meus G-codes»: novo botão para enviar um G-code diretamente ao slicer padrão (na lista e na ficha)
- AppImage Linux: compilada em uma base mais antiga (Ubuntu 22.04, glibc mais antiga) para funcionar em mais máquinas, e distribuída com arquivo .zsync / informações de atualização integradas (acompanhamento de versões, atualizações delta)
- AppImage: nome simplificado sem «linux» (Stellio-vX.Y.Z-x86_64.AppImage)
- Tema: agora segue o sistema e começa claro por padrão (escuro apenas se o sistema ou o usuário pedir)
- Servidor / LXC do Proxmox: proteções adicionadas (também aplicadas aos contentores existentes através do update-stellio): verificação automática a cada minuto (reinicia o Stellio se deixar de responder, reinicia a rede se o endereço IP se perder, liberta registos se o disco estiver quase cheio), serviço que nunca desiste de reiniciar, limites de CPU/RAM, registos limitados a 100 MB

## v1.0.6

- Nova tela «Gestão» para a parte financeira (orçamentos de clientes, contabilidade, estoque de peças), visível apenas quando as funções de custo, orçamentos e faturamento estão ativadas; as demais novidades estão em «Para imprimir em breve», no inventário de filamento e nas Configurações (Notificações push, Slicer)
- Ligação de acompanhamento para o cliente: consulta o orçamento e aceita ou recusa online; a aceitação cria a tarefa de impressão e mostra os seus dados de sinal (o Stellio não processa pagamentos)
- Exportação contabilística mensal: um ficheiro ZIP com o CSV dos documentos, os PDF das faturas e o resumo dos totais por mês
- Stock de peças acabadas com limite de alerta e reposição (tarefa de impressão manual ou automática)
- Distribuição inteligente: o Stellio sugere a melhor impressora para cada tarefa em espera (livre, material carregado, fila) e nunca inicia uma impressão
- Resumo diário ou semanal por notificação e push (tarefas concluídas, atrasos, energia, bobines, faturas, stock)
- Pesagem de bobines: peso restante TigerTag ou pesagem manual, consumo diário e data estimada de esgotamento
- Partilha de perfis de slicer: envio para outra instância Stellio emparelhada ou transferência do ficheiro original
- Correção: o botão «Baixar» de um G-code ligado a um arquivo agora também funciona no aplicativo do Windows
- Correção: a caixa «Foto no fim da impressão» (como a vigilância por IA e a tomada inteligente) volta a ser salva em impressoras Klipper, OctoPrint e PrusaLink
- Correção: timelapse mais confiável (imagem obtida mesmo sem URL de instantâneo ou ffmpeg, pequenas quedas de rede toleradas); o desconto da bobina lê o peso no G-code e avisa quando o peso do arquivo é desconhecido
- «Meus curtidos / Minhas criações»: verificação automática das contas conectadas a cada abertura do aplicativo de desktop e a cada 24 h nas edições de servidor
- Links de orçamento: sempre externos (nunca um endereço local); se o acesso remoto estiver desligado, a tela «Gestão» oferece ativá-lo com um clique

## v1.0.5

- Arquitetura: o main.py foi dividido em 14 módulos na pasta modules/ (impressão, tomada inteligente, timelapse, MQTT, notificações, partilha, acompanhamento de clientes, cópia de segurança, comentários, instâncias remotas, perfis de slicer, clientes, reciclagem, TigerTag, S.O.S Print), sem alteração de funcionamento
- Segurança: os ficheiros de código e configuração (.py, .sh, .yml, .db…) já não são acessíveis a partir do navegador
- Correção: ícone da tomada mal posicionado no cartão da impressora
- Spoolman: o Stellio deixou de escrever o consumo no Spoolman (a bobina era debitada duas vezes: ao enviar ao slicer e depois da impressão, pelo Spoolman)

## v1.0.4

- Tomada inteligente (Shelly, Tasmota, Home Assistant): o Stellio lê os watts durante a impressão e regista o consumo real (kWh) e o seu custo no histórico; a potência medida substitui depois a estimativa nos orçamentos. Nova janela «Consumo» (por impressora, por período) e watts em direto no cartão da impressora
- Câmara: foto automática no fim de cada impressão, adicionada à galeria do ficheiro
- Vigilância IA de falhas (Ollama de visão, 100 % local): alerta em caso de esparguete ou peça descolada, sem nunca parar a impressão automaticamente. Os tokens das tomadas são cifrados e nunca devolvidos ao navegador

## v1.0.3

- Painel: o widget «Contas externas» também funciona para contas de convidado (apenas ligado / não ligado, nunca credenciais)
- Os meus likes: os modelos do Creality Cloud mostram agora título e imagem sem ser preciso testar nas definições; um erro parcial (criações não encontradas) já não aparece quando existem modelos

## v1.0.2

- Janela «Escolher o destino» de «Os meus likes» e «As minhas criações»: mesma apresentação que a janela Transferir (lista de pastas, botão Criar uma pasta, botão Procurar)
- Novo modo daltónico (Definições > Acessibilidade): vermelho-verde ou azul-amarelo, para distinguir facilmente sucesso / aviso / erro
- Novo tamanho de texto (Definições > Acessibilidade): Normal, Grande ou Muito grande para pessoas com baixa visão
- 8 novas paletas de cores (vermelho, amarelo, lima, cinzento…) e a lista de paletas agora pode ser recolhida
- Imagem de fundo: escolha como é apresentada (preencher, imagem inteira, mosaico) e ajuste o tamanho e a posição
- Mais 9 paletas (preto e vermelho, preto e amarelo, cinzento e vermelho, prata…) e lista de paletas com deslocação
- Mais 4 paletas: preto e roxo, preto e laranja, cinzento e laranja, cinzento e roxo
- Atualização automática: uma versão publicada há menos de 10 minutos não é oferecida (exceto com «Procurar atualizações»)
- Miniaturas: por defeito usam a cor do tema; a opção «Cor das miniaturas manual» dá prioridade à cor escolhida. Paletas pretas mais escuras, preto e vermelho mais intenso
- Widgets «Stock de filamento baixo» e «A encomendar»: os filamentos pretos ou brancos ficam bem visíveis
- O ecrã de arranque usa as cores da paleta escolhida
- Miniaturas em pausa: o efeito de onda nos quadros em espera para
- Pausa das miniaturas: a geração pára mesmo (incluindo cartões visíveis) e as animações de espera são desligadas
- Painel: o texto dos widgets já não toca na barra de deslocação

## v1.0.1

- Demo e contas de convidado: «Procurar atualizações» e «Acerca de» mostram agora a versão instalada (em vez de «{{version}}» ou «A carregar…»)
- Demo: os widgets de administração do painel (MQTT / Home Assistant, atualizações, instâncias, cópias de segurança) ficam ocultos
- Janela «Escolher o destino» (Os meus likes / As minhas criações): corrigida a apresentação dos botões e ícones
- Transferências: o ficheiro aparece logo na biblioteca, sem esperar pela análise completa das fontes (útil com uma partilha de rede), e a barra de progresso indica o andamento da geração da miniatura

## v1.0.0

- «Os meus likes» e «As minhas criações»: o botão Transferir abre agora uma janela para escolher o destino (pasta de origem existente, nova pasta ou adicionar uma pasta de origem), em vez de uma mensagem a pedir para escolher uma antes. O mesmo para «Transferir tudo»
- MakerWorld: quando a sessão expirou ou é recusada, a mensagem indica-o claramente (com o código HTTP) e pede para iniciar sessão novamente, em vez de um simples «nenhum ficheiro 3D encontrado»
- Visualizador 3D: os volumes modificadores, as partes negativas e os suportes forçados/bloqueados dos ficheiros 3MF do Bambu Studio / Orca já não são mostrados como peças (acabaram-se as caixas ou cilindros esticados à volta do modelo)
- Contas de convidado: a mensagem de «só de leitura» só aparece logo após um clique, não por causa de um pedido automático em segundo plano

## v0.9.9

- Geração de miniaturas mais rápida: a renderização por software (sem GPU) agora é vetorizada com numpy, até 12× mais rápida em modelos grandes (330 000 faces), com resultado idêntico
- Novo bloco «Saúde do Stellio» em Definições → Diagnóstico: memória, fila de miniaturas, tarefas em curso, base de dados, disco, erros recentes, com alertas e cópia num clique
- Cancelamento alargado: a fila de miniaturas e a verificação de integridade podem agora ser paradas, com explicações nas janelas correspondentes
- Novo registo de operações (tecla J, paleta de comandos ou Definições → Diagnóstico): adicionar, mover, renomear, eliminar, converter e dividir, com anulação de uma renomeação, movimentação ou eliminação (a partir da reciclagem)
- Três novos widgets no painel: Saúde do Stellio, Reciclagem (restaura itens eliminados) e Novidades (texto no idioma da interface)
- Novos «Meus gostos» e «Minhas criações»: encontra os modelos que marcaste ou publicaste no MakerWorld e no Thingiverse, com miniatura, criador e ligação para o modelo. Uma secção por plataforma, visível só se a conta estiver ligada e tiver modelos; transferência com um clique ou de tudo o que falta na biblioteca
- Reciclagem completa: orçamentos, faturas, clientes, pedidos, projetos, bobinas e ficheiros eliminados deixam de ser apagados de imediato. Vão para a reciclagem (30 dias por predefinição, ajustável), onde pode restaurá-los ou eliminá-los definitivamente; surge um botão Anular logo após cada eliminação
- Aparência: 12 novas paletas de cores (Meia-noite, Oceano, Floresta, Crepúsculo, Rosa, Brasa, Nord, Papel, Menta, Céu, Lavanda, Cerejeira), um editor para personalizar cada cor da interface (fundos, texto, bordas, estados) e exportação/importação de temas
- Imagem de fundo personalizável (Definições → Aparência): escolha uma imagem e ajuste escurecimento, desfoque e opacidade dos painéis; as janelas continuam opacas
- Atalhos de teclado: J (registo), setas para percorrer a grelha da biblioteca, Enter para abrir o ficheiro selecionado
- Conjunto de testes automáticos adicionado ao repositório (pasta tests/, executado pelo GitHub Actions)

## v0.9.8

- Divisão das placas de um 3MF: a janela mostra agora o progresso (barra de progresso e «placa 3 de 6»); a divisão faz-se em segundo plano e continua a ser tudo ou nada
- Progresso adicionado às operações longas que não o tinham: conversão de vários ficheiros (barra de progresso e «2 / 5», no botão e numa notificação), adição de ficheiros por arrastar e largar, e importação de uma cópia de segurança (percentagem de envio, depois «Processando no servidor…»)
- Ficheiros com várias placas: o número de placas aparece agora na miniatura (junto ao ícone)
- A divisão das placas (nenhum ficheiro é mantido) e a conversão em lote (os ficheiros já convertidos são mantidos) podem agora ser canceladas com um botão «Cancelar»

## v0.9.7

- Miniaturas: um ficheiro cuja renderização excede o tempo limite já não é repetido em ciclo (mantinha a miniatura provisória, mas a verificação de cobertura voltava a colocá-lo na fila em cada passagem, com a mesma falha); os ficheiros de 20 MB ou mais são renderizados um de cada vez para que uma biblioteca grande não esgote a memória
- Miniaturas: a renderização por CPU (quando o OpenGL não está disponível) passa a executar-se uma de cada vez, porque várias renderizações simultâneas se atrasavam mutuamente (uma malha grande: 6 s sozinha, 109 s cada uma com seis em simultâneo) e excediam o tempo limite; a correção de normais, desnecessária para esta renderização, é ignorada (12 s poupados numa malha grande, imagem idêntica)

## v0.9.6

- Memória: as miniaturas cuja renderização excede o tempo limite já não se acumulam em segundo plano (continuavam a usar CPU e memória enquanto as seguintes começavam, o que podia esgotar a RAM em bibliotecas muito grandes de ficheiros pesados): passam a ser contadas, param sozinhas assim que possível e a geração aguarda que terminem antes de continuar

## v0.9.5

- Tema: agora segue por padrão o modo claro/escuro do sistema (inclusive na tela de criação de conta e login) e muda em tempo real com o sistema; a escolha Escuro/Claro continua nas configurações
- Idioma: no Windows/macOS, o Stellio inicia no idioma do sistema (ou no escolhido no instalador); o seletor de idioma sai da página de login e permanece nas configurações. O instalador do Windows também segue o idioma do sistema (EN, FR, DE, ES, IT, PT, JA)
- Demo pública somente leitura: STELLIO_DEMO=1 gera 12 modelos livres e abre a interface como convidado com um clique (guia docs/DEMO.md); README com GIF de demonstração e capturas por função

## v0.9.4

- Painel: a roda do rato agora desloca a página mesmo com o cursor sobre um widget (antes, na edição servidor/navegador, era preciso apontar para outro ponto da página para se poder deslocar)
- Textos em falta traduzidos: o campo «Endereço externo» das impressoras e as mensagens de envio para o slicer do PC aparecem agora no idioma escolhido, no Windows e na edição servidor (LXC)
- Acompanhamento do cliente: uma ligação pública por encomenda (em fila, a imprimir, pronta para levantar) para enviar ao seu cliente, com mensagem opcional; nenhum preço nem detalhe interno é exposto e a ligação revoga-se com um clique (botão de ligação na fila de encomendas); se o acesso remoto não estiver ativo, a janela propõe criar a ligação Cloudflare com um clique em vez de uma ligação por endereço IP
- Novo filtro «Imprimível aqui agora» na biblioteca: mantém apenas os ficheiros que cabem na mesa de pelo menos uma das suas impressoras e cujo peso cabe nas suas bobinas em stock ou no AMS
- Pesquisa por foto (botão de câmara na barra de pesquisa): encontre na sua biblioteca os modelos parecidos com uma foto, com um modelo de visão Ollama 100 % local; indexação em segundo plano, uma imagem de cada vez, com pausa e suspensa se faltar memória; modo suave por predefinição (em pausa enquanto utiliza o Stellio ou o processador está ocupado, metade dos núcleos, modelo descarregado da memória no fim), com opção «mais rápido»
- Inventário de filamento: a seção de inventário manual é ocultada quando desativada nas configurações
- Sobre: logo da TigerTag e botões de parceria alinhados ao estilo global
- Conversor: novos formatos de saída (STL ASCII, PLY, OFF, GLB) e origens STEP/STP/PLY/AMF realmente aceitas
- Página Reparo redesenhada (resumo, ferramentas, cartão de análise com progresso)
- Defeitos non-manifold detectados durante a geração de miniaturas e a análise em segundo plano
- Janela de filtros mais larga em várias colunas: tudo visível sem rolar

## v0.9.3

- Cartões de impressora: quando uma impressora está offline, um logótipo substitui o quadrado preto da câmara, os botões em direto (monitorização, atualizar) ficam ocultos e o cartão já não abre ao clicar; editar, manutenção e eliminar continuam disponíveis
- Definições de impressoras Klipper, OctoPrint e PrusaLink: novo campo «Endereço externo» (ex.: https://impressora.meudominio.com); o Stellio usa o endereço local quando responde e passa automaticamente para o externo caso contrário (estado, histórico, câmara)
- Impressoras Klipper: o tempo restante e o total estimado no início de uma impressão são agora realistas (ex.: 15 h para uma impressão de 4 h 20): o Stellio parte da estimativa do slicer e ajusta-se gradualmente ao progresso real
- Windows e todas as edições: a geração de miniaturas adapta-se dinamicamente à máquina sem bloquear o resto: menos renderizações em paralelo quando a memória aperta, pausa quando resta menos de 10 % de RAM livre (mínimo de 1 GB), um limite de memória próprio para o Stellio (25 % da RAM, de 1,5 a 6 GB) e libertação da memória não utilizada após cada renderização
- Miniaturas: novo botão de pausa / retomar junto à barra de progresso para parar ou retomar a geração a qualquer momento (as renderizações já iniciadas terminam; ao abrir um ficheiro a sua miniatura continua a ser gerada)
- Removido o botão «Sair da aplicação» do cabeçalho: o Stellio fecha-se com o X da janela

## v0.9.2

- Impressoras Klipper / Moonraker: o progresso mostrado passa a coincidir com o Mainsail (posição no ficheiro G-code) em vez do progresso baseado no tempo (M73); a diferença podia chegar a vários pontos (ex.: 27 % no Stellio contra 19 % no Mainsail)
- Edição servidor / LXC: uma análise grande (ex.: uma fonte SMB com ~2000 ficheiros) já não consegue sobrecarregar a máquina: são detetados os núcleos realmente atribuídos ao contentor (não os do anfitrião Proxmox), a geração de miniaturas é limitada em conformidade e desce para 1 quando a memória livre está quase esgotada, e o Stellio corre com prioridade baixa de CPU e disco
- Edição Proxmox (LXC): o script de instalação limita agora o serviço Stellio a 75 % da RAM (abrandamento progressivo, paragem a 85 %) e a 75 % do CPU do contentor; as miniaturas também fazem pausa quando a memória do contentor está quase esgotada, em vez de serem terminadas repetidamente pelo kernel (OOM)

## v0.9.1

- Script do Proxmox: corrigido o erro «storage_type: command not found» ao escolher o armazenamento do contentor
- Primeira instalação: a janela «Novidades» já não aparece por cima da visita guiada; é mostrada depois (e não aparece numa biblioteca vazia, onde é substituída pelo convite para adicionar uma fonte)
- Edição de servidor (Proxmox, Docker, Raspberry Pi…): a definição «Arranque» (iniciar o Stellio com o Windows) já não é mostrada, pois só serve para a versão Windows
- Edição de servidor: «Enviar para o slicer» abre agora o ficheiro no slicer instalado no seu PC (OrcaSlicer, Bambu Studio, PrusaSlicer), incluindo ficheiros de uma fonte de rede (SMB); com outros slicers o ficheiro é transferido

## v0.9.0

- Projetos: clicar na imagem de uma peça na lista de ficheiros do projeto abre-a no visualizador 3D
- MQTT / Home Assistant: os sensores de bobina usam o ícone do Spoolman (bico de impressora 3D) e corrige-se um ícone inexistente
- Script do Proxmox: o disco do contêiner passa de 8 para 32 GB por padrão (evita disco cheio com miniaturas e cópias de segurança)
- Biblioteca: quando a fonte de um ficheiro não está disponível, a miniatura continua visível, mas bem mais escura (desde o carregamento da lista)
- Primeira utilização: após a visita guiada, se a biblioteca estiver vazia, uma janela convida a adicionar uma fonte ou ficheiros, com um botão «Adicionar» que abre a janela de adicionar fonte
- Fontes: a disponibilidade é agora verificada em duas etapas, primeiro a rede e depois a fonte (servidor, depois partilha), com reação imediata a desligações e religações e mostrando o último estado conhecido ao abrir, para que as miniaturas escureçam sem esperar por uma análise
- Visualizador: se a rede estiver em baixo ou a fonte indisponível, clicar na miniatura mostra uma janela com o motivo em vez de abrir o visualizador com erro, e o botão «Abrir no visualizador» fica oculto na janela de detalhes (clique direito)
- Biblioteca: quando uma fonte está inacessível durante a análise automática (rede em baixo, disco desligado, ligação perdida durante a análise), os seus ficheiros e miniaturas permanecem na biblioteca em vez de serem removidos
- Detalhes do ficheiro (clique direito): se a fonte estiver indisponível, o ficheiro deixa de ser analisado; é mostrado o motivo
- Novo: arquivo de G-code em cada projeto (sugestão do GitHub). Guarde G-code com definições precisas, por exemplo para peças técnicas ou protótipos em filamentos técnicos: material, bico, altura de camada, temperaturas, tempo e peso são lidos do ficheiro, com notas livres, transferência e eliminação
- Novo: menu Ações de um ficheiro > «Os meus G-code» para carregar os seus próprios G-code associados a esse ficheiro (definições lidas do ficheiro, notas, transferência, eliminação), mantidos mesmo com a fonte indisponível
- Novo widget «G-code» no painel: os G-code arquivados (de projetos e ficheiros) com as suas definições; um clique abre o detalhe com a mesma apresentação do clique direito num ficheiro, com a miniatura do ficheiro e o G-code

## v0.8.9

- Novo: MQTT / Home Assistant cria também um dispositivo «Stellio» (além das impressoras) com cerca de quarenta sensores: número de ficheiros (total, STL, 3MF, G-code, novos do mês), tamanho da biblioteca, favoritos, projetos, fontes, impressões (total, hoje, 7 e 30 dias, falhas, taxa de sucesso, horas), impressoras online ou a imprimir, bobinas, manutenções em falta, notificações por ler, custos, orçamentos pendentes, faturas por pagar e em atraso, clientes, encomendas, versão, tempo de atividade e tamanho da base de dados. Os sensores de custos, orçamentos e encomendas seguem o interruptor «Custos, orçamentos e faturação»
- Novo: o MQTT / Home Assistant ganha mais sensores. Por impressora: temperatura da câmara, camada atual e total, horas de impressão acumuladas, dias até à próxima manutenção, alertas «bobina quase vazia» e «desvio de impressão». Dispositivo Stellio: os mesmos alertas como sensores binários, uma entidade por bobina Spoolman, TigerTag ou manual (peso restante), próxima entrega, peças por imprimir, margem prevista e real, data da última cópia de segurança, atualização disponível (verificada a cada 6 h) e última versão

## v0.8.8

- Novo: secção «Custos, orçamentos e faturação» nas definições, que agrupa tarifas de impressão, orçamentos e SMTP, com um interruptor geral: desativado, oculta-se tudo o que diz respeito a custos, orçamentos, faturas, clientes e encomendas (menus de ações, fichas, projetos, histórico, estatísticas, painel). Os dados são mantidos
- Novo: verificação e escolha da bobina ao enviar para o slicer. A janela de envio lista todo o inventário (Spoolman, TigerTag, manual, AMS) com a quantidade restante e um indicador suficiente / insuficiente; a bobina escolhida é atribuída ao ficheiro e, se não chegar, o envio pede confirmação indicando o que falta; o envio em grupo também permite escolher a bobina ficheiro a ficheiro, com verificação da quantidade acumulada
- Novo: margem real nas encomendas. Cada encomenda criada a partir de um orçamento compara a margem prevista com a real até agora (horas de impressão medidas, peças falhadas como refugo, material), com um total na fila de encomendas
- Novo: fila de encomendas. Um orçamento marcado como «aceite» cria automaticamente uma tarefa de impressão (peça, quantidade, material) atribuída à impressora menos ocupada, com data de entrega prevista, contagem de peças impressas e avisos de atraso; avanço automático opcional a cada impressão concluída
- Novo: alertas proativos. Notificação (e push) quando uma bobina está quase vazia (limiar ajustável), quando a temperatura se desvia do alvo ou quando o progresso de uma impressão fica parado
- Novo: manutenção preditiva. Cada tarefa mostra a data estimada com base no teu ritmo real de impressão (horas por dia em 30 dias) e chega uma notificação 3 dias antes
- Novo: acompanhamento de pagamentos. Cada orçamento e fatura tem um estado (rascunho, enviado, aceite, pago, em atraso) e uma data de vencimento; o painel assinala as faturas em atraso com o valor a receber (notificação push opcional «Faturas em atraso»)
- Novo: livro de clientes. Fichas (contactos, NIF, notas), histórico e totais faturado / recebido / em dívida por cliente, importação do histórico de orçamentos, preenchimento automático e dados do cliente nos orçamentos e faturas
- Novo: envio de orçamentos e faturas por e-mail (servidor SMTP configurável nas definições, e-mail de teste) e exportação contabilística CSV (período e tipos de documento à escolha, compatível com Excel)
- Novo: faturas de adiantamento e notas de crédito. Pode emitir-se uma fatura de adiantamento (em % ou valor) a partir de um orçamento; a fatura final deduz os adiantamentos já faturados; pode emitir-se uma nota de crédito total ou parcial sobre qualquer fatura (numeração NC-AAAA-NNNN)
- MQTT: o botão de teste agora publica as entidades no Home Assistant, prefixo de descoberta configurável e aviso se o MQTT não estiver ativado/guardado

## v0.8.7

- Novo: impressoras Bambuddy. Adiciona uma impressora Bambu Lab gerida pelo teu servidor Bambuddy (endereço, chave API, escolhe a impressora na lista): estado, progresso, temperaturas, nome do ficheiro, câmara e timelapse disponíveis no Stellio
- Novo: previsão de consumo de filamento. O inventário estima quantos dias dura cada bobina ao ritmo das tuas impressões recentes e o widget «Por encomendar» avisa antes de acabar (limiar em dias ajustável nas definições de stock baixo)
- Novo: integração MQTT / Home Assistant. O Stellio publica o estado das tuas impressoras (estado, progresso, tempo restante, temperaturas, ficheiro) no teu broker MQTT e declara automaticamente as entidades no Home Assistant; inclui eventos de impressão concluída e falhada (Definições › MQTT / Home Assistant) (edição servidor: Raspberry Pi, Proxmox, Linux)
- Novo: coleções inteligentes na biblioteca. Etiquetas com contador em direto (adicionados esta semana, nunca impressos, já bem-sucedidos, a repetir, rápidos, grandes projetos) filtram a biblioteca com um clique, ao lado dos teus filtros guardados
- Melhoria: as janelas que contêm um formulário já não fecham ao clicar fora, para não perderes o que estavas a escrever (a cruz, Cancelar e Esc continuam a funcionar)
- Correção: na janela de cálculo de custos, a etiqueta «Preço da eletricidade» já não mostra a unidade duplicada e os campos de preço e potência ficam alinhados à mesma altura
- Melhoria: ao clicar num orçamento (painel ou histórico de orçamentos) abre-se diretamente o seu PDF numa janela de pré-visualização, com um botão para o transferir
- Melhoria: as duas colunas da página de Definições estão equilibradas, com o mesmo número de secções à esquerda e à direita
- Novo: dois widgets no painel. «Timelapses» lista os últimos timelapses (um clique abre o vídeo) e «MQTT / Home Assistant» (edição servidor) mostra o estado da ligação ao broker; ao clicar, vês as entidades visíveis no Home Assistant com os seus valores e topics
- Orçamentos: desconto (em % ou valor), edição de orçamentos existentes e criação de uma fatura definitiva numerada a partir de um orçamento
- Orçamentos: PDF bloqueado contra alterações, caixa «De acordo» e campo de assinatura do cliente
- Orçamentos: cópia de texto desativada no PDF, condições gerais na página 2 (texto predefinido em 8 idiomas, editável nas Definições)
- Orçamentos: abrir um orçamento a partir do painel já não pede código (pré-visualização sem cifra; o PDF descarregado continua bloqueado)

## v0.8.6

- Novo: timelapse automático. Ativa-o nas definições de uma impressora: o Stellio tira fotos com a câmara durante a impressão e cria um vídeo MP4 no fim (lista, reprodução, transferência e eliminação a partir da página Impressoras; intervalo ajustável, requer ffmpeg)
- Novo: ligações de partilha só de leitura. No modo oficina, cria uma ligação secreta para uma página sem conta que mostra o estado das impressoras (progresso, tempo restante, temperaturas, nomes de ficheiros opcionais), revogável a qualquer momento
- Novo: alertas de desvio de qualidade. O painel assinala quando a taxa de falhas de uma impressora, material ou perfil aumenta claramente nos últimos 30 dias
- Correção: o modelo Bambu Lab escolhido ao adicionar uma impressora é agora guardado corretamente (a câmara das X1/X2/P2/H2 usava por engano o modo da A1)

## v0.8.5

- Painel: ao clicar em «Atualização disponível» abre-se diretamente a janela de atualização (em vez das Definições)
- Envio para o slicer: a verificação antes da impressão indica agora se a peça cabe na mesa (e em que outras impressoras cabe, se for demasiado grande) ou avisa que o volume de impressão não está indicado
- Impressoras: o volume de impressão é sugerido automaticamente com base no modelo (Bambu, Creality, Prusa, Elegoo, FlashForge…) e continua editável
- Histórico: novo botão para criar um relatório de impressão partilhável (imagem PNG com miniatura, duração, filamento, impressora e custo opcional) para transferir ou copiar
- Novo «Modo oficina»: ecrã completo das impressoras (progresso, tempo restante, temperaturas) pensado para tablet e telemóvel, mantém o ecrã ligado e abre também com #workshop

## v0.8.4

- Adicionar impressora: a verificação de compatibilidade está atualizada (Bambu X2D/P2S/H2, Elegoo Centauri Carbon 1 e 2 e resinas Saturn/Mars, FlashForge 5M/5M Pro/AD5X, Creality K1/K2/Ender-3 V3/Hi são reconhecidas como compatíveis e escolhem o tipo certo)
- Adicionar impressora: o rótulo da Bambu Lab no seletor de tipo agora lista todas as famílias compatíveis (X1, X2D, P1, P2S, A1, H2)
- Biblioteca: o selo «Novo» dos arquivos recentes agora está traduzido para todos os idiomas
- Documentação: os README (8 idiomas) mostram mais capturas das funções principais e listam as marcas e modelos de impressoras compatíveis
- Inventários (Spoolman / manual / TigerTag): cada secção pode ser recolhida como nas Definições e o estado é memorizado

## v0.8.3

- Definições: nova opção «Desempenho das miniaturas» (Automático / Económico / Normal / Rápido) para escolher quantas miniaturas são desenhadas ao mesmo tempo; em automático, uma máquina modesta desenha apenas uma de cada vez e uma regeneração grande é espalhada no tempo
- Miniaturas: o indicador de progresso está traduzido («Miniaturas: 120/800 · pendentes: 680»), mostra o número de renders simultâneos e reinicia a cada atualização
- Miniaturas de 3MF multicoloridos: leitura mais rápida das cores pintadas
- Miniaturas: os modelos muito detalhados (flocos de neve, peças vazadas ou planas, até 400 000 triângulos) já não são deformados em estilhaços; os 3MF enormes (dezenas de MB de malha) usam as pré-visualizações de placas do slicer, instantâneas e fiéis; as miniaturas afetadas são regeneradas automaticamente
- Correção: durante a geração de miniaturas, a biblioteca já não desaparece com «Erro de ligação» (leitura protegida da cache, lista mantida no ecrã, nova tentativa automática)
- Miniaturas em rede (SMB): cópia muito mais rápida em blocos grandes, no máximo 2 leituras simultâneas para não saturar o NAS, pausa automática de um servidor inacessível e uma mensagem de erro clara (em vez de «expected str, bytes or os.PathLike object, not NoneType»)
- Miniaturas 3MF: o fundo branco das pré-visualizações do slicer é removido (objeto recortado sobre o fundo escuro) e as que mostram a mesa quadriculada são descartadas em favor da renderização 3D com as cores do arquivo; as miniaturas afetadas, incluindo as de rede, são regeneradas automaticamente
- Miniaturas 3MF do PrusaSlicer: a pré-visualização do slicer com a mesa quadriculada já não é usada; a peça é renderizada em 3D como um STL (malha completa, cor do filamento do arquivo); as miniaturas afetadas são regeneradas automaticamente
- Miniaturas 3MF do PrusaSlicer: um arquivo cujos filamentos têm todos a mesma cor é renderizado como peça de cor única (malha completa) em vez de um render multicolorido simplificado; 3MF multicoloridos mantêm mais triângulos. Console: avisos de rede SMB inofensivos ocultados, constantes de diálogos do pywebview atualizadas
- Definições › Tarifas de impressão: a margem de preço (%) volta a poder ser definida uma só vez; é o valor predefinido da calculadora de custos e dos orçamentos
- Histórico de impressão: o preço de venda (custo + margem) é mostrado junto ao custo quando há uma margem definida; as estatísticas e os relatórios continuam baseados no custo real
- Windows: um ícone do Stellio aparece junto ao relógio enquanto o Stellio está em execução (clique = abrir, clique direito = Abrir / Sair); versão portátil: a pasta do navegador integrado é verificada antes de abrir e o detalhe do erro é escrito nos registos se a janela não abrir

🔗 [GitHub Releases](https://github.com/stellio-app/stellio/releases)

---
<sub>🌍 [🇫🇷 Français](fr-Changelog) · [🇬🇧 English](en-Changelog) · [🇩🇪 Deutsch](de-Changelog) · [🇪🇸 Español](es-Changelog) · [🇮🇹 Italiano](it-Changelog) · [🇨🇳 中文](zh-Changelog) · [🇯🇵 日本語](ja-Changelog) · [Todos os idiomas](Home)</sub>
