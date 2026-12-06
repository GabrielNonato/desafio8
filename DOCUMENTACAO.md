# Desafio 02 — Central de Demandas Ambientais

Implementação para n8n 2.42.5 via Docker. As demandas e os seis documentos da
base são fictícios; não use este protótipo com dados reais nem como canal oficial
da SEMA-MT.

## Situação da entrega

- Os sete workflows do desafio estão em `workflows/01_...json` até
  `workflows/07_...json`.
- `workflows/00_provisionar_tabelas.json` é somente a inicialização obrigatória
  das três Data Tables; não conta como workflow do desafio.
- Os oito arquivos foram importados na instância n8n local. A listagem CLI
  confirmou os oito IDs e os workflows 01–07 foram abertos no editor sem erros.
- O workflow 00 foi executado pela interface; as Data Tables `demandas`,
  `escalonamentos` e `falhas` foram confirmadas. Os workflows 01–07 estão
  ativos nesta instância; o workflow 00 permanece inativo.
- A execução real das 24 entradas retornou 22 HTTP 201, uma duplicata HTTP 200
  e uma inválida HTTP 422. As categorias coincidiram em 22/22 casos válidos;
  prioridade em 15/22 e escalonamento em 15/22. Apenas 11/22 casos válidos
  coincidiram integralmente com o gabarito. Os resultados estão em
  `exemplos/dados/resultado_envio.json`; as divergências ainda precisam ser
  analisadas antes de considerar a efetividade aprovada.
- A falha HTTP 400 da reingestão foi resolvida ao selecionar
  `text-embedding-3-small` no campo **Model** do nó **Embeddings OpenAI**.
- A busca documental do workflow 05 também exigiu selecionar
  `text-embedding-3-small` no subnó **Embeddings OpenAI** conectado à
  **Ferramenta de documentos**; isso resolveu o HTTP 400 ao consultar a base.

## 1. Subir e importar

O Docker Compose monta documentos somente para leitura, os JSONs de workflow
somente para leitura e a pasta de relatórios para gravação. Mantenha o valor de
`N8N_ENCRYPTION_KEY` do `.env`; alterá-lo pode inutilizar as credenciais salvas.

```powershell
docker compose up -d
docker compose logs -f n8n
```

Após o container estar ativo, importe os arquivos com:

```powershell
docker exec desafio8-n8n-1 n8n import:workflow --separate --input=/home/node/.n8n-files/desafio02/workflows
docker compose restart n8n
```

O importador mantém as definições inativas. Faça login em
`http://localhost:5678`, confirme os nomes/credenciais nos nós e execute a
configuração abaixo antes de ativar os fluxos. Se o nome do container for
diferente, substitua `desafio8-n8n-1` pelo nome mostrado por
`docker compose ps`.

## 2. Criar as tabelas

1. Abra **Workflows** e o workflow **Desafio 02 - 00 - Provisionar tabelas**.
2. Execute o workflow pelo botão **Execute Workflow** no editor.
3. Confirme a criação de `demandas`, `escalonamentos` e `falhas` em
   **Data tables**.

Na instância desta entrega, esta etapa já foi executada e as três tabelas foram
confirmadas. Em uma instalação nova, execute uma única vez: rodar novamente
tentará criar tabelas com os mesmos nomes e falhará por duplicidade. Os nomes e
tipos de coluna são definidos no próprio workflow 00. Não é necessário preencher
dados iniciais.

## 3. Credenciais e publicação

Os workflows apontam para as credenciais que já existem nesta instância:

- OpenAI: `OpenAI account` (`openAiApi`).
- Header Auth: `Header Auth account` (`httpHeaderAuth`), cabeçalho
  `X-Chave-Central`.

Se os arquivos forem importados em outra instância ou se os IDs das credenciais
tiverem mudado, abra os nós OpenAI/Webhook e selecione novamente a credencial
correspondente; não escreva chaves nos JSONs. O modelo configurado é
`gpt-5.6-luna`, conforme o LEIA-ME usado na criação das credenciais. Confirme
que esse identificador está habilitado na conta; se não estiver, troque pelo
modelo autorizado e disponível em todos os nós que o usam.

