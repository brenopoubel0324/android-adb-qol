# Android ADB QoL

Guias para agentes de IA realizarem tarefas de uso diário no Android por ADB. Cada módulo explica como observar o aparelho, propor uma mudança, verificar o efeito e recuperar o estado anterior.

## Primeiro uso

1. Escolha um aparelho que você possa administrar. Use uma máquina de confiança com [Android Platform Tools](https://developer.android.com/tools/releases/platform-tools) e autorize a depuração apenas para ela.
2. Forneça ao agente o [guia de organização](app-drawer/README.md) e indique o escopo. Comece em leitura se quiser avaliar a proposta.
3. Guarde o [relatório](app-drawer/RELATORIO.md) e as evidências fora do repositório. Confira o [checklist](app-drawer/CHECKLIST.md) ao concluir.

> Exemplo de pedido — Revise minha gaveta e minha tela inicial por ADB. Confirme comigo as preferências antes de propor mudanças. Preserve meus widgets e apresente a proposta sem aplicá-la.

## Módulos disponíveis

| Guia | Resultado esperado | Limite |
|---|---|---|
| [Gaveta e tela inicial](app-drawer/README.md) | Pastas por tarefa, acessos prioritários e verificação após reabrir | Depende das funções do launcher |
| [Energia](app-drawer/ENERGIA.md) | Parecer opcional sobre atividade em segundo plano | Não altera políticas ou congela apps |

Os guias são documentos para execução assistida. Não há instalador, serviço residente ou executor automático. ADB é obrigatório. Root e gerenciadores de congelamento são opcionais e não são necessários ao fluxo básico. Se a tela não corresponder ao roteiro, interrompa os gestos e consulte a [recuperação](app-drawer/ADB.md).

## Inclusão de outros guias

Use uma pasta por tarefa. Documente objetivo, requisitos, limites, decisões opcionais, observação inicial, aplicação, teste de aceitação, reversão e um exemplo fictício. Só adicione um módulo ao índice quando houver material utilizável. Não inclua históricos pessoais, capturas reais, credenciais, serial ou exportações do aparelho.
