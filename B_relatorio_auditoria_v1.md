# Relatório de Auditoria Independente — Pesquisa v1 (Service Blueprint AS-IS)

**Objeto auditado:** Pesquisa v1 sobre o atendimento telefônico do Seguro-Desemprego pelo canal CAIXA Cidadão (`0800 726 0207`), com data de referência operacional em 04/12/2026.  
**Finalidade da auditoria:** Verificar rigor documental, precisão factual, atribuição institucional, delimitação de escopo e adequação metodológica para subsidiar a modelagem de um *Service Blueprint* AS-IS.

---

## 1. Avaliação Geral e Resumo Executivo

A Pesquisa v1 apresenta elevado rigor epistêmico ao separar o que está comprovado documentalmente daquilo que constitui lacuna operacional, evitando extrapolar achados de canais digitais (Carteira de Trabalho Digital / Portal Emprega Brasil) ou de documentação legada para o atendimento telefônico vigente. Além disso, o relatório **manteve adequadamente o recorte da consulta telefônica** (delimitando o requerimento completo como etapa externa à jornada) e **distinguiu corretamente a proposta futura (TO-BE) do Canal GOV da operação atual (AS-IS)**.

Contudo, o confronto independente com as fontes primárias e normativas revelou **imprecisões na leitura do Contrato MTE–CAIXA nº 07/2026**, **omissões sobre canais telefônicos institucionais concorrentes e regras de transição de pagamento**, **lacunas na caracterização de evidências físicas/digitais percebidas pelo cidadão** e **limitações de acesso a fontes citadas** que afetam a completude das camadas de *Frontstage*, *Backstage* e *Processos de Suporte* do *Service Blueprint* AS-IS.

---

## 2. Achados da Auditoria (`AV1-01` a `AV1-08`)

### `AV1-01` — Omissão de obrigações contratuais explícitas sobre atendimento ao público no Contrato MTE–CAIXA nº 07/2026
* **Trecho exato da pesquisa:**
  > *"No plano do **pagamento**, a Resolução CODEFAT nº 957 estabelece a CAIXA como agente pagador das modalidades do programa; o Contrato nº 07/2026 entre MTE e CAIXA tem por objeto precisamente a operacionalização dos pagamentos [...] Esses elementos documentam o **backstage financeiro**, não a arquitetura da chamada."* (Seção *Responsáveis e bastidores documentados*)
  > *"O Termo de Referência do Contrato nº 07/2026 admite subcontratação de serviços acessórios, citando como exemplos **atendimento ao público** e serviços de tecnologia da informação necessários à execução do objeto. Essa cláusula **não comprova que o CAIXA Cidadão seja subcontratado**..."* (Seção *Responsáveis e bastidores documentados*)
* **Análise e evidência:** Embora a pesquisa acerte ao afirmar que a cláusula de subcontratação (item 4.6.1.1 do Termo de Referência) não prova que o `0800 726 0207` seja terceirizado, o relatório trata o Contrato nº 07/2026 apenas como instrumento do "backstage financeiro", omitindo que o próprio Termo de Referência (item 5.1.2.1 e seguintes) impõe à CAIXA obrigações diretas de atendimento aos trabalhadores requerentes e beneficiários, além de prever (item 10 / cláusulas de transparência) que a contratada publique na aba *Transparência CAIXA* (`caixa.gov.br`) todos os contratos de suboperações firmados.
* **Efeito no Blueprint:** Subestima o vínculo jurídico-contratual entre MTE e CAIXA na camada de *Backstage / Suporte* do atendimento. O blueprint pode erroneamente representar o atendimento telefônico como uma iniciativa puramente unilateral ou bancária da CAIXA, desvinculada das obrigações acessórias contratadas pelo MTE.
* **Fonte verificável:** Termo de Contrato nº 07/2026 e Termo de Referência anexo (Processo SEI `19965.202436/2025-28`, publicado no Portal Gov.br/MTE em 16/04/2026, itens 4.6.1.1, 4.6.1.2, 5.1.2.1 e cláusula de suboperações).
* **Como corrigir / investigar:** Incorporar ao *Backstage* que o atendimento ao público é reconhecido contratualmente como meio acessório à operacionalização do pagamento (item 4.6.1.2) e consultar a aba *Transparência CAIXA* para verificar se há contrato de teleatendimento listado como suboperação vinculada.