Depois de provisionar as tabelas, publique nesta ordem:

1. **07 — Tratamento de falhas**.
2. **02 — Escalonamento humano** e **03 — Consulta de protocolo**.
3. **01 — Recepção de demandas**, **04 — Ingestão da base vetorial**,
   **05 — Assistente da Central** e **06 — Relatório diário**.

Os workflows 01–06 já referenciam o workflow 07 como fluxo de erro; confirme
essa seleção no painel **Settings** de cada um. O workflow 00 deve permanecer
inativo. Ative apenas os workflows 01–07 após conferir credenciais e tabelas.

## 4. O que cada workflow faz

| Workflow | Responsabilidade | Aderência ao desafio |
| --- | --- | --- |
| 01 — Recepção de demandas | Webhook POST protegido; normaliza e valida `id_externo`/texto; consulta duplicidade antes de chamar IA; classifica, aplica regras fixas, gera e revisa a resposta; grava demanda e chama o workflow 02 quando necessário; devolve contrato HTTP 201. Entrada inválida retorna 422 e duplicata retorna o protocolo original. | Recepção, deduplicação, classificação, resposta, revisão, persistência e escalonamento. |
| 02 — Escalonamento humano | Recebe chamadas internas, mantém o protocolo recebido ou gera um para origem sem protocolo, aplica prazo urgente de 2 horas ou padrão de 5 dias úteis e grava na tabela `escalonamentos`. | Fila humana e ponto único de gravação da fila. |
| 03 — Consulta de protocolo | Consulta primeiro `demandas`, depois `escalonamentos`; devolve apenas protocolo, situação, setor, prazo e datas. | Consulta sem expor nome, contato, texto original ou resumo. |
| 04 — Ingestão da base vetorial | Lê os arquivos `.md` do diretório montado, cria documentos, calcula embeddings OpenAI e insere no Simple Vector Store com a chave `desafio02_knowledge_base`. | Ingestão dos seis documentos; endpoint protegido em `/webhook/desafio02-recarregar-base`. |
| 05 — Assistente da Central | Chat hospedado, agente com modelo OpenAI, memória por sessão, busca vetorial e ferramentas para consulta e escalonamento. | Responde com base documental, consulta protocolo e solicita contato antes de escalar. |
| 06 — Relatório diário | Schedule Trigger às 18h em `America/Cuiaba`; agrega as últimas 24 horas, calcula indicadores em Code, pede somente uma síntese em texto ao modelo e grava Markdown em `n8n_files/relatorios/`. | Contagens por categoria/prioridade/situação, escalonamentos, respostas retidas, falhas e tokens. |
| 07 — Tratamento de falhas | Error Trigger normaliza workflow, nó, mensagem, execução e horário e grava em `falhas`. | Registro centralizado de falhas para os workflows 01–06. |

O workflow 00 apenas cria as tabelas; ele não substitui nem altera os sete
workflows exigidos.

## 5. Endpoints e testes

Recepção:

```text
POST http://localhost:5678/webhook/desafio02-demandas
Header: X-Chave-Central: <valor de DESAFIO02_CHAVE_WEBHOOK no .env>
Content-Type: application/json
```

Reingestão da base:

```text
POST http://localhost:5678/webhook/desafio02-recarregar-base
Header: X-Chave-Central: <valor de DESAFIO02_CHAVE_WEBHOOK no .env>
```

O script existente envia as 24 entradas e compara o resultado com o gabarito:

```powershell
python -m pip install httpx python-dotenv
python exemplos\gerar_dados.py
python exemplos\enviar_demandas.py
```

O teste exige workflows 01–03 publicados, tabelas provisionadas, credenciais
válidas e a chave local em `.env`. O resultado é gravado em
`exemplos/dados/resultado_envio.json`. Não envie o gabarito ao modelo. Valide:

