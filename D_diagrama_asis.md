# Diagrama AS-IS · Consulta de parcelas do Seguro-Desemprego pelo Caixa Cidadão

O [blueprint](C_blueprint_asis.md) define seis etapas que vão da dúvida do trabalhador até o encerramento da tentativa pelo **0800 726 0207**. O desenho aplica a convenção aprovada na [rodada 6 da entrevista](C_grill_transcript.md#rodada-6--relações-no-diagrama).

```mermaid
flowchart TB
    subgraph J["Jornada do trabalhador"]
        direction TB
        E1["E1 · Perceber a dúvida"]
        E2["E2 · Encontrar o número"]
        E3["E3 · Discar"]
        E4["E4 · Tentar consultar a parcela pelo Caixa Cidadão"]
        E5{"E5 · A resposta esclareceu a dúvida?"}
        E6A["E6 · Encerrar com esclarecimento"]
        E6B["E6 · Encerrar sem esclarecimento"]

        E1 -->|"procura um canal"| E2
        E2 -->|"usa o número publicado pela Caixa"| E3
        E3 -->|"liga para 0800 726 0207"| E4
        E4 -->|"se não receber retorno"| E5
        E5 -->|"sim"| E6A
        E5 -->|"não ou sem retorno"| E6B
    end

    subgraph A["Frontstage · Atendimento da Caixa"]
        CC["Caixa Cidadão · 0800 726 0207<br/>Atendimento eletrônico e humano anunciados"]
    end

    E4 -->|"trabalhador solicita informação sobre a parcela"| CC
    CC -->|"retorno ou orientação ao trabalhador, quando disponível"| E5

    F01["F-01 · Parcela marcada como paga no serviço digital e crédito não confirmado"]
    F01 -.->|"pode motivar a dúvida"| E1

    subgraph P["Caminhos posteriores escolhidos pelo trabalhador"]
        direction LR
        ALT["Decide buscar mais informações"]
        C158["Central Alô Trabalho · 158 do MTE"]
        APPS["Aplicativos oficiais de acompanhamento"]
        ALT -->|"pode telefonar"| C158
        ALT -->|"pode consultar"| APPS
    end

    CX -.->|"a Caixa oferece o canal à população"| CC
    MTE -.->|"opera a Central Alô Trabalho"| C158

    E6B -->|"se resolver continuar a busca"| ALT

    subgraph B["Retaguarda documentada do benefício"]
        direction LR
        DAT["Dataprev · apoio ao processamento do benefício"]
        MTE["MTE · emite parcelas e envia lotes"]
        CX["Caixa · agente pagador"]
        DAT -->|"apoio tecnológico ao benefício"| MTE
        MTE -->|"envia os lotes de parcelas"| CX
        CX -->|"informa ao sistema os documentos pagos e não pagos"| MTE
    end

    classDef contexto fill:#fff2cc,stroke:#83600e,color:#332600
    class F01 contexto
```

**Como ler as relações**

| Origem → destino | O que a relação representa |
| --- | --- |
| F-01 → E1 | Uma divergência observada pelo TCU no serviço digital pode motivar a busca do trabalhador. A seta pontilhada representa essa influência possível. |
| E3 → E4 → Caixa Cidadão | O trabalhador liga para o 0800 e tenta consultar a parcela. O Caixa Cidadão é o canal da Caixa que recebe a solicitação quando a ligação se estabelece. A Caixa anuncia atendimento eletrônico e humano. A modalidade que recebe a consulta de parcelas em cada chamada e o menu vigente estão a confirmar. |
| Caixa Cidadão → E5 | Quando há retorno, é pelo próprio atendimento do Caixa Cidadão que ele chega ao trabalhador, que avalia se a informação ou orientação resolveu a dúvida. Se ficar sem retorno, o trabalhador também pode encerrar a tentativa. O conteúdo e a origem técnica da informação comunicada estão a confirmar. |
| E5 → E6 | A avaliação do trabalhador distingue dois desfechos da mesma etapa. O modelo abrange retorno insuficiente, ausência de retorno e esclarecimento. |
| E6 → 158 ou aplicativos | Se a dúvida persistir, o trabalhador pode procurar outro canal após desligar. As setas partem de sua decisão. |
| Caixa → Caixa Cidadão e MTE → 158 | As setas pontilhadas identificam os órgãos que disponibilizam cada canal. O 158 atende o trabalhador em um novo contato, caso ele o procure. |
| MTE → Caixa e Caixa → MTE | Envio de lotes e retorno de registros do agente pagador, conforme art. 65, caput e § 4º, da Resolução 957/2022. |
| Dataprev → MTE | Apoio tecnológico ao processamento do benefício. A conexão da central telefônica com esses sistemas permanece em aberto. |

Fontes e limites de evidência estão na [pesquisa v3](B_relatorio_assistente_v3.md) e no [blueprint](C_blueprint_asis.md).

Na [última rodada da entrevista](C_grill_transcript.md#rodada-13--encerrar-sem-esclarecimento), Lucimar também cogitou recorrer à Ouvidoria, registrar um boletim de ocorrência e procurar órgãos de fiscalização. Essas ações dependem da decisão do trabalhador após E6 e ficam fora do atendimento telefônico mapeado.