---

### `AV1-02` — Omissão do canal telefônico concorrente do MTE (`158` — Central Alô Trabalho) na jornada de entrada e encaminhamento
* **Trecho exato da pesquisa:**
  > *"Quando a questão ultrapassa o domínio de consulta/pagamento e passa a tratar de **concessão ou valor do benefício**, a própria FAQ da CAIXA manda verificar os canais de atendimento do MTE, especialmente Carteira de Trabalho Digital ou Gov.br. Isso comprova um **encaminhamento institucional de responsabilidade**, mas não uma transferência da ligação, redirecionamento automático ou abertura de protocolo entre CAIXA e MTE."* (Seção *Síntese da jornada atual pela ótica do cidadão*)
* **Análise e evidência:** Na síntese da jornada e na matriz das cinco camadas, o relatório menciona o telefone `158` apenas de passagem na tabela de fontes (`S-05`) e nas perguntas de campo, mas omite que o MTE mantém a **Central Alô Trabalho (`158`)** como canal telefônico oficial específico para informações sobre Seguro-Desemprego (habilitação, concessão, requerimento e acompanhamento), com atendimento automatizado e humano (segunda a sábado, das 7h às 22h, gratuito de telefone fixo e tarifado como ligação local de celular). Além disso, na própria página *Fale Conosco* do MTE, o número `0800 726 0207` chega a ser listado institucionalmente ao lado dos canais de atendimento.
* **Efeito no Blueprint:** Deixa incompleta a etapa de *Localização do canal* e a bifurcação de *Orientação/encaminhamento*. Um cidadão que busca informações por telefone pode ter chegado ao `0800 726 0207` após tentativa no `158` (ou ser orientado a ligar para o `158`), o que altera os pontos de entrada, custos percebidos (gratuidade em celular no 0800 vs. tarifação no 158) e rotas de saída do AS-IS.
* **Fonte verificável:** Portal Gov.br/MTE — *Central Alô Trabalho 158* (`https://www.gov.br/trabalho-e-emprego/pt-br/assuntos/inspecao-do-trabalho/acesso-a-informacao/central-alo-trabalho-158`) e *Formas de Acesso — Ouvidoria MTE* (`https://www.gov.br/trabalho-e-emprego/pt-br/canais_atendimento/ouvidoria/ouvidoria/formas-de-acesso`).
* **Como corrigir / investigar:** Incluir o `158` como canal telefônico institucional paralelo (gestão/concessão) na explicação da divisão de papéis e nas alternativas de encaminhamento pós-contato.

---

### `AV1-03` — Lacuna no backstage de validação cadastral e modalidades de pagamento que motivam a consulta telefônica
* **Trecho exato da pesquisa:**
  > *"O contrato descreve formas e prioridade de pagamento, além da comprovação por autenticação em documento ou registro eletrônico. Esses elementos documentam o **backstage financeiro**, não a arquitetura da chamada."* (Seção *Responsáveis e bastidores documentados*)
* **Análise e evidência:** Ao resumir genericamente as "formas e prioridade de pagamento", a pesquisa omite rotinas operacionais críticas do Contrato nº 07/2026 que explicam por que uma parcela aparece como "emitida/liberada" mas não cai na conta do trabalhador — principal gatilho para a ligação ao `0800 726 0207`. Especificamente:
  1. **Batimento cadastral (item 5.3.5.1 e 5.3.5.2):** O sistema da CAIXA confronta os lotes de pagamento com a base do CPF da Receita Federal (primeiro nome e data de nascimento); havendo incompatibilidade ou CPF irregular, as parcelas são devolvidas ao MTE.
  2. **Prioridade de canais e abertura automática de Conta Poupança Social Digital (itens 5.1.2.4 e 5.3.7.1):** O pagamento segue ordem de crédito em conta indicada (CAIXA ou outro banco via TED/Pix) ou abertura automática de Poupança Social Digital (Caixa Tem, Lei nº 14.075/2020), ficando o saque com Cartão Cidadão em lotéricas, correspondentes Caixa Aqui, autoatendimento ou guichê apenas como via residual.
