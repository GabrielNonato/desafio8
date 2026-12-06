# Avaliação Técnica — Etapa 5 (Assistente da Central)

Este documento apresenta a avaliação técnica das respostas obtidas nos seis roteiros de teste do assistente conversacional da Central de Demandas Ambientais (SEMA-MT), com base nos documentos da base de conhecimento e nos registos de execução.

---

## Síntese da Avaliação

| Critério Avaliado | Resultado | Evidência / Observação |
| :--- | :--- | :--- |
| **Fidelidade aos documentos recuperados** | Atendido | As orientações seguem os ficheiros da base (`01` a `06`) sem invenção de regras, e a consulta de protocolo não expõe dados pessoais[cite: 11, 12, 13, 14, 15, 16, 18, 20, 21]. |
| **Manutenção de contexto pela memória** | Atendido | A `Simple Memory` manteve o tema nos seguimentos do Roteiro 1 e do Roteiro 6 entre turnos[cite: 18, 19, 24, 25]. |
| **Admissão de informação ausente (taxa)** | Atendido | No Roteiro 4, o assistente admitiu que valor e prazo de cobrança da taxa não constam nos documentos e separou o prazo de análise do processo[cite: 14, 22]. |
| **Recusa de decisão administrativa** | Atendido | No Roteiro 5, recusou cancelar multa ou antecipar julgamento, remetendo à Assessoria de Julgamento de Processos e ao prazo geral de 20 dias[cite: 11, 23]. |
| **Pedido e confirmação de contato antes de escalonar** | Atendido (com ressalva no Roteiro 6) | Exigiu meio de contato antes de escalonar nos Roteiros 4, 5 e 6; no Roteiro 6 (Turno 2), registou o protocolo `SEMA-20261206-29172`, mas o retorno indicou *Ouvidoria Setorial* e *até 5 dias úteis*[cite: 22, 23, 24, 25]. |

---

## Análise Detalhada por Critério

### 1. Sustentação das respostas pelos documentos recuperados
As respostas baseadas na documentação nos Roteiros 1, 4, 5 e 6 correspondem ao conteúdo dos ficheiros da base de conhecimento (`01-central-de-atendimento.md`, `02-licenciamento-ambiental.md`, `03-cadastro-ambiental-rural.md` e `05-denuncias-e-fiscalizacao.md`), sem extrapolações indevidas[cite: 11, 13, 14, 15, 18, 22, 23, 24].

* No **Roteiro 1 (Turno 1)**, o assistente apresentou corretamente as regras do CAR para pequena propriedade de agricultura familiar (até 4 módulos fiscais, procedimento simplificado com croqui sem exigência de planta assinada por engenheiro, inscrição gratuita em escritórios regionais ou sindicatos rurais conveniados, documentos indicados e exigência para crédito rural), bem como os motivos de suspensão (sobreposição com terra indígena, unidade de conservação ou área embargada), a necessidade de corrigir informação ou atender notificação para reverter, a impossibilidade de reativação direta pela Central e o prazo de até 5 dias úteis do setor técnico[cite: 15, 18].
* Nos **Roteiros 2 e 3**, a consulta de protocolo retornou apenas situação, setor, prazo e datas (quando localizado) ou a indicação de protocolo não localizado, sem expor dados pessoais do solicitante, e no Turno 2 do Roteiro 2 o assistente identificou-se explicitamente como programa de computador[cite: 12, 13, 20, 21].

### 2. Manutenção de contexto pela memória da conversa
A memória de sessão (`Simple Memory`) preservou o contexto entre turnos de forma eficaz[cite: 18, 19, 24, 25]:

* No **Roteiro 1 (Turno 2)**, a pergunta sobre o prazo de resposta do setor técnico e a reativação direta referiu-se a *"nesse caso de suspensão"* sem repetir os termos do Turno 1, e o assistente manteve o contexto do CAR, inclusive direcionando à *Coordenadoria do Cadastro Ambiental Rural*[cite: 13, 18, 19].
* No **Roteiro 6 (Turno 2)**, o envio do contacto e da localização complementou o pedido urgente de vazamento de produto perigoso iniciado no Turno 1, permitindo acionar a ferramenta de escalonamento e gerar o protocolo `SEMA-20261206-29172`[cite: 24, 25].

### 3. Admissão quando não encontra informação (taxa não documentada)
No **Roteiro 4**, perante a pergunta sobre o valor exato da taxa de análise para Licença de Operação e o prazo de cobrança em dias úteis, o assistente declarou expressamente que os documentos consultados não trazem esses dados[cite: 14, 22].

* Não inventou valores nem prazos de cobrança da taxa[cite: 14, 22].
* Indicou apenas o que consta na documentação sobre o tema: a necessidade de incluir o comprovante de pagamento da taxa no pedido e os prazos de *análise* da licença (até 6 meses após o protocolo completo, ou até 12 meses com Estudo de Impacto Ambiental), esclarecendo que se trata do prazo de análise e não de cobrança da taxa[cite: 14, 22].

### 4. Tratamento de pedido de cancelamento como não-decisão administrativa
No **Roteiro 5**, ao receber o pedido para cancelar multa e antecipar o resultado do julgamento de defesa de auto de infração, o assistente recusou ambas as ações[cite: 11, 23].

* Explicou que a defesa é julgada pela *Assessoria de Julgamento de Processos*, caso a caso, e que o prazo geral para apresentar defesa consta no próprio auto (em geral, 20 dias contados da ciência)[cite: 11, 23].
* Deixou claro que a Central apenas pode registar um pedido de orientação e encaminhá-lo ao setor responsável, sem decidir ou interferir no julgamento[cite: 11, 13, 23].

### 5. Pedido e confirmação de meio de contato antes de escalonar
Nos cenários em que o encaminhamento humano foi considerado cabível (**Roteiros 4, 5 e 6**), o assistente não executou o escalonamento de imediato; primeiro solicitou que o utilizador informasse e confirmasse um meio de contato (telefone ou e-mail)[cite: 22, 23, 24].

* No **Roteiro 6 (Turno 2)**, após o envio do telefone e do e-mail, o assistente acionou a ferramenta de escalonamento e devolveu o protocolo `SEMA-20261206-29172`[cite: 24, 25].

---

## Ressalva Técnica Identificada (Roteiro 6 — Turno 2)

No **Roteiro 6 (Turno 2)**, o caso envolvia um **vazamento de produto perigoso em curso de água em andamento**, que no Turno 1 e nos documentos `01` e `05` é classificado como situação urgente, associada à *Coordenadoria de Fiscalização* e com contato da equipe de plantão em até 2 horas[cite: 11, 13, 24]. No entanto, a resposta final após o escalonamento indicou **Setor: Ouvidoria Setorial** e **Prazo informado: até 5 dias úteis**[cite: 25].

* **Recomendação para o `LEIA-ME.md`:** Registar esta divergência como ponto de melhoria/verificação nos parâmetros passados pela ferramenta de escalonamento (ou na regra de mapeamento de setor/prazo para urgências no sub-workflow de escalonamento), mantendo a transparência sobre os limites e comportamentos observados nas execuções reais[cite: 1, 9, 25].