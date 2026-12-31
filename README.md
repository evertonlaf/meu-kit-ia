# Meu Kit de IA

Desafio de Projeto da [DIO](https://dio.me): monte o seu kit de IA para o dia a dia e delegue uma tarefa real, com você no comando.

O kit foi criado pelo Expert Bruno Lima com os prompts, templates, checklists e skills usados nas Aulas. Ele não é uma apostila: abra a pasta que resolve o seu problema, copie o modelo, adapte e use.

**Copie → adapte → teste → confira → melhore**

## Como Fazer o Desafio

Você não precisa instalar nada nem saber programar. Tudo acontece no navegador.

1. Clique em **Use this template**, depois em **Create a new repository**. Dê um nome simples, como `meu-kit-de-ia`, deixe **Public** e confirme.
2. Siga os passos abaixo com uma tarefa real da sua semana.
3. Preencha a seção [Minha Entrega](#minha-entrega) da sua cópia e entregue o link dela na DIO.

## Os Passos

1. **Escolha uma tarefa real.** Comece pelo trabalho que se repete na sua semana, como preparar uma reunião ou montar um relatório, e não pela ferramenta.
2. **Pegue um modelo.** Abra a pasta do kit que combina com a sua tarefa. Cada modelo tem um botão de copiar no canto.
3. **Adapte.** Troque o que está entre colchetes pelo seu contexto, objetivo, dados, limites e formato.
4. **Teste.** A primeira resposta é um ponto de partida. Ajuste até funcionar para a sua realidade.
5. **Delegue.** Com o [template de delegação](02-templates/03-delegacao.md), entregue a tarefa à IA. Peça o plano antes de ela começar, acompanhe e valide o resultado.
6. **Confira.** Provável não é o mesmo que verdadeiro. Revise com o [Pare, Confira, Use](03-checklists/01-pare-confira-use.md) antes de usar.

## O Que Tem no Kit

| Pasta | Para que serve |
|---|---|
| [01-prompts](01-prompts) | Pedidos prontos para adaptar: escrita, comunicação, pesquisa, comparação e preparação de reuniões |
| [02-templates](02-templates) | Estruturas para preencher: bom pedido, pesquisa e decisão, e delegação |
| [03-checklists](03-checklists) | Revisão de respostas, de textos e de tarefas delegadas |
| [04-skills](04-skills) | Como criar uma skill, e a Skill Preparador de Reuniões usada nas Aulas |
| [05-delegacao-e-automacao](05-delegacao-e-automacao) | Gatilhos de automação, supervisão e checkpoints |

## Os Frameworks das Aulas

- **Bom pedido:** contexto + instrução + objetivo + formato. Quanto menos a IA precisa adivinhar, melhor você consegue avaliar a resposta.
- **Pesquisa e decisão:** pergunta → pesquisa → critérios → comparação → você. Peça fontes quando precisar de informação externa. A decisão final é sua.
- **Segurança:** pare → confira → use. Valide fatos, números, datas, fontes e contexto.
- **Atalhos reutilizáveis:** criar → testar → ajustar → salvar. Separe as instruções fixas das informações que mudam a cada uso.
- **Delegação:** objetivo + contexto + recursos + limites + sucesso. Autonomia funciona melhor quando o resultado esperado está claro.
- **Supervisão:** definir → delegar → acompanhar → validar. Em tarefas maiores, confira o plano, acompanhe os checkpoints e valide o resultado.

> A IA pode ajudar você a escrever, pesquisar, organizar e executar. A responsabilidade pelo resultado continua sendo sua.

---

## Minha Entrega

Na sua cópia, abra este README, clique no lápis (**Edit this file**) e role até aqui. Troque cada frase em itálico pelo que você fez e cole o texto dentro dos blocos já prontos. Para pôr um print, é só colar a imagem com Ctrl+V. No fim, clique em **Commit changes**.

Nada de e-mail, nome de cliente, dado da empresa, senha ou informação pessoal nos textos e nos prints.

### Minha Tarefa Real

_Qual tarefa da sua semana você escolheu e por que ela vale a pena?_

### Meus Atalhos

_Conte quais modelos do kit você adaptou, o que ficou fixo e o que muda a cada uso._

```text
Quero delegar à IA uma tarefa real da minha semana: me preparar para as reuniões de segunda feira
Me ajude a escrever a delegação com objetivo, contexto, recursos, limites e critério de sucesso.
Faça perguntas sobre o que estiver faltando antes de sugerir qualquer texto.
Depois, aponte quais ações deveriam esperar a minha aprovação.
Importante: não quero uma resposta pronta para copiar, quero entender o processo e montar a minha
```

```text
Objetivo - uma reuniãode alinhamento tecnico, preciso saber o que fiz na semana anterior e o que ficou pendente das minhas atividades 
Contexto - sou dev e acompanho as reuniões, e preciso revisar uma hora antes da reunião q acorre as 10h
Recursos - vou enviar dois documentos txt com as atividades propostas e outro com as atividades concluidas
Limites -  não alterar nenhum dos documentos d as atividades propostas e outro com as atividades concluidas
Formato  - resumo e planilha em no maximo duas paginas
```

### Minha Delegação

```text
OBJETIVO
Preparar o meu material para a reunião de alinhamento técnico de segunda-feira, separando claramente o que foi concluído do que ficou pendente nas minhas atividades da semana anterior.

CONTEXTO
Sou desenvolvedor(a) e acompanho a reunião que acontece às 10h. Vou revisar esse material 1 hora antes (às 9h), então preciso de leitura rápida, objetiva e sem texto desnecessário.

RECURSOS
Vou fornecer dois arquivos .txt:
1. Atividades propostas da semana anterior
2. Atividades concluídas da semana anterior

Como processar:
- Filtre apenas os tickets em que o campo "responsável" seja igual a [SEU_NOME_OU_USUARIO]. Ignore tickets de outras pessoas.
- Cruze os dois arquivos usando o "ID do ticket" como chave.
- Para tickets pendentes, extraia do campo "obs": motivo da pendência, recurso necessário e previsão de entrega.

LIMITES
- Não altere, sobrescreva ou modifique nenhum dos dois arquivos .txt originais.
- Não crie novos arquivos: entregue tudo diretamente nesta resposta.
- Não invente, estime ou complete informações ausentes (se faltar motivo, recurso ou previsão em "obs", escreva "Não informado").
- Não assuma o status de casos ambíguos: se houver ticket apenas em "concluídas" (sem estar nas propostas), ID duplicado, ou campo "responsável" vazio/parecido com o meu nome, separe esses casos para minha validação.
- [Opcional: omita ou mascare dados sensíveis como credenciais, chaves ou dados de clientes, caso apareçam nos arquivos.]

CRITÉRIO DE SUCESSO
A entrega deve caber em no máximo 2 páginas (leitura de 5 minutos) e conter apenas:
1. Resumo executivo curto (total de tickets concluídos, total de pendentes e principais bloqueios/pendências com base no que está em "obs").
2. Uma única tabela com as colunas:
   | ID do ticket | Atividade | Status | Motivo da pendência | Recurso necessário | Previsão de entrega |
3. Lista curta de "Pontos para minha aprovação" (apenas se houver tickets ambíguos, dados faltantes em "obs" ou sugestão de prioridade para eu falar primeiro na reunião).

AÇÕES QUE EXIGEM MINHA APROVAÇÃO
- Validar qualquer ticket ambíguo ou sem correspondência clara entre os arquivos.
- Aprovar qualquer sugestão de prioridade/ordem de fala para a reunião.
- Nenhuma ação externa deve ser feita (não enviar mensagem ao time, não atualizar tickets em outros sistemas e não alterar agenda).
```

### O Plano da IA

_Cole o print do plano e conte o que você ajustou antes de a IA começar._
<img width="783" height="388" alt="image" src="https://github.com/user-attachments/assets/3d0d50e9-f34a-4ae1-8b36-02a643d394d5" />


### O Resultado

_Cole o print do resultado e conte como você conferiu antes de usar._
### depois q inclui os txt
1. Resumo executivo

Fontes analisadas (somente leitura): proposto.txt e concluido.txt.

Total proposto (Everton): 7 tickets (nenhum ticket extra apenas em concluido.txt)
Concluídos: 1 ticket (2026266 — Integração do BI com o RM-Totvs)
Pendentes: 6 tickets (2026265, 202653, 20265, 20266, 2026152 e 2026267)
Bloqueios / pendências com base em obs: Não informado — a coluna obs não existe em nenhum dos dois arquivos, então não há registro de motivo da pendência ou recurso necessário.

<img width="865" height="843" alt="image" src="https://github.com/user-attachments/assets/f4ab584b-d479-4882-a8d0-c88da5fcf5ae" />


3. Pontos para minha aprovação
Divergência no nome das colunas: o responsável veio na coluna case (assumi case = Everton como o filtro pedido; todos os registros dos dois arquivos têm Everton). Além disso, não há coluna obs — a previsão veio de datprevfim, e motivo/recurso ficaram como "Não informado".
Possíveis duplicidades de escopo (IDs diferentes, mesma descrição):
20265 e 20266 têm descrição e datprevfim idênticas (16/01/2026 18:00); 2026152 repete a mesma descrição com previsão diferente (28/01/2026 00:00).
2026267 (pendente) tem descrição e datprevfim idênticas ao 2026266 (concluído). Vale confirmar antes da reunião se são tickets/etapas distintos ou cadastro duplicado.
Informações externas faltantes: 202653 cita uma "imagem em anexo" que não está nos .txt, e você precisa completar manualmente motivo/recurso dos 6 pendentes caso queira levar isso às 10h.
Datas em datprevfim: todas as previsões dos arquivos são de janeiro/2026; confirme se os prazos continuam válidos ou se é necessário atualizá-los antes do alinhamento.
Sugestão de ordem de fala (para sua aprovação): 1) informar a conclusão de 2026266 e esclarecer 2026267; 2) seguir pelas pendências na ordem de datprevfim (2026265 → 202653 → trio do Cockpit 20265/20266/2026152).


### Como Foi para Você

_Conte em poucas linhas o que mudou no seu dia a dia._
O curso tem mudado minha maneira de enxergar a tecnologia e suas possibilidades. Tenho aprendido novas ferramentas e descoberto como a IA pode facilitar minhas tarefas do dia a dia, otimizar meu tempo e ajudar na resolução de problemas. Além disso, o curso tem aberto minha mente para novas tecnologias e despertado ainda mais minha vontade de aprender e evoluir.