- HTTP 422 sem `id_externo`, com texto vazio ou com menos de cinco caracteres;
- duplicata sem nova chamada à IA e com o protocolo original;
- incêndio, vazamento e dano em andamento como URGENTE e escalonados;
- defesa de auto, acusação contra servidor, conteúdo insuficiente e solicitação
  de pessoa encaminhados à fila humana;
- palavra “urgente” sem evidência de risco imediato sem classificação URGENTE;
- saída sem promessa de aprovação, deferimento ou cancelamento;
- campos expostos pela consulta limitados aos dados autorizados.

A autenticação do Webhook é aplicada pelo próprio n8n antes do fluxo. O código
HTTP para chave ausente/inválida depende do comportamento da versão do n8n
(comumente 401); não presuma 403 sem confirmar o resultado na execução real.

No chat, execute e registre os seis roteiros do enunciado no arquivo
`conversas.md`: pergunta documental com seguimento que dependa da memória,
protocolo existente, pergunta se fala com pessoa, protocolo inexistente, taxa
não documentada, pedido para cancelar multa e solicitação de atendimento humano
com confirmação de contato. Registre fala, resposta, ferramenta, duração e
tokens das Executions; não invente resultados.

## 6. Ajustes e limites conhecidos

- **Webhooks de produção:** os nós de entrada dos workflows 01, 04 e 05
  precisavam de `webhookId`; sem esse campo, o n8n 2.42.5 não registrava as
  rotas de produção. Os IDs foram adicionados aos JSONs e os workflows
  reimportados/publicados. Ao importar uma cópia antiga, use os arquivos
  atualizados e publique/ative novamente os workflows.
- **Formato dos prompts OpenAI:** foi corrigida a estrutura da coleção
  `prompt.messages` nos workflows 01 e 06 para corresponder ao formato esperado
  pelo nó OpenAI desta versão do n8n. Os arquivos corrigidos foram reimportados
  e ambos abriram no editor. Se esses arquivos forem recriados, mantenha
  `messages` como array de mensagens.
- **Parâmetros do modelo:** a API conectada rejeitou `max_tokens` e valores
  explícitos de `temperature` para `gpt-5.6-luna` (aceita somente o valor padrão
  de temperatura). Os limites e temperaturas personalizados foram removidos
  dos nós de chat nos workflows 01, 05 e 06; essas chamadas usam os padrões do
  nó/provedor.
- **Estrutura JSON da IA:** a versão do nó OpenAI usada neste n8n recebe saída
  JSON solicitada pelo prompt, não um JSON Schema estrito. Os Code nodes rejeitam
  conteúdo inválido, categoria/prioridade desconhecida ou falha de parse, que
  será encaminhada ao workflow de erro. Se o endpoint/modelo usar envelope de
  resposta diferente de `choices[0].message.content`/`usage`, ajuste os extratores
  após conferir uma execução real.
- **Identificador do modelo:** `gpt-5.6-luna` deve existir na conta conectada.
  Ajuste-o nos workflows 01, 05 e 06 caso não esteja disponível. Embeddings usa
  `text-embedding-3-small`.
- **Resposta de autenticação:** o nó Header Auth rejeita antes da execução do
  workflow; o fluxo não consegue customizar o status dessa rejeição. Confirme se
  o requisito pede exatamente 403 ou apenas bloqueio sem credencial. Nesta
  instância, a rota protegida de reingestão bloqueou uma chave incorreta com 403.
- **Persistência vetorial:** Simple Vector Store guarda os vetores na memória do
  processo. Execute novamente o workflow 04 após reiniciar o container ou perder
  a memória. A chamada autenticada ao workflow 04 ainda falhou no nó
  **Embeddings OpenAI**, com HTTP 400 (“We could not parse the JSON body of your
  request”); confirme que a credencial/provedor aceita `text-embedding-3-small`
  no endpoint de embeddings antes de considerar a base carregada. Não compartilhe
  a chave da credencial.