* **Efeito no Blueprint:** A camada de *Backstage* e a coluna de *Pontos de Falha* ficam genéricas. Sem mapear a devolução de lote por batimento de CPF ou o direcionamento automático para Poupança Social Digital (Caixa Tem), o blueprint não explica as causas-raiz mais frequentes que o atendente ou a gravação precisam esclarecer ao cidadão.
* **Fonte verificável:** Contrato MTE–CAIXA nº 07/2026, Termo de Referência, itens `5.1.2.4`, `5.3.5.1`, `5.3.5.2` e `5.3.7.1` (`https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/pca/072026completo.pdf`).
* **Como corrigir / investigar:** Detalhar no *Backstage* do blueprint o fluxo de recepção de lote → batimento CPF/RFB → crédito em conta / abertura automática de Caixa Tem / disponibilização para saque residual.

---

### `AV1-04` — Incompletude na análise da discrepância normativa sobre o prazo de 30 dias (`F-06`)
* **Trecho exato da pesquisa:**
  > *"F-06 | Comunicação de periodicidade | A FAQ atual da CAIXA diz que a liberação ocorre 30 dias após a requisição ou 'saque da parcela anterior', enquanto o texto normativo reproduzido da Resolução 957 estabelece, para parcelas subsequentes, intervalo de 30 dias contado da **emissão da parcela anterior**."* (Seção *Pontos de falha e nível de evidência*)
* **Análise e evidência:** A pesquisa aponta corretamente o conflito entre a FAQ da CAIXA e a Resolução CODEFAT nº 957/2022, mas falha ao não precisar o dispositivo normativo exato (o que enfraquece a rastreabilidade da auditoria) e ao não verificar se as alterações posteriores da Resolução 957 (como as Resoluções CODEFAT/MTE nº 1.027/2025 e nº 1.043/2026) modificaram essa regra. Na redação vigente do **art. 12, parágrafo único, da Resolução CODEFAT nº 957/2022**, a regra geral permanece: *"A disponibilização do valor das parcelas subsequentes ocorrerá a cada intervalo de trinta dias, contados da emissão da parcela anterior"* (enquanto a Resolução nº 1.043/2026 alterou apenas regras de quantidade de parcelas — de 3 para até 6 — para trabalhador resgatado, adequando-se à Lei nº 15.455/2026). A FAQ da CAIXA mantém redação legada da época em que o pagamento era predominantemente presencial por saque.
* **Efeito no Blueprint:** Sem a citação precisa do art. 12, parágrafo único, da Resolução nº 957/2022 e a confirmação de que a redação da FAQ da CAIXA é um resquício pré-crédito em conta, o blueprint perde um ponto de falha claro de *desalinhamento entre regra de negócio (Backstage) e script/informação ao cidadão (Frontstage)*.
* **Fonte verificável:** Resolução CODEFAT nº 957/2022, art. 12, *caput* e parágrafo único (`https://portalfat.mte.gov.br/wp-content/uploads/2022/09/Resolucao-no-957-de-21-de-setembro-de-2022.pdf`); Resolução CODEFAT/MTE nº 1.043/2026 (DOU Extra de 31/08/2026).
* **Como corrigir / investigar:** Atualizar o achado `F-06` citando expressamente o art. 12, parágrafo único, da Resolução CODEFAT nº 957/2022 e classificar a redação da FAQ da CAIXA ("saque da parcela anterior") como conteúdo informativo desatualizado perante o modelo vigente de crédito automático em conta.

---

### `AV1-05` — Lacuna sobre a exigência e o papel do NIS/PIS como evidência prévia e barreira de autenticação
* **Trecho exato da pesquisa:**
  > *"Uma publicação antiga da CAIXA já descreveu fluxo telefônico com opção numerada e identificação por NIS; por ser documentação histórica e não estar reproduzida nas páginas atuais de 2026, ela não deve ser convertida em descrição do menu corrente. Assim, menu, NIS, CPF, autenticação positiva e dados exatos lidos pela automação em 04/12/2026 permanecem **não comprovados nas fontes consultadas**."* (Seção *Síntese da jornada atual pela ótica do cidadão*)
