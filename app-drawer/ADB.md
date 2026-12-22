# ADB e recuperação

Use [Platform Tools e ADB](https://developer.android.com/tools/adb) em uma sessão privada. Exemplos para shell POSIX e PowerShell em blocos separados quando necessário. O agente precisa conseguir executar comandos e inspecionar a interface. Não execute o guia como um script. Há decisões entre os comandos.

## Identifique o alvo

Execute `adb devices -l` e escolha somente o aparelho autorizado em estado `device`. Confirme que está livre e que nenhuma outra pessoa ou automação está usando a tela. Se estiver bloqueado, ocupado, offline ou não autorizado, pare a interação. Não reinicie o servidor, conecte outro transporte ou tente desbloquear.

Em PowerShell, use `$serial = 'SERIAL_CONFIRMADO'`. Em shell POSIX, use `serial='SERIAL_CONFIRMADO'`. Substitua o marcador localmente antes de prosseguir.

```sh
adb -s "$serial" shell getprop ro.product.model
adb -s "$serial" shell am get-current-user
adb -s "$serial" shell pm list users
```

Compare modelo, usuário atual e perfil pessoal permitido. Não presuma usuário 0. Se houver dúvida, não opere. Defina `$perfil = 'ID_CONFIRMADO'` no PowerShell ou `perfil='ID_CONFIRMADO'` em POSIX com o ID numérico verificado. O perfil em primeiro plano não autoriza pastas de trabalho ou espaços privados.

## Leia antes de agir

```sh
adb -s "$serial" shell cmd package resolve-activity --brief --user "$perfil" -a android.intent.action.MAIN -c android.intent.category.HOME
adb -s "$serial" shell cmd package query-activities --brief --user "$perfil" -a android.intent.action.MAIN -c android.intent.category.LAUNCHER
adb -s "$serial" shell pm list packages --user "$perfil"
adb -s "$serial" shell dumpsys window
```

Filtre a saída localmente. Compare a atividade HOME resolvida com a janela em foco, por exemplo `mCurrentFocus`, e com a tela. O inventário de [atividades e aliases](https://developer.android.com/guide/topics/manifest/activity-alias-element) é um conjunto de candidatos. Não prova posição, visibilidade ou número de atalhos. Se a ROM não oferecer um comando, confira `adb -s "$serial" shell cmd package help` e a interface. Selecione somente a aba pessoal. Preserve a incerteza.

Para uma captura em pasta privada, use um nome novo por etapa. Em POSIX, por exemplo, `adb -s "$serial" exec-out screencap -p > etapa-01.png` se o caminho estiver livre. No Windows, preserve os bytes do PNG com Python 3, evitando redirecionamento de binários em versões antigas do PowerShell.

```powershell
python -c "import subprocess,sys,pathlib; b=subprocess.check_output(['adb','-s',sys.argv[1],'exec-out','screencap','-p']); assert b.startswith(bytes.fromhex('89504e470d0a1a0a')); f=pathlib.Path(sys.argv[2]).open('xb'); f.write(b); f.close()" "$serial" etapa-01.png
```

Inspecione a imagem, dimensões, orientação e foco. Se a captura for protegida, ilegível ou mostrar outra tarefa, não envie gestos. Nunca publique capturas originais, saídas brutas ou inventários. Dados de uso são opcionais. Se autorizados, filtre localmente `adb -s "$serial" shell dumpsys usagestats` pelo usuário e intervalo corretos. Descarte agregados sem perfil confirmável. Não some períodos sobrepostos. Consulte os [limites das estatísticas de uso](https://developer.android.com/reference/android/app/usage/UsageStatsManager).

## Faça uma mudança por vez

1. Mapeie páginas e pastas por nome, posição, cor e lista ordenada. Registre o modo global e os widgets protegidos. Combine como voltar ao estado anterior. Uma captura é referência, não um backup restaurável.
2. Antes de cada gesto, confirme novamente serial, perfil, foco, tela livre e estado de origem. Comandos de entrada atingem a tela em primeiro plano. O seletor de perfil do inventário não protege contra um toque na tela errada.
3. Use `adb -s "$serial" shell input help` para verificar o suporte. Para abrir uma pasta use o formato `adb -s "$serial" shell input tap X Y`, substituindo X e Y pelo centro do alvo na captura em resolução original. Nunca use diretamente coordenadas de uma imagem redimensionada.
4. Para criar uma pasta, use a ação do launcher ou arraste um ícone sobre outro quando esse gesto estiver confirmado. Para mover, use uma posição livre ou a pasta identificada. Para ordenar, teste primeiro dois ícones na mesma pasta. O formato `adb -s "$serial" shell input draganddrop X1 Y1 X2 Y2 MS` depende do suporte local. Substitua posições e duração pelo gesto calibrado. Não atravesse áreas de remoção nem solte sobre um alvo incerto.
5. Para renomear ou alterar cor, abra o controle visível da pasta. Confirme o texto renderizado, especialmente acentos. Se a entrada disponível não reproduzir o idioma, preserve o nome anterior e registre a limitação. Respeite confirmações de [fixação de atalhos](https://developer.android.com/develop/ui/views/launch/shortcuts/creating-shortcuts).
6. Aguarde a estabilização e confira nova captura antes de continuar. Reabra a gaveta e a pasta ou retorne à página, confira ordem, prévia, cor, nome e vizinhos. Se o modo alfabético desfizer a ordem, não repita o gesto. Avalie a opção personalizada somente se autorizada e reversível.

## Interrompa e recupere

Mesmo com o mesmo launcher em foco, um arraste longo pode sair da gaveta e criar uma cópia na tela inicial. Confira a superfície de destino após cada gesto. Se houver cópia inesperada, confirme que a origem continua intacta e que a cópia não existia antes. Use somente a ação de remover da tela inicial, confira as duas superfícies e refaça o trajeto em etapas menores. Se a ação for ambígua, pare.

Se perder foco, conexão ou controle da sessão, suspenda os gestos. Em retorno autorizado, reconfirme o alvo e compare a tela com o último ponto verificado. Se uma ação já ocorreu, não a repita. Em conflito com edição alheia, preserve a edição e marque a pendência.

Para desfazer, percorra o registro em ordem inversa. Reponha apenas o que mudou nesta rodada enquanto o modo de ordenação ainda permitir. Restaure nomes, cores, posições e modo anterior. Retire apenas atalhos criados nesta rodada se a interface distinguir remoção de desinstalação. Se não houver reversão segura, pare e registre o estado exato. Confira as páginas após reabrir e devolva a tela ao ponto inicial quando seguro.

Nunca limpe dados do launcher, edite seu banco privado, desinstale, desative pacotes ou altere permissões para forçar uma organização. Não altere o estado de congelamento durante a organização.
