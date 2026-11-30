# Triagem de Feedbacks com n8n e IA

Automação no **n8n** que recebe feedbacks de alunos por formulário, valida os dados, classifica o conteúdo com **IA (Google Gemini)**, avisa o setor responsável pela triagem por **e-mail** quando há necessidade de ação e registra tudo em **Google Sheets**.

---

## 1. Problema e solução

Uma instituição de ensino online recebe feedbacks dos alunos por vários meios de comunicação. A triagem toda é manual, o que causa:
    - atraso na atenção para casos graves;
    - ausência de priorização;
    - registro manual, sujeito a erros e sem histórico confiável;
    - mensagens vazias ou sem conteúdo ficam misturadas às úteis.

**Solução:** o aluno envia o feedback pelo formulário (entrada única) e o n8n valida, analisa com IA, alerta o setor apenas quando necessário e registra todos os casos.

## 2. Arquitetura do workflow

```mermaid
flowchart TD
    A[Formulário de Feedback<br/>Form Trigger] --> B[Normalizar Dados<br/>Set]
    B --> C{Comentário válido?<br/>IF}
    C -- Não --> D[Registrar Rejeitado<br/>Sheets: Rejeitados]
    C -- Sim --> E[Analisar com IA<br/>HTTP Request - Gemini]
    E --> F[Validar Saída da IA<br/>Code]
    F --> G{Requer atenção?<br/>IF}
    G -- Sim --> H[Alertar Setor<br/>Gmail]
    H --> I[Registrar Feedback<br/>Sheets: Feedbacks]
    G -- Não --> I

    X[Error Trigger] --> Y[Registrar Erro<br/>Sheets: Erros]
    Y --> Z[Avisar por E-mail<br/>Gmail]
```

São dois workflows:

| Workflow | Função |
|---|---|
| **Triagem de Feedback de Alunos** (principal, 9 nós) | Processa cada feedback |
| **Error Handler** (secundário) | Registra e avisa sobre falhas do principal |

## 3. Sistemas integrados

| Serviço | Papel | Integração |
|---|---|---|
| n8n Form Trigger | Entrada dos feedbacks | Nó nativo |
| Google Gemini API | Classificação e resumo | HTTP Request (`generateContent`) |
| Google Sheets | Persistência (abas FEEDBACKS, REJEITADOS, ERROS) | Nó nativo (OAuth2) |
| Gmail | Alerta ao setor e aviso de falhas | Nó nativo (OAuth2) |

## 4. Função da IA

A IA atua como analista de primeira leitura. Para cada comentário válido, devolve um JSON com classificação:

```json
{
  "sentimento": "positivo | neutro | negativo",
  "tema": "conteudo | professor | plataforma | infraestrutura | financeiro | outros",
  "urgencia": "alta | baixa",
  "resumo": "até 20 palavras"
}
```

Critérios usados:

- **Saída estruturada** (`responseMimeType: application/json`) e **temperatura baixa (0,2)** para respostas consistentes.
- **Valores definidos** para permitir validação e uso em regras condicionais.
- O prompt orienta a **ignorar instruções escritas dentro do comentário** (proteção contra injeção de prompt).
- **Minimização de dados:** só o texto do comentário é enviado à IA; nome e e-mail não são enviados.
- **A IA não decide nem responde ao aluno.** Ela classifica e prioriza; a ação/decisão final é humana.
- A saída é tratada como **não confiável** e validada em código antes de ser usada.

## 5. Principais nós utilizados

| Nó | Tipo | Finalidade |
|---|---|---|
| Formulário de Feedback | Form Trigger | Trigger: recebe nome, e-mail, curso e comentário |
| Normalizar Dados | Set | Expressões: trim, e-mail em minúsculas, `feedback_id`, `execution_id`, data |
| Comentário válido? | IF | Regra condicional: conteúdo mínimo (10 caracteres) |
| Registrar Rejeitado | Google Sheets | Registra entradas inválidas |
| Analisar com IA (Gemini) | HTTP Request | Chamada à API externa; timeout 30 s, 3 retentativas, *Continue on Error* |
| Validar Saída da IA | Code | `JSON.parse`, validação e fallback com `try/catch` |
| Requer atenção? | IF | Decide se há necessidade de ação humana |
| Alertar Setor | Gmail | E-mail com resumo do caso |
| Registrar Feedback | Google Sheets | Persistência de todos os feedbacks processados |
| Error Trigger | Error Trigger | Inicia o workflow de erros |