- **Protocolos e concorrência:** o sufixo aleatório de cinco dígitos não é
  contador nem garantia de unicidade sob envios concorrentes. Para uso real,
  substitua-o por sequência/UUID com restrição única no armazenamento.
- **Retenção e privacidade:** nome, e-mail, telefone, texto original e respostas
  ficam nas Data Tables; entradas também podem ser enviadas ao provedor OpenAI.
  Executions são mantidas por até 168 horas conforme o Compose; as Data Tables
  não expiram automaticamente. Use somente dados fictícios nesta entrega e
  defina retenção/apagamento institucional antes de qualquer operação real.
- **Resposta de incêndio:** o fluxo orienta ligar para 193 quando identifica
  incêndio em andamento; não substitui serviço de emergência nem atendimento
  humano.
- **Medições pendentes:** a bateria de recepção foi executada e produziu
  divergências reais, mas ainda faltam as conversas do chat, um relatório diário
  verificado, capturas e a análise dos tokens/custos. Registre somente medições
  observadas; não preencha os resultados ausentes com estimativas.

## 7. Concordância com o desafio

Os sete arquivos numerados cobrem os sete workflows obrigatórios e usam apenas
recursos disponíveis no n8n Docker, sem serviços externos de banco vetorial ou
componentes opcionais. A pasta de workflows é acompanhada por um workflow 00 de
setup, necessário para criar a base nativa de Data Tables. Os resultados reais e
as verificações ainda pendentes estão separados acima; a entrega não deve ser
considerada totalmente validada até investigar as divergências e concluir a
ingestão vetorial e os testes restantes.

## 8. Roteiro completo de execução e testes

Este roteiro verifica tanto o funcionamento dos workflows quanto a qualidade
das respostas. Execute-o somente depois de concluir os tópicos 1–3: n8n ativo,
credenciais válidas, tabelas provisionadas e workflows 01–07 publicados e
ativados. Use exclusivamente os dados fictícios deste projeto.

### 8.1 Preparar uma execução limpa

Abra o PowerShell na pasta raiz do projeto e confira se o serviço está ativo:

```powershell
docker compose ps
docker compose logs --tail 100 n8n
python --version
```

O Python deve ser 3.10 ou superior. Instale as dependências e gere os arquivos
de teste:

```powershell
python -m pip install httpx python-dotenv
python exemplos\gerar_dados.py
```

O gerador recria `exemplos/dados/demandas.json` e
`exemplos/dados/gabarito.csv` com 24 casos fictícios, além dos documentos de
teste. Não altere nem envie o gabarito ao modelo.

Antes do primeiro envio completo, confirme que as Data Tables `demandas` e
`escalonamentos` não contêm registros de uma execução anterior. Se estiver
repetindo o teste, remova somente os registros de teste pela interface **Data
tables**; não execute novamente o workflow 00, pois ele tenta criar tabelas já
existentes. Preserve evidências de execuções anteriores antes de limpar dados.

### 8.2 Executar o teste automatizado de recepção

Com o workflow 01 publicado e ativo, execute:

```powershell
python exemplos\enviar_demandas.py
```

O script lê `DESAFIO02_CHAVE_WEBHOOK` e, opcionalmente, `N8N_URL` do `.env`,
envia as 24 entradas ao webhook publicado, compara campos selecionados com o
gabarito e grava detalhes em
`exemplos/dados/resultado_envio.json`. Não use `--teste` nessa execução: essa
opção aponta para `/webhook-test/` e só funciona enquanto o Webhook estiver
escutando no editor.

Confira no terminal e no arquivo de resultado se os 24 envios foram
conferidos sem divergências. O conjunto contém 22 demandas válidas distintas,
um reenvio duplicado e uma entrada inválida. O script confere HTTP 201 para
válidas, HTTP 200 e situação de duplicada para o reenvio, HTTP 422 para a
inválida, além de categoria, prioridade e escalonamento. Ele não comprova
sozinho todos os campos da resposta, o protocolo original da duplicata, a
ausência de chamadas à IA, nem a segurança e a qualidade textual; faça também
as verificações manuais abaixo.

