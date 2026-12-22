# Auditoria energética opcional

Execute somente mediante pedido próprio. Pode ser usada sem reorganizar a interface e sem congelador. A organização visual não exige coleta de bateria. Esta análise gera recomendações, sem aplicar congelamento ou alterar serviços.

## Decisão por aplicativo

1. Identifique qual tarefa precisa ocorrer com o app fechado. Inclua alertas, sincronização, widgets, alarmes, automações, acessórios e acessibilidade. Poucas aberturas não tornam a tarefa dispensável.
2. Reaproveite históricos do próprio aparelho. Com autorização e alvo confirmado pelo [roteiro ADB](ADB.md), consulte localmente `adb -s "$serial" shell dumpsys battery` e `adb -s "$serial" shell dumpsys batterystats`. Preserve o histórico. O estado instantâneo da bateria não mede o custo de um aplicativo.
3. Separe intervalos sem carregador, tela ligada, repouso e mídia com tela apagada. Anote datas, duração, sinal, temperatura e atividade relevante. Compare uso semelhante no mesmo aparelho. Não some janelas sobrepostas nem rateie totais sem evidência.
4. Cruze estimativas atribuíveis ao app com trabalho em segundo plano, rede, alarmes e bloqueios de suspensão. Considere serviços compartilhados. Tempo acordado ou coincidência temporal isolada não comprova desperdício. Se só houver consumo total, identifique-o como do aparelho.
5. Registre a decisão e o que poderia mudá-la. Para avaliar uma intervenção futura autorizada, compare mais de uma janela equivalente com e sem a mudança. Inclua abertura, reconexão e sincronização adiada. Se houver mAh atribuíveis e duração válida, divida a soma dos mAh pela soma das horas. Informe a variação entre janelas, lacunas e perdas funcionais.

| Evidência | Recomendação |
|---|---|
| Entrega necessária em segundo plano | Manter ativa e investigar eventual excesso sem interromper a função. |
| Atividade recorrente atribuível e dispensável | Avaliar primeiro opções internas. Se houver congelador, considerar teste reversível com acesso alternativo. |
| App congelado perde função ou exige retomadas caras | Rever a política e comparar com o estado ativo em teste autorizado. |
| Dados insuficientes ou conflitantes | Preservar o estado e dizer qual observação falta. |

**Exemplo.** Um mensageiro pouco aberto pode entregar alertas críticos. Um editor usado diariamente pode dispensar atividade contínua. Ambos podem precisar de acesso rápido. A decisão de energia é independente da posição do ícone.

**Saída privada** — [app, tarefa, janelas, fonte, consumo estimado e unidade, incerteza, risco funcional, recomendação, acesso e teste de reversão]. Sem comparação válida, descreva uma hipótese. Consulte a [documentação do BatteryStats](https://developer.android.com/topic/performance/power/setup-battery-historian).
