# Organizar apps no Android com ADB

Guia 1.1 para agentes de IA com acesso autorizado ao Android Debug Bridge. O objetivo é encontrar apps pela tarefa e reduzir o esforço para abrir os mais usados. Use em celulares e tablets, adaptando cada ação ao launcher, o aplicativo que controla a tela inicial e a gaveta.

**Comece pelo [checklist](CHECKLIST.md) e preencha uma cópia privada do [relatório](RELATORIO.md).** Siga o [roteiro ADB](ADB.md) para observar, alterar e conferir. Consulte [exemplos e testes](CENARIOS.md) ou o [módulo de energia](ENERGIA.md) quando necessário.

## 1. Delimite a rodada

### Quanto o agente deve perguntar?

A pessoa pode escolher ou mudar de modo durante a rodada. A configuração é opcional e vale apenas para as preferências. Nenhum modo concede autorização de edição nem substitui confirmações do Android.

| Modo | Comportamento |
|---|---|
| Direto | Reaproveite escolhas conhecidas. Para lacunas de baixo impacto, preserve idioma, grade, acessos e posições atuais. Registre as suposições. |
| Consultivo, padrão | Agrupe em uma pergunta curta apenas escolhas em aberto que mudem o resultado. Inclua sua recomendação e a opção de manter como está. |
| Com prévia | Mostre nomes, agrupamentos, destinos e mudanças de acesso. Aguarde a aprovação da proposta antes de editar. |

Exemplo de consulta opcional — “Posso manter o inglês, separar fotos de mensagens e deixar o dock intacto. Quer alterar o idioma, o nível de divisão ou algum acesso prioritário?” Adapte a pergunta ao que já foi decidido. Outras preferências possíveis são cores, mão de uso, posição dos atalhos, apps protegidos e uso de congelador. Evite um questionário obrigatório.

Sem resposta, preserve o que for incerto e avance nas partes independentes autorizadas. Nunca interprete silêncio como aprovação de uma prévia. O teste de reconhecimento continua separado da consulta de preferências.

Escolha primeira organização ou manutenção. Registre aparelho, perfil permitido, idioma das pastas, páginas e posições protegidas. Reutilize escolhas anteriores. A pessoa pode manter o idioma atual ou escolher outro. O idioma do Android e os nomes dos apps ficam intactos.

Exija ADB autorizado. Não exija root, Atlas, congelador ou mudança de launcher. Se o pedido for de análise, encerre com uma proposta. Antes de editar, registre o estado anterior e como restaurá-lo. Não toque em outros perfis, widgets, atalhos reservados ou dados de apps.

## 2. Descubra o que a interface permite

Inspecione o dispositivo pelo [roteiro ADB](ADB.md). Para cada recurso, registre disponível, ausente ou não verificado. Uma leitura incompleta não comprova ausência.

| Observação | Como adaptar |
|---|---|
| Gaveta com ordem personalizada | Teste uma mudança reversível. Verifique se fechar e reabrir preserva a prévia. |
| Ordem alfabética | Verifique se a ordem interna também é fixa. Antes de trocar o modo global, avalie o efeito nas páginas e a possibilidade de desfazer. Se for fixa, concentre a ordem visual na tela inicial. |
| Sem gaveta | Use páginas e pastas da tela inicial. Não remova um ícone como se fosse uma cópia descartável. |
| Sem pastas, cores ou prévias | Use os recursos que restam, como páginas, favoritos, busca, nomes ou posição. Marque cada teste impossível como inaplicável e explique. |
| Tablet, rotação ou barra de tarefas | Confira as orientações usadas e os acessos já existentes. Não copie coordenadas nem a grade de outro aparelho. |

## 3. Identifique cada entrada em toda execução

1. Percorra páginas, pastas e barra de favoritos. Registre cada entrada por aparelho, perfil, pacote e componente quando identificáveis, além do local. Diferencie atalhos de tarefas do ícone principal. Um pacote pode ter vários ícones.
2. Confronte as entradas com o inventário ADB. Separe instalados, ocultos, arquivados, congelados e casos desconhecidos. Registre visibilidade à parte. Um app ausente da gaveta pode continuar importante. Nunca abra um arquivado só para identificá-lo.
3. Descreva em um verbo o que a pessoa faz com cada app. Use o nome, ícone, pacote, informações locais e contexto. Pesquise na web **só quando houver dúvida** sobre identidade ou função. Prefira site do desenvolvedor, loja oficial ou repositório do projeto. Pesquise apenas termos públicos, sem enviar o inventário, nomes internos, capturas ou dados de uso.
4. Registre evidência e confiança. Se fontes discordarem ou o ícone não puder ser associado com segurança, preserve a entrada e indique como resolver. Sem catálogo permanente. Preferências do usuário podem ser reutilizadas.
5. Para apps multifuncionais, escolha onde a pessoa procuraria a tarefa naquele aparelho. Um organizador automático de arquivos pode pertencer a Arquivos, mesmo usando automação.