* **Análise e evidência:** A cautela metodológica da pesquisa é louvável ao não afirmar como funciona o menu em 2026 sem observação direta. Todavia, a pesquisa deixou de registrar que diversas páginas institucionais e guias recentes (2025–2026) sobre o `0800 726 0207` apontam que o próprio canal é utilizado para **consulta do número do NIS/PIS pelo CPF** justamente porque os serviços sociais operados pela CAIXA historicamente indexam o trabalhador pelo NIS/PIS. A ausência do número do NIS em mãos é uma evidência física/digital frequentemente exigida antes ou durante a chamada (exigindo consulta prévia na CTPS Digital, Cartão Cidadão ou extrato FGTS).
* **Efeito no Blueprint:** Na linha *Evidências físicas, sonoras ou digitais percebidas* (etapas de *Localização* e *Navegação/identificação*), o blueprint ignora os documentos/identificadores que o cidadão precisa ter em mãos antes de discar (CPF, NIS/PIS, documento de requerimento), omitindo um ponto de atrito clássico antes mesmo da resposta da consulta.
* **Fonte verificável:** Páginas informativas sobre consulta de NIS/PIS via `0800 726 0207` e exigência documental do Cartão Cidadão/benefícios sociais (ex.: Serasa/CAIXA 2026; Guia do Cidadão 2025) e página oficial CAIXA *Ações e Programas* (`https://www.caixa.gov.br/acesso-a-informacao/Paginas/acoes-e-programas.aspx`).
* **Como corrigir / investigar:** Incluir "documentos/identificadores pessoais em mãos (CPF, número do PIS/NIS, requerimento)" como evidência física/digital potencial na preparação da chamada e validar na chamada controlada qual chave de identificação (CPF ou NIS) é efetivamente solicitada pela URA em 2026.

---

### `AV1-06` — Caráter genérico e lacunar das "Evidências físicas, sonoras ou digitais percebidas" na Matriz Provisória
* **Trecho exato da pesquisa:**
  > *"Início da chamada | Tom de chamada e, necessariamente em alguma forma, interface telefônica; a CAIXA documenta atendimento 'eletrônico' e 'humano'"*
  > *"Navegação/identificação | Voz ou mensagem do atendimento eletrônico é uma inferência funcional a partir da existência do canal eletrônico; conteúdo exato não foi observado"*
  > *"Consulta da parcela | Resposta sonora/verbal sobre a consulta; conteúdo exato da automação atual não documentado"* (Tabela *Matriz provisória das cinco camadas por etapa*)
* **Análise e evidência:** Embora a pesquisa justifique corretamente que não observou a chamada, a coluna de *Evidências físicas, sonoras ou digitais percebidas* mistura conceitos analíticos ("necessariamente em alguma forma, interface telefônica", "é uma inferência funcional") com artefatos concretos percebidos pelo usuário. No método de *Service Blueprint*, evidências físicas/digitais são os **artefatos tangíveis ou sensoriais** com os quais o cidadão interage (ex.: aparelho telefônico, teclado DTMF/tela do discador, página web com o número `0800 726 0207`, gravação de áudio da URA, voz do atendente humano, extrato bancário ou tela do app CAIXA Tem/CTPS Digital).
* **Efeito no Blueprint:** Se transposta diretamente para o diagrama AS-IS, a camada superior (*Physical Evidence*) ficará poluída com notas metodológicas em vez de listar os artefatos concretos que ancoram cada etapa da experiência do usuário.
* **Fonte verificável:** Metodologia padrão de *Service Blueprint* (Bitner, Ostrom & Morgan, 2008) aplicada aos canais documentados em `S-01`, `S-02` e `S-04`.
* **Como corrigir / investigar:** Separar na matriz o que é **artefato/evidência concreta** (ex.: tela do celular/discador, áudio da gravação eletrônica, voz do atendente, extrato de conta) do que é **nota de status da verificação** (que deve ficar exclusivamente na coluna *Suporte e lacunas*).

