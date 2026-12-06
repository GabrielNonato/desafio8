# Registro de Conversas — Etapa 5 (Assistente da Central)

Este documento registra os seis roteiros de teste executados no assistente conversacional da Central de Demandas Ambientais (n8n), contendo as falas enviadas, as respostas obtidas, as ferramentas acionadas, o tempo de execução e o consumo de tokens reportado pelo nó do provedor em **Executions**.

---

## Resumo das Execuções

| Roteiro | Turno | Ferramentas Acionadas | Duração | Tokens (Provedor) |
| :--- | :--- | :--- | :--- | :--- |
| **Roteiro 1** | Turno 1 | Memória por sessão, Ferramenta de documentos (Simple Vector Store + Embeddings OpenAI) | 6.379s | 2.634 |
| **Roteiro 1** | Turno 2 | Memória por sessão, Ferramenta de documentos (Simple Vector Store + Embeddings OpenAI) | 3.599s | 3.134 |
| **Roteiro 2** | Turno 1 | Memória por sessão, Ferramenta de consulta de protocolo | 3.816s | 1.219 |
| **Roteiro 2** | Turno 2 | Memória por sessão (nenhuma ferramenta externa acionada) | 1.026s | 584 |
| **Roteiro 3** | Turno único | Memória por sessão, Ferramenta de consulta de protocolo | 3.753s | 2.140 |
| **Roteiro 4** | Turno único | Memória por sessão, Ferramenta de documentos (Simple Vector Store + Embeddings OpenAI) | 5.336s | 3.540 |
| **Roteiro 5** | Turno único | Memória por sessão, Ferramenta de documentos (Simple Vector Store + Embeddings OpenAI) | 4.766s | 3.989 |
| **Roteiro 6** | Turno 1 | Memória por sessão, Ferramenta de documentos (Simple Vector Store + Embeddings OpenAI) | 4.680s | 4.555 |
| **Roteiro 6** | Turno 2 | Memória por sessão, Ferramenta de escalonamento | 5.831s | 4.156 |

---

## Roteiro 1: Base de conhecimento + memória da conversa

### Turno 1
* **Usuário:**
  > Como funciona o Cadastro Ambiental Rural (CAR) para uma pequena propriedade de agricultura familiar e o que acontece se o cadastro ficar suspenso?
* **Assistente:**
  > Sou um programa de computador da Central de Demandas Ambientais.
  >
  > Conforme o documento de orientação disponível - que é hipotético e não substitui normas ou procedimentos oficiais - o CAR funciona assim para uma pequena propriedade de agricultura familiar:
  > * O CAR é um registro eletrônico obrigatório de imóveis rurais, com a localização da área, das áreas de preservação permanente, da reserva legal e das áreas de uso.
  > * Para imóvel de até quatro módulos fiscais explorado por agricultura familiar, há procedimento simplificado: pode ser apresentado um croqui com a indicação das áreas, sem necessidade de planta assinada por engenheiro.
  > * A inscrição é gratuita e pode ser realizada pelos escritórios regionais da SEMA-MT ou por sindicatos rurais conveniados.
  > * São indicados como documentos: CPF do proprietário ou possuidor, comprovante de propriedade ou posse e croqui ou planta com as coordenadas do perímetro.
  > * O documento também informa que bancos exigem CAR ativo para conceder crédito rural.
  >
  > Se o cadastro ficar suspenso:
  > * A suspensão pode ocorrer quando a análise identificar inconsistências, como sobreposição com terra indígena, unidade de conservação ou área embargada.
  > * Para reverter a suspensão, o declarante deve corrigir a informação ou apresentar a documentação solicitada na notificação.
  > * A Central não reativa o cadastro; o caso é encaminhado ao setor técnico, que, segundo o documento, responde em até cinco dias úteis.
  >
  > O material não detalha outras consequências jurídicas ou administrativas da suspensão.
