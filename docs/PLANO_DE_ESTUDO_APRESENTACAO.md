# Plano de estudo para apresentar o Kazux

O Kazux é um aplicativo de gestão financeira pessoal para iOS, desenvolvido em Flutter e Dart. Este guia organiza o estudo do TCC: o problema, uma demonstração no simulador e os trechos de código que explicam o funcionamento.

## 1. Apresentação e objetivo

**Tema:** desenvolvimento de um aplicativo móvel para auxiliar na gestão financeira pessoal.

**Motivação:** eu registrava minhas receitas e despesas no bloco de notas do celular. As anotações eram rápidas, mas eu precisava somar os valores à mão para entender onde gastei mais ou comparar os meses.

**Objetivo:** concentrar os registros e transformar os lançamentos em saldo, relatórios, metas e avisos de gastos.

**Metodologia:** trabalho aplicado. Comecei pelo levantamento de requisitos e pelo protótipo das telas, implementei o aplicativo por etapas e conferi os fluxos com dados de teste no simulador iOS e com testes automatizados.

## 2. O que mostrar no iPhone 16e

Use uma conta fictícia, com dados preparados, e mantenha o mesmo mês na maior parte da demonstração.

1. **Login e PIN:** mostre as duas etapas de acesso local e entre no painel.
2. **Início e transações:** registre uma receita e uma despesa. Aponte valor, data, conta e categoria. Diferencie saldo acumulado de entradas e saídas do mês.
3. **Parcelamento:** mostre uma despesa dividida em parcelas e avance o calendário para ver o lançamento seguinte.
4. **Relatórios:** alterne entre barras e pizza. Explique que os dois gráficos consultam as mesmas despesas agrupadas por categoria no mês selecionado.
5. **Metas, limites e avisos:** mostre uma meta com prazo e um limite mensal por categoria. Uma meta acompanha um valor guardado; o limite acompanha um valor gasto. Mostre o aviso na central do Kazux.
6. **Perfil e backup:** mostre onde o backup é conectado e a opção automática. Não restaure dados durante a demonstração, pois a restauração substitui a cópia financeira local.
7. **Assistente:** consulte uma informação do mesmo mês e confira o resultado no app. Se mostrar uma proposta de alteração, destaque a confirmação antes de salvar.

## 3. Onde está cada parte no código

| Parte | Arquivo | O que explicar |
|---|---|---|
| Entrada do app | [main.dart](../lib/main.dart) | Inicia o aplicativo e abre o fluxo inicial. |
| Painel e navegação | [tela_inicio.dart](../lib/telas/inicio/tela_inicio.dart) | Mantém a navegação do app e organiza os dados do mês. |
| Formulário de despesa ou receita | [tela_adicionar_transacao.dart](../lib/telas/transacoes/tela_adicionar_transacao.dart) | Valida os campos e monta os lançamentos. |
| SQLite | [servico_banco_dados.dart](../lib/servicos/servico_banco_dados.dart) | Abre o banco local, consulta e grava os registros do perfil. |
| Relatórios | [tela_relatorios.dart](../lib/telas/relatorios/tela_relatorios.dart) | Agrupa as despesas por categoria e troca o tipo de gráfico. |
| Backup | [servico_firebase.dart](../lib/servicos/servico_firebase.dart) e [servico_backup_automatico.dart](../lib/servicos/servico_backup_automatico.dart) | Autenticam o perfil, enviam e restauram o backup e gerenciam as tentativas de envio. |
| Assistente | [tela_assistente.dart](../lib/telas/assistente/tela_assistente.dart), [servico_assistente_ia.dart](../lib/servicos/servico_assistente_ia.dart) e [servidor_ia.dart](../servidor_ia/servidor_ia.dart) | Separam a interface da conversa, a preparação do resumo e a chamada à API da OpenAI. |
| Testes | [test](../test/) e [integration_test](../integration_test/) | Testes focados e fluxos completos. Fazem parte do projeto, mas não da execução normal do app. |

Para a banca, mostre o caminho **formulário → serviço do SQLite → relatório**. Depois, indique o serviço de backup e o da IA. Não é necessário abrir todos os arquivos.

### Como os bancos se relacionam

- **SQLite:** guarda os registros no próprio aparelho e atende às consultas locais. Os dados financeiros são associados ao perfil local.
- **Firebase Authentication:** autentica a conta que se conecta ao backup. A senha do Kazux pode ser solicitada durante a conexão; o PIN é para o acesso local.
- **Cloud Firestore:** recebe uma cópia separada por conta. O backup automático depende de estar ativado, com sessão válida e internet. O backup não guarda senha nem PIN do usuário.

### Como a IA funciona

1. A tela repassa a pergunta ao serviço do app, que monta um resumo financeiro do perfil ativo.
2. O servidor intermediário no Mac consulta a OpenAI. A chave fica no servidor, fora do aplicativo.
3. O aplicativo mostra a resposta. Se houver uma proposta de alteração, ela passa pela validação do app e só é executada depois da confirmação.

Prepare o servidor antes da banca e tenha uma captura de uma conversa fictícia como alternativa se a rede falhar. Consulte o [guia da IA](../GUIA_IA_OPENAI.md) e o [guia do Firebase](../CONFIGURAR_FIREBASE.md).

## 4. Ritmo para um ensaio de até 30 minutos

| Tempo | Parte |
|---|---|
| 00:00 a 04:30 | Apresentação pessoal, tema, motivo e objetivo |
| 04:30 a 07:00 | Metodologia e abertura do simulador |
| 07:00 a 21:00 | Demonstração do aplicativo |
| 21:00 a 26:00 | Estrutura do projeto e exemplos de código |
| 26:00 a 28:00 | Conclusão, agradecimento e perguntas |
| 28:00 a 30:00 | Folga para pausas e trocas de tela |

## 5. Perguntas rápidas

**Por que o Kazux tem dois bancos?** O SQLite é o banco principal do app e funciona sem internet. O Firestore permite manter uma cópia na nuvem.

**Qual é a diferença entre senha e PIN?** A senha identifica a conta; o PIN é uma segunda etapa de acesso local. Não é a senha do Firebase.

**A IA altera os dados sozinha?** Não. Ela pode sugerir uma alteração, mas a validação e a confirmação acontecem no próprio aplicativo.

**O que funciona sem internet?** O registro e a consulta dos dados locais. O envio do backup e a resposta da IA precisam de conexão.

**Como o app foi validado?** Com testes de lógica e de interface e com cenários de uso no simulador. A existência dos testes não é uma garantia de funcionamento em todo aparelho ou em toda condição.

**Conclusão:** o Kazux organizou em um único lugar uma rotina que antes dependia de anotações e cálculos manuais. A demonstração mostra como um lançamento é salvo, aparece no relatório e pode ser consultado no Assistente.

Para estudar a arguição de testes com mais detalhe, veja [Avaliação de teste de software](AVALIACAO_TESTE_SOFTWARE.md).