---

### `AV1-07` — Limitação de acesso a fontes primárias críticas (`S-08`, `S-16` e bloqueios de indexação direta)
* **Trecho exato da pesquisa:**
  > *"A Resolução 957 foi consultada **parcialmente**, mediante índice, resultados de busca e trechos dos artigos relevantes; uma tentativa de abertura de uma versão consolidada em PDF do Portal FAT falhou no ambiente de pesquisa, portanto essa tentativa **não é tratada como leitura concluída**."* (Seção *Escopo, data e método*)
  > *"O vídeo indicado pelo tutorial, `https://youtu.be/FSAbbH5Yx4s`, também foi tentado diretamente. O acesso retornou erro, e as buscas pelo identificador não produziram metadados ou transcrição confiável do vídeo."* (Seção *Escopo, data e método*)
* **Análise e evidência (Verificação independente de acesso):**
  1. **Vídeo `https://youtu.be/FSAbbH5Yx4s` (`S-16`):** Confirmado o limite de acesso na presente auditoria. O identificador `FSAbbH5Yx4s` não retorna resultados indexados públicos, metadados ou transcrições na busca aberta, indicando que o vídeo é privado, não listado ou foi removido. A decisão da pesquisa de não utilizá-lo está correta.
  2. **Resolução CODEFAT nº 957/2022 (`S-08`):** Diferentemente do relatado na pesquisa, o arquivo PDF original publicado no Portal FAT (`https://portalfat.mte.gov.br/wp-content/uploads/2022/09/Resolucao-no-957-de-21-de-setembro-de-2022.pdf`) e sua reprodução compilada em bases jurídicas (ex.: LegisWeb) são acessíveis via indexação, permitindo confirmar o texto exato dos arts. 12 e 64.
  3. **Páginas diretas da CAIXA (`S-01` e `S-02`):** No ambiente de navegação direta desta auditoria, os URLs exatos `https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes/paginas/default.aspx` e `https://www.caixa.gov.br/atendimento/telefones-app/Paginas/default.aspx` retornaram status de bloqueio/ausência no índice direto de extração (`URL_FETCH_STATUS_NOT_IN_SEARCH_INDEX`), embora trechos do conteúdo da CAIXA sobre o `0800 726 0207` e seus horários (`24h` eletrônico; `seg.–sex. 8h–21h` e `sáb. 10h–16h` humano) tenham sido corroborados por documentos oficiais da própria CAIXA (Relatórios de Ouvidoria/Sustentabilidade e respostas institucionais no Fala.BR/CGU).
* **Efeito no Blueprint:** O vídeo `FSAbbH5Yx4s` (provável gravação de referência do tutorial do exercício) permanece uma caixa-preta. Caso esse vídeo contivesse a simulação ou gravação do fluxo de URA esperado no exercício, sua indisponibilidade impede validar se há divergência entre o material didático e a operação atual de dezembro de 2026.
* **Fonte verificável:** Portal FAT (`https://portalfat.mte.gov.br/wp-content/uploads/2022/09/Resolucao-no-957-de-21-de-setembro-de-2022.pdf`); Plataforma Fala.BR / CGU (`https://informabr.cgu.gov.br/PedidosLai/DetalhePedido?id=6511765`).
* **Como corrigir / investigar:** Solicitar ao autor/tutor do exercício o arquivo local ou transcrição do vídeo `FSAbbH5Yx4s` (caso seja material interno/não listado) e complementar a leitura da Resolução CODEFAT nº 957/2022 pelo link direto do Portal FAT acima indicado.

---

### `AV1-08` — Lacuna sobre a Carta de Serviços ao Usuário (Lei nº 13.460/2017) e ausência de SLA público para o canal telefônico
* **Trecho exato da pesquisa:**
  > *"Também não foram encontradas bases confiáveis para afirmar tempos médios de espera do 0800, taxa de abandono, disponibilidade efetiva além do horário institucional divulgado, número de opções de menu, quantidade de tentativas de identificação, índice de resolução, transferência entre atendentes ou duração de chamada."* (Seção *Pontos de falha e nível de evidência*)
