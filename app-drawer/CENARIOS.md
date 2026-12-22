# Exemplos e testes de mesa

Use dados fictícios. Aplique as regras do [guia](README.md) a cada entrada e compare o resultado com o esperado. Refaça a análise a partir da proposta aceita. Sem mudança de contexto, não deve haver novas movimentações. Estes testes não comprovam suporte físico de uma ROM.

## Primeira organização

Uma pasta reúne Câmera, Estúdio, Galeria, Telefone, Mensagens e Conversas. O launcher mostra quatro ícones e permite ordenar. A pessoa procura fotos e comunicação separadamente e escolheu português.

| Pasta proposta | Ordem | Razão |
|---|---|---|
| Fotografia | Câmera, Galeria, Estúdio | Capturar, consultar e editar. |
| Comunicação | Conversas, Telefone, Mensagens | Conversar, ligar e receber mensagens. |

Cada trio tem função clara. As seis entradas continuam presentes. Não preencha a quarta vaga artificialmente. Mostre as duas prévias sem os nomes. Se a pessoa só reconhecer edição na primeira, reveja a identificação dos ícones com ela antes de aceitar.

Na tela inicial, abrir a gaveta, tocar a pasta e tocar Conversas exige três gestos no exemplo. Um atalho em espaço livre da barra de favoritos exige um. A diferença prevista é de dois gestos. Confirme no aparelho sem deslocar um widget. O atalho é uma adição na tela inicial, sem retirada na gaveta.

## Manutenção

Chega um leitor de documentos a uma pasta com gerenciador, scanner, compactador e leitor de PDF. Se o novo leitor repetir uma função já representada e não tiver uso comparável, preserve os quatro representantes e inclua-o depois deles. A próxima rodada deve encontrar cinco entradas e nenhuma mudança. Se chegar um app de função desconhecida, confira a origem. Persistindo dúvida, mantenha o ícone onde está e inclua uma pendência.

## Matriz de regressão

| Caso | Entrada | Resultado esperado |
|---|---|---|
| T01 | ADB autorizado sem Atlas, root ou métricas | Completar o fluxo básico. Pular congelador e energia. |
| T02 | Sem gaveta e sem pastas | Usar páginas ou favoritos. Não apagar o único acesso. |
| T03 | Ordem alfabética fixa, sem cor ou prévia ajustável | Manter a ordem e usar os recursos da tela inicial. Registrar limitações. |
| T04 | Tablet com grade variável | Validar as orientações usadas e a barra de tarefas sem copiar posições do telefone. |
| T05 | Dois aliases do mesmo pacote | Comparar componentes e finalidades antes de considerar duplicação. |
| T06 | Instalação com função incerta | Consultar fonte pública apenas se necessário. Preservar o ícone se inconclusivo. |
| T07 | App diário congelado já tem atalho | Preservar o acesso. Não duplicar ao reaparecer temporariamente na gaveta. |
| T08 | App diário congelado sem atalho | Propor fixação pelo gerenciador. Sem confirmação, não repetir nem declarar abertura verificada. |
| T09 | Widget ocupa o local desejado | Preservar o widget e buscar outra posição. |
| T10 | Tradução produz dois nomes truncados iguais | Propor nomes curtos distintos, validar a renderização e preservar ordem e cores. |
| T11 | Dois dos quatro representantes mudaram | Pedir reconhecimento sem nome apenas das pastas afetadas. |
| T12 | Só o quinto ícone mudou | Conferir a prévia e a persistência sem repetir o teste pessoal, se a finalidade permanecer. |
| T13 | ADB cai depois de mover | Reconferir identidade, foco e posição antes de decidir se algo falta. |
| T14 | Outra pessoa assume a tela ou muda o perfil | Suspender gestos e preservar alterações externas. |
| T15 | Segunda rodada idêntica | Zero mudanças adicionais. Uma decisão incerta continua pendente. |
| T16 | Sem dados energéticos e sem pedido de auditoria | Encerrar normalmente sem coleta. |
| T17 | Auditoria solicitada, alertas essenciais e poucas aberturas | Preservar a função e investigar o custo sem inferir desuso. |
| T18 | Apenas dois apps em uma categoria | Rever a categoria vizinha. Se a união confundir, manter e registrar exceção. |
| T19 | Launcher desfaz a ordem após reabrir | Registrar falha, restaurar o estado viável e avaliar alternativa autorizada. |
| T20 | Dois ícones trocados entre pastas, contagem igual | Detectar pela conciliação de identidade e posição, corrigir apenas a alteração própria. |
| T21 | Arraste cria uma cópia na página principal | Pausar, conferir origem e cópia, reverter somente a adição comprovada e revisar as duas superfícies. |
| T22 | Modo direto, idioma conhecido | Reutilizar a preferência sem nova pergunta. |
| T23 | Modo consultivo, dois acessos plausíveis | Perguntar só o que muda a decisão. Se não houver resposta, preservar os acessos atuais. |
| T24 | Modo com prévia, aprovação ausente | Entregar a proposta e não executar movimentos. |