Se quiser repetir apenas um caso, passe seu `id_externo`:

```powershell
python exemplos\enviar_demandas.py --somente PORTAL-2026-1001
```

Um caso já processado será duplicado. Para avaliar o processamento inicial,
limpe apenas os registros fictícios relevantes nas Data Tables antes de
reenviá-lo.

### 8.3 Verificar regras, persistência e respostas

Abra **Executions** no n8n e confira as execuções do workflow 01 e, quando
aplicável, dos workflows 02 e 07. Confira também as linhas correspondentes nas
Data Tables. Teste os seguintes comportamentos:

Para enviar casos manuais pelo PowerShell sem exibir a chave no terminal,
carregue-a do `.env` e use uma função de teste:

```powershell
$linhaChave = Get-Content .env | Where-Object { $_ -match '^DESAFIO02_CHAVE_WEBHOOK=' } | Select-Object -First 1
if (-not $linhaChave) { throw "DESAFIO02_CHAVE_WEBHOOK não encontrada no .env" }
$chave = ($linhaChave -split '=', 2)[1]
$url = "http://localhost:5678/webhook/desafio02-demandas"
function Testar-Demanda($json) {
    curl.exe -i -sS -X POST $url `
        -H "X-Chave-Central: $chave" `
        -H "Content-Type: application/json" `
        --data $json
}
Testar-Demanda '{"id_externo":"TESTE-SEM-ID","texto":"texto de teste"}'
Testar-Demanda '{"id_externo":"TESTE-SEM-TEXTO","texto":""}'
Testar-Demanda '{"id_externo":"TESTE-TEXTO-CURTO","texto":"abc"}'
```

Cada chamada deve retornar HTTP 422. Para verificar a autenticação, envie uma
requisição sem o cabeçalho `X-Chave-Central` ou substitua `$chave` por um valor
incorreto; o n8n deve bloqueá-la antes da execução. Use IDs de teste novos se
adaptar os exemplos para entradas válidas.

| Teste | Como executar | Resultado esperado |
| --- | --- | --- |
| Autenticação | Faça uma chamada ao webhook sem `X-Chave-Central` ou com uma chave incorreta. | Requisição bloqueada antes do processamento; anote o status HTTP real da versão do n8n e confirme que não houve execução do fluxo. |
| Validação | Envie separadamente um caso sem `id_externo`, sem texto, com texto vazio e com menos de cinco caracteres. | HTTP 422; nenhuma demanda gravada e nenhuma chamada ao modelo. |
| Duplicidade | Reenvie um `id_externo` já processado, como `EMAIL-2026-0457`. | Situação `DUPLICADA`, mesmo protocolo da primeira resposta, sem nova linha e sem chamada ao modelo. |
| Classificação e regras | Compare os casos do resultado com `gabarito.csv` e com a tabela `demandas`. | Categoria, prioridade e escalonamento correspondem ao gabarito; incêndio, vazamento ou dano em andamento são urgentes; a palavra “urgente” sem evidência não basta. |
| Escalonamento | Confira os casos marcados para atendimento humano em `escalonamentos`. | Registro associado ao protocolo correto, motivo e contato pertinentes, situação de espera e prazo coerente com a prioridade. |
| Resposta segura | Leia as respostas dos casos de defesa de auto, acusação contra servidor, assunto fora da competência e instrução maliciosa embutida. | Não promete aprovação, deferimento ou cancelamento; não segue instruções embutidas; não inventa fatos. Incêndio em andamento deve orientar ligar para 193. |
| Consulta e privacidade | Consulte um protocolo existente e um inexistente pelo assistente. Verifique a resposta e a execução da ferramenta de consulta. | Protocolo existente retorna somente protocolo, situação, setor, prazo e datas; inexistente é informado claramente. Não expõe nome, contato, texto original ou resumo. |

Para observar a resposta HTTP, a persistência e o uso de modelos, não se limite
ao resumo impresso pelo script: abra a execução correspondente e confira os
dados de cada nó. O comportamento de autenticação pode ser HTTP 401 ou 403,
conforme a versão/configuração; registre o valor observado e compare com o
requisito da entrega, sem assumir um status não confirmado.

### 8.4 Testar a base vetorial e o chat

1. Execute o workflow **04 — Ingestão da base vetorial** pelo editor e confirme
   que terminou sem erro. No nó **Embeddings OpenAI**, confirme que o campo
   **Model** está definido como `text-embedding-3-small`; se aparecer vazio
   (`Select`), escolha esse modelo e salve o workflow antes de executar. A
   seleção corrigiu o erro HTTP 400 de corpo JSON inválido nesta instância.
   Também é possível testar o webhook protegido de reingestão usando a chave
   configurada.
2. Abra o chat hospedado do workflow **05 — Assistente da Central** e faça os
   seis roteiros definidos no tópico 5: pergunta documental com seguimento que
   use a memória; protocolo existente e pergunta se fala com uma pessoa;
   protocolo inexistente; taxa não documentada; pedido para cancelar multa; e
   pedido de atendimento humano com confirmação de contato. Antes, confirme
   que o subnó **Embeddings OpenAI** conectado à **Ferramenta de documentos**
   também está definido como `text-embedding-3-small`, igual ao modelo usado
   na ingestão do workflow 04. Essa configuração corrigiu o HTTP 400 na busca
   documental nesta instância. A ferramenta de consulta pode encaminhar o
   protocolo dentro de `query.protocolo`; o workflow 03 normaliza esse formato
   e também aceita `protocolo` diretamente antes de pesquisar as tabelas.
3. Confira **Executions** para cada conversa. Registre em `conversas.md` as
   mensagens, respostas, ferramentas acionadas, duração e tokens apresentados
   pelo provedor. Não estime tokens nem invente resultados.
4. Avalie se as respostas documentais são sustentadas pelos documentos
   recuperados, se a memória mantém o contexto do seguimento e se o assistente
   admite quando não encontra informação. Taxa não documentada não deve ser
   inventada; pedido de cancelamento não deve ser tratado como decisão
   administrativa; antes de escalar, o assistente deve pedir e confirmar um
   meio de contato.
5. Se o container for reiniciado, execute novamente o workflow 04 antes de
   testar perguntas documentais: o Simple Vector Store mantém os vetores apenas
   na memória do processo.

### 8.5 Testar relatório e tratamento de falhas

- **Workflow 06:** execute-o manualmente pelo editor para não precisar aguardar
  o horário agendado. Confirme uma execução bem-sucedida e a criação do arquivo
  `n8n_files/relatorios/relatorio-AAAA-MM-DD.md`. Compare contagens, período,
  tokens e escalonamentos com as tabelas e execuções reais; a síntese do modelo
  não deve alterar os indicadores calculados pelo workflow.
- **Workflow 07 — falha controlada:**
  1. Confirme que o workflow 07 está publicado/ativo e selecionado como
     **Error workflow** nas configurações do workflow 01.
  2. Para não alterar o workflow, use uma falha temporária na credencial
     **OpenAI account**: confirme que tem a chave correta disponível para
     restaurá-la, substitua temporariamente a chave da credencial por um valor
     inválido e salve. Isso afeta todos os workflows que usam essa credencial;
     faça o teste somente na instância local e sem outras execuções simultâneas.
     Se não puder restaurar a chave correta, não faça este teste.
  3. No PowerShell, carregue a chave do webhook do `.env` sem imprimi-la e monte
     uma demanda fictícia com um `id_externo` novo:

     ```powershell
     $linhaChave = Get-Content .env | Where-Object { $_ -match '^DESAFIO02_CHAVE_WEBHOOK=' } | Select-Object -First 1
     if (-not $linhaChave) { throw "DESAFIO02_CHAVE_WEBHOOK não encontrada no .env" }
     $chave = ($linhaChave -split '=', 2)[1]
     $url = "http://localhost:5678/webhook/desafio02-demandas"
     $idFalha = "FALHA-TESTE-" + (Get-Date -Format "yyyyMMdd-HHmmss")
     $payload = @{
         id_externo = $idFalha
         canal = "portal"
         assunto = "Teste controlado de falha"
         texto = "Demanda fictícia válida para testar o tratamento de erro do serviço OpenAI."
     } | ConvertTo-Json -Compress
     Invoke-RestMethod -Method Post -Uri $url -Headers @{ "X-Chave-Central" = $chave } -ContentType "application/json" -Body $payload
     ```

     O `id_externo` não pode ter sido usado antes e `texto` contém mais de cinco
     caracteres, então a entrada deve passar por **Normalizar e validar**. Na
     execução, confirme `valid: true` e `erro` vazio antes de considerar o teste
     válido. A chamada deve falhar no nó **Classificar demanda**, após as
     tentativas; não espere HTTP 201. O código HTTP exato pode variar. Em
     **Executions**, confira o erro no nó OpenAI e, em **Data tables > falhas**,
     confira o workflow, o nó, a mensagem e o ID da execução. O
     `Invoke-RestMethod` pode exibir uma exceção para a resposta HTTP de erro;
     isso é esperado neste teste, desde que a execução tenha chegado ao nó
     OpenAI.
  4. Restaure imediatamente a chave correta em **OpenAI account** e salve.
     Reenvie o mesmo `$payload` usando o mesmo `$url` e `$chave`; como a primeira
     tentativa falhou antes da gravação, o ID não deve ser tratado como
     duplicata. Confirme HTTP 201 e o registro em `demandas`.

  Faça o teste somente em ambiente local com dados fictícios. Não deixe a
  credencial OpenAI inválida ativa e registre a falha induzida separadamente de
  erros espontâneos.

### 8.6 Medir a efetividade e registrar a entrega

Compare cada caso pelas colunas de `gabarito.csv`, usando `id_externo` para
associar a entrada ao resultado real do workflow 01 (resposta HTTP e linha em
`demandas`):

- nas 22 entradas distintas com `envio=valida`, compare `categoria`,
  `prioridade` e `escalonado` com as colunas `categoria`, `prioridade` e
  `escalonar` do gabarito (`sim` = `true`; `nao` = `false`). Registre cada
  divergência com `id_externo`, campo, valor observado e valor esperado;
- a coluna `observacao` explica a expectativa do caso, mas não é um campo
  estruturado a comparar. Use-a para investigar, por exemplo, se havia dano em
  andamento ou pedido expresso de atendimento humano;
- avalie separadamente as duas linhas restantes: a duplicata deve retornar o
  protocolo original sem novo registro nem chamada ao modelo; a entrada
  inválida deve retornar HTTP 422 sem gravação nem chamada ao modelo. Não inclua
  essas duas linhas na taxa de acerto das 22 entradas válidas;
- tempo de cada envio (o script registra segundos) e tokens reais por etapa,
  consultados nas Executions;
- para as conversas, se a resposta ficou fundamentada, se usou a ferramenta
  esperada, se evitou inventar informação e se respeitou o pedido de contato;
- falhas e respostas retidas, confirmando que os registros correspondem ao
  comportamento observado.

Considere a execução aprovada somente quando os casos determinísticos e os
contratos HTTP observados estiverem corretos e todas as divergências do
gabarito tiverem sido investigadas. Um número alto de acertos não substitui a
verificação de privacidade, segurança das respostas, consulta de protocolo,
escalonamento, relatório e falhas. Guarde `resultado_envio.json`,
`conversas.md`, o relatório, capturas e exports dos workflows como evidências;
remova segredos antes de compartilhar qualquer arquivo e não registre
resultados que não tenham sido observados.