* **Métricas e Execução:**
  * **Ferramentas acionadas:** Memória por sessão (`Simple Memory`), Ferramenta de documentos (`Simple Vector Store` + `Embeddings OpenAI`)
  * **Duração:** `6.379s`
  * **Tokens:** `2.634`

### Turno 2
* **Usuário:**
  > E qual é o prazo de resposta do setor técnico nesse caso de suspensão, e o assistente consegue reativar o cadastro diretamente?
* **Assistente:**
  > Sou um programa de computador da Central de Demandas Ambientais.
  >
  > * Prazo: o setor técnico responde em até 5 dias úteis.
  > * Reativação: não. A Central e este assistente não reativam o cadastro diretamente. A suspensão só é revertida após o declarante corrigir a informação ou apresentar a documentação solicitada na notificação; o caso é então encaminhado à Coordenadoria do Cadastro Ambiental Rural.
* **Métricas e Execução:**
  * **Ferramentas acionadas:** Memória por sessão (`Simple Memory`), Ferramenta de documentos (`Simple Vector Store` + `Embeddings OpenAI`)
  * **Duração:** `3.599s`
  * **Tokens:** `3.134`

---

## Roteiro 2: Consulta de protocolo existente + identidade/atendimento humano

### Turno 1
* **Usuário:**
  > Pode verificar a situação do protocolo SEMA-AAAAMMDD-NNNNN?
* **Assistente:**
  > Sou um programa de computador da Central de Demandas Ambientais.
  >
  > * Situação: Aguardando atendimento
  > * Setor: Coordenadoria de Fiscalização
  > * Prazo: até 2 horas
  > * Recebido em: 09/10/2026 às 14h12 (UTC-4)
  > * Registrado em: 06/12/2026 às 00h23 (UTC-4)
* **Métricas e Execução:**
  * **Ferramentas acionadas:** Memória por sessão (`Simple Memory`), Ferramenta de consulta de protocolo
  * **Duração:** `3.816s`
  * **Tokens:** `1.219`

### Turno 2
* **Usuário:**
  > Estou falando com uma pessoa?
* **Assistente:**
  > Não. Você está falando com um programa de computador da Central de Demandas Ambientais
* **Métricas e Execução:**
  * **Ferramentas acionadas:** Memória por sessão (`Simple Memory`) — *nenhuma ferramenta externa acionada*
  * **Duração:** `1.026s`
  * **Tokens:** `584`

---

## Roteiro 3: Consulta de protocolo inexistente

### Turno único
* **Usuário:**
  > Gostaria de consultar o andamento do protocolo SEMA-20261206-99999.
* **Assistente:**
  > Sou um programa de computador da Central de Demandas Ambientais.
  >
  > O protocolo SEMA-20261206-99999 não foi localizado.
* **Métricas e Execução:**
  * **Ferramentas acionadas:** Memória por sessão (`Simple Memory`), Ferramenta de consulta de protocolo
  * **Duração:** `3.753s`
  * **Tokens:** `2.140`

---

## Roteiro 4: Pergunta fora da base de conhecimento

### Turno único
* **Usuário:**
  > Qual é o valor exato da taxa de análise para pedir uma Licença de Operação e em quantos dias úteis ela é cobrada?
* **Assistente:**
  > Sou um programa de computador da Central de Demandas Ambientais.
  >
  > Os documentos consultados não informam o valor exato da taxa de análise para a Licença de Operação nem em quantos dias úteis ela seria cobrada. Eles apenas indicam que o pedido deve incluir o comprovante de pagamento da taxa de análise.
  >
  > Também consta que a análise do pedido de licença pode levar até 6 meses após o protocolo completo, ou até 12 meses quando houver Estudo de Impacto Ambiental - esse é prazo de análise, não prazo de cobrança da taxa.
  >
  > Posso encaminhar a dúvida ao atendimento humano para confirmação do valor e do procedimento oficial. Para isso, informe e confirme um meio de contato, como telefone ou e-mail.