## 4. Desenhe a gaveta por tarefa

- Agrupe por finalidade. Tente completar “abro esta pasta para…”. Se precisar listar tarefas independentes, ensaie a divisão. Não imponha número fixo de pastas.
- Prefira quatro ou mais ícones visíveis. Aceite três se a função for clara, como Câmera, Galeria e Estúdio em Fotografia. Com um ou dois, procure uma categoria próxima. Se a união confundir, preserve a posição e registre a exceção para revisão. Nunca complete com um app alheio ou congelado invisível.
- Use nomes curtos e naturais no idioma escolhido. Verifique cortes e colisões. Use a mesma cor para pastas afins e mantenha nomes distinguíveis sem cor. Só proponha ocultar entradas auxiliares com alternativa conhecida e reversível. Confirme o efeito na tela inicial antes de aplicar.
- Observe uma pasta com mais entradas que a prévia, quando existir. Compare aberta e fechada para identificar quantos ícones aparecem e em qual ordem. Se a prévia for controlável, cubra primeiro as funções centrais com ícones distintos. Prefira ativos a arquivados e escolha os mais usados entre candidatos equivalentes. Ordene o restante pelo uso e deixe arquivados ao fim.
- Use a mesma janela por aparelho. Aberturas do sistema, automações, testes e duração em primeiro plano não medem diretamente toques na gaveta. Sem evidência comparável, mantenha a ordem anterior e, para novos empates, use o nome exibido e depois o componente. Não trate dados ausentes como zero.

## 5. Planeje a tela inicial pelo acesso

Liste as tarefas prioritárias. Conte gestos desde a página principal até acionar cada app, incluindo deslizes e toques. Registre esperas ou confirmações separadamente. Preserve widgets, páginas pessoais e favoritos escolhidos. Use os espaços livres ao alcance da mão para tarefas diárias e pastas por contexto para as demais. Confira duplicações intencionais antes de retirar qualquer atalho.

Compare os gestos por tarefa. Se um acesso prioritário piorar sem benefício acordado, revise a proposta. No tablet, considere barra de tarefas, orientação e modo de uso. Só a pessoa pode confirmar conforto físico.

### Extensão opcional para congeladores

Sem congelador, pule esta seção. Se houver, confira no gerenciador o estado do app e relacione seus atalhos com o inventário. Não deduza congelamento de uma ausência ou de um pacote desabilitado.

Para um app frequente sem acesso, procure no gerenciador a função de criar atalho para aquele app. No Atlas, use a opção de atalho do Freezer se disponível na versão instalada. Verifique se a ação abre o destino esperado. Peça a fixação uma única vez, deixando a confirmação do sistema para o usuário. Confira o resultado antes de qualquer nova tentativa. Sem suporte, mantenha o caminho pelo gerenciador e registre a limitação.

Preserve o congelamento durante o inventário. Um teste funcional exige autorização para abrir o app e verificar o retorno ao estado esperado conforme a política configurada. Registre separadamente presença, abertura e recuperação. Evite duplicar atalhos quando o ícone original reaparecer temporariamente.

## 6. Aplique e valide

Mostre as diferenças, o impacto e as exceções. Execute apenas o escopo autorizado, por pequenas etapas, seguindo [ADB e recuperação](ADB.md). Em manutenção, reavalie todas as entradas e mova apenas o necessário. Na troca exclusiva de idioma, preserve composição, posições, cores e ordem.

Na primeira organização de cada aparelho, mostre prévias sem nomes e peça à pessoa que diga o que espera encontrar. Repita para pastas criadas, divididas, fundidas, com finalidade alterada ou pelo menos metade da prévia substituída. Compare a resposta com as tarefas centrais registradas antes do teste. Se faltar uma, ajuste os representantes ou a divisão e repita só o caso afetado. Sem resposta, marque pendente. Uma simples tradução não exige repetir o teste.

Feche com o [checklist](CHECKLIST.md). A mesma entrada, preferências e evidências devem produzir a mesma proposta. Após aplicação bem-sucedida, uma segunda análise sem novidades deve propor zero movimentos. A [auditoria energética](ENERGIA.md) só ocorre quando solicitada.