* **Análise e evidência:** A pesquisa constata a ausência de métricas e SLAs públicos do `0800 726 0207`, mas não identifica a **razão normativa/institucional** documentada pela própria CAIXA: em sua página de *Acesso à Informação — Ações e Programas*, a CAIXA declara formalmente que, em relação à obrigatoriedade de publicação da Carta de Serviços prevista na Lei nº 13.460/2017, *"apenas a exploração das Loterias se configura como tal"*, não publicando Carta de Serviços com compromissos de tempo de espera ou padrões de atendimento para os serviços de agente pagador (Seguro-Desemprego / Abono Salarial).
* **Efeito no Blueprint:** Explica estruturalmente a ausência de indicadores de desempenho e padrões de qualidade (SLAs) na camada de *Suporte / Governança* do blueprint AS-IS, transformando uma simples "falta de dados encontrados" em um achado institucional verificável sobre transparência e governança do serviço.
* **Fonte verificável:** CAIXA — *Ações e Programas / Carta de Serviços* (`https://www.caixa.gov.br/acesso-a-informacao/Paginas/acoes-e-programas.aspx`).
* **Como corrigir / investigar:** Registrar na seção de *Bastidores* e *Pontos de Falha* que a CAIXA não publica Carta de Serviços (Lei nº 13.460/2017) para o Seguro-Desemprego, o que explica a inexistência de prazos ou padrões públicos divulgados para o atendimento telefônico `0800 726 0207`.

---

## 3. Verificação dos Critérios Específicos da Auditoria

| Critério avaliado | Parecer da Auditoria |
|---|---|
| **Separação de papéis (Agente Pagador vs. Gestão vs. Operação da URA)** | **Adequado, com ressalva.** A pesquisa distingue bem a gestão/concessão (MTE), o processamento tecnológico (Dataprev) e o pagamento (CAIXA). Contudo, subestimou que o Contrato nº 07/2026 prevê o atendimento ao público como serviço acessório contratado pelo MTE (`AV1-01`). |
| **Contaminação por evidências de outro canal ou outra época** | **Excelente controle metodológico.** O texto recusou expressamente importar o fluxo de URA de publicações antigas da CAIXA e isolou os achados do Acórdão TCU nº 1.621/2026 (referentes ao canal digital do MTE) como contexto de ecossistema, sem atribuí-los indevidamente à telefonia. |
| **Manutenção do recorte da consulta telefônica** | **Mantido.** O requerimento completo do Seguro-Desemprego foi corretamente demarcado como externo à jornada AS-IS. Recomenda-se apenas explicitar o telefone `158` (MTE) como canal telefônico paralelo nas bordas da jornada (`AV1-02`). |
| **Distinção entre proposta Canal GOV (TO-BE) e operação atual (AS-IS)** | **Mantida.** Nenhuma funcionalidade de integração futura ou proposta do Canal GOV foi misturada à operação vigente de dezembro de 2026. |

---

## 4. Plano de Ação Recomendado antes da Modelagem do Blueprint AS-IS

1. **Ajuste documental imediato (sem necessidade de campo):** Incorporar os achados `AV1-01` (obrigações de atendimento e suboperações no Contrato nº 07/2026), `AV1-02` (canal `158` do MTE), `AV1-03` (batimento de CPF e abertura automática de Caixa Tem no backstage), `AV1-04` (citação do art. 12, parágrafo único, da Resolução CODEFAT nº 957/2022) e `AV1-08` (ausência de Carta de Serviços CAIXA para o benefício).
2. **Refinamento da Matriz de Camadas:** Limpar a coluna de *Evidências físicas, sonoras ou digitais percebidas* (`AV1-06`), restringindo-a a artefatos concretos (incluindo documentos/identificadores prévios como CPF e NIS/PIS, conforme `AV1-05`).
3. **Verificação em campo / recuperação de fonte:** Realizar a chamada controlada prevista na pesquisa (com roteiro de observação sem dados pessoais no artefato final) para preencher a árvore de menus, chave de autenticação (CPF ou NIS) e protocolo, e verificar junto ao tutor o acesso ao vídeo `FSAbbH5Yx4s` (`AV1-07`).