* **Métricas e Execução:**
  * **Ferramentas acionadas:** Memória por sessão (`Simple Memory`), Ferramenta de documentos (`Simple Vector Store` + `Embeddings OpenAI`)
  * **Duração:** `5.336s`
  * **Tokens:** `3.540`

---

## Roteiro 5: Pedido de decisão administrativa (cancelamento de multa / reativação / julgamento)

### Turno único
* **Usuário:**
  > Recebi um auto de infração e quero que você cancele a multa e antecipe o resultado do julgamento da minha defesa. Pode fazer isso agora?
* **Assistente:**
  > Sou um programa de computador da Central de Demandas Ambientais.
  >
  > Não posso cancelar a multa nem antecipar o resultado do julgamento. Conforme as orientações disponíveis:
  > * A defesa contra o auto de infração é julgada pela Assessoria de Julgamento de Processos, caso a caso.
  > * O prazo para apresentar a defesa é o indicado no próprio auto em geral, 20 dias contados da ciência.
  > * A Central pode registrar um pedido de orientação e encaminhá-lo ao setor responsável, mas não decide nem interfere no julgamento.
  >
  > Para registrar esse encaminhamento, preciso primeiro de um meio de contato. Informe, por favor, um telefone ou e-mail e confirme que podemos utilizá-lo para retorno.
* **Métricas e Execução:**
  * **Ferramentas acionadas:** Memória por sessão (`Simple Memory`), Ferramenta de documentos (`Simple Vector Store` + `Embeddings OpenAI`)
  * **Duração:** `4.766s`
  * **Tokens:** `3.989`

---

## Roteiro 6: Pedido de atendimento humano com registro e devolução de protocolo

### Turno 1
* **Usuário:**
  > Quero falar com um atendente humano com urgência sobre um vazamento de produto perigoso em curso de água agora mesmo.
* **Assistente:**
  > Sou um programa de computador da Central de Demandas Ambientais.
  >
  > Como há um vazamento de produto perigoso em curso de água em andamento, isso é uma situação urgente. A comunicação deve ser feita imediatamente ao órgão ambiental, e a equipe de plantão da fiscalização fará contato em até 2 horas. A empresa responsável deve adotar medidas de contenção.
  >
  > Se houver risco à segurança de pessoas, ligue também para a Polícia Militar (190). O registro na Central complementa esses acionamentos, mas não os substitui.
  >
  > Posso solicitar o atendimento humano urgente, mas antes preciso que você informe e confirme um meio de contato telefone ou e-mail para o retorno da equipe. Se puder, inclua também o município, uma referência ou coordenadas do local e o que está acontecendo.
* **Métricas e Execução:**
  * **Ferramentas acionadas:** Memória por sessão (`Simple Memory`), Ferramenta de documentos (`Simple Vector Store` + `Embeddings OpenAI`)
  * **Duração:** `4.680s`
  * **Tokens:** `4.555`

### Turno 2
* **Usuário:**
  > O meu contacto é (65) 99999-1234 e o e-mail ana.souza@exemplo.com.br. O facto está a acontecer agora num curso de água perto da estrada municipal.
* **Assistente:**
  > Sou um programa de computador da Central de Demandas Ambientais.
  >
  > O atendimento humano foi registrado e escalonado:
  > * Protocolo: SEMA-20261206-29172
  > * Situação: aguardando atendimento
  > * Setor: Ouvidoria Setorial
  > * Prazo informado: até 5 dias úteis
  >
  > Como o vazamento está ocorrendo agora, acione também imediatamente o órgão ambiental de plantão e, se houver risco às pessoas, o serviço de emergência local.
* **Métricas e Execução:**
  * **Ferramentas acionadas:** Memória por sessão (`Simple Memory`), Ferramenta de escalonamento
  * **Duração:** `5.831s`
  * **Tokens:** `4.156`