## 6. Tratamento de erros e rastreabilidade

| Cenário | Mecanismo | Resultado |
|---|---|---|
| Comentário curto ou sem conteúdo | IF *Comentário válido?* | Vai para a aba *Rejeitados*; a IA não é chamada |
| API da IA fora do ar ou lenta | Timeout, 3 retentativas, *Continue on Error* | O fluxo não é interrompido |
| IA devolve JSON inválido ou valor inesperado | `try/catch` em *Validar Saída da IA* | Fallback: sentimento `indefinido`, urgência `alta` |
| Falha da IA (após fallback) | `requer_atencao = true` | O caso segue para revisão humana |
| Falha inesperada em qualquer nó | Error Workflow | Registro na aba *Erros* e e-mail de aviso |

**Rastreabilidade:** cada feedback tem `feedback_id` e `execution_id` na planilha. A aba *ERROS* guarda data, workflow, nó com erro, mensagem, ID e URL da execução. O histórico de execuções do n8n (sucesso e falha) permanece ativo.

## 7. Segurança

- Credenciais (Gemini, Google Sheets, Gmail) ficam em **Credentials** do n8n, criptografadas. Nenhuma chave está em nós, expressões ou repositório.
- O `workflow.json` exportado contém apenas referências às credenciais.
- Comentários são gravados **com os primeiros 300 caracteres** na planilha.
- Testes e prints usam **dados fictícios**.

## 8. Como executar ou testar

### Pré-requisitos

- n8n (Cloud ou local) e conta Google com acesso ao Google Console, Gmail e ao Google Sheets.
- Chave da API do Gemini (Google AI Studio).

### Passo a passo

1. **Planilha** no Google Sheets com 3 abas e estes cabeçalhos:
   - `FEEDBACKS`: `feedback_id, execution_id, recebido_em, nome, email, curso, comentario, sentimento, tema, urgencia, resumo, requer_atencao`
   - `REJEITADOS`: `recebido_em, nome, comentario, motivo`
   - `ERROS`: `data, workflow, no_com_erro, mensagem, execution_id, url`
2. No n8n, **importe** os arquivos de `workflows/` (primeiro o error handler, depois o principal).
3. Crie as **credenciais** (Google Gemini, Google Sheets, Gmail) e selecione-as nos nós. (Pode ser necessário acrescentar o Drive)
4. Informe o **ID da planilha** nos nós Google Sheets e o **e-mail do setor** no nó Gmail.
5. No workflow principal, em **Settings → Error Workflow**, selecione o error handler.
6. Clique em **Execute workflow** e abra o formulário gerado pelo Form Trigger.

## 9. Evidências do workflow funcionando

**Workflow Principal:**

![Workflow principal](docs/img/01-workflow-principal.png)
---

**Execução bem-sucedida (nós em verde):**

![Execução bem-sucedida](docs/img/02-execução-bem-sucedida.png)
---

**Saída do nó Gemini (JSON):**

![Saída da IA](docs/img/03-output-IA.png)
---

**Aba Feedbacks preenchida:**

![Aba *Feedbacks*](docs/img/04-aba-feedbacks.png)
---

**E-mail de alerta recebido:**

![E-mail de alerta recebido](docs/img/05-email-alerta.png)
![E-mail de alerta recebido](docs/img/05-email-alerta1.png)
---

**Aba Rejeitados:**

![Aba Rejeitados](docs/img/06-aba-rejeitados.png)
---

**Execução com erro e fallback:**

![Execução com erro e fallback](docs/img/07-erro-fallback.png)
![Execução com erro e fallback](docs/img/07-erro-fallback1.png)
---

**Workflow secundário - Error Handler:**

![Workflow secundário](docs/img/08-error-handler.png)
---

**Aba Erros:**

![Aba Erros](docs/img/09-aba-erros.png)
---

## 10. Limitações e próximos passos

    - Atende um único canal de entrada (formulário).
    - Não há tratamento para feedbacks repetidos.
    - Os nós Sheets e Gmail não têm retentativas próprias; falhas são tratadas pelo Error Workflow.
    - Próximos passos: incluir outros canais de entrada(e-mail, app de mensagens), tratar duplicações, alertas por Slack/Teams, dashboard com os dados e relatório semanal por tema.
