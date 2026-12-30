# Hands-on | Busca semântica com Amazon Bedrock Knowledge Bases e Amazon S3 Vectors

[English](README.md) · **VectorPilot** · AIP-C01 · Skill 1.4.1

Quem escreve um manual de suporte talvez use o título “Superaquecimento do processador”. Já quem abre um chamado provavelmente vai dizer que o computador está esquentando. Como encontrar o procedimento certo se as palavras são diferentes?

Na busca semântica, um modelo transforma a pergunta e os documentos em listas de números chamadas **embeddings**. A comparação desses vetores ajuda a encontrar trechos de sentido parecido. Só que, mesmo quando nenhum manual responde à pergunta, algum deles ainda vai ser o mais próximo.

## Conhecendo o VectorPilot

O VectorPilot é uma central de consulta a manuais que vamos montar no próprio console AWS. Imagine que você faz parte da equipe de suporte e precisa orientar um colega. Dois procedimentos mencionam um notebook que desliga sozinho. Um trata de calor excessivo e o outro, de falha na alimentação.

> Meu notebook desliga quando tiro da tomada. Qual código devo informar ao suporte?

Qual dos dois manuais você abriria? Primeiro vamos observar a ordem dos resultados. Depois vamos pedir uma resposta ao Amazon Nova Lite e conferir de onde saiu o código. O exercício usa dados fictícios e dispensa uma aplicação separada.

## Arquitetura | Documentos e vetores no Amazon S3

![Dois buckets na mesma região cumprem funções diferentes.](architecture/1-pt.png)

*Dois buckets na mesma região cumprem funções diferentes.*

1. Pelo **console AWS**, você envia quatro arquivos e inicia a sincronização.
2. Um **bucket de uso geral do S3** guarda os textos originais.
3. O **Amazon Bedrock Knowledge Bases** assume um papel de serviço para ler os textos e invocar o Titan.
4. Um **bucket do S3 Vectors** guarda o índice usado para localizar conteúdos relacionados.

<details><summary>Mermaid · Data flow / Fluxo de dados</summary>

```mermaid
flowchart LR
 S[Amazon S3] -->|Sync| K[Bedrock Knowledge Bases]
 K --> T[Titan Text Embeddings V2]
 T --> K
 K <-->|PutVectors / QueryVectors| V[S3 Vectors]
 C[AWS Console] -->|Retrieve| K
 K -. RetrieveAndGenerate .-> N[Amazon Nova Lite]
```

</details>

## Antes de começar

- [ ] Entre no [console AWS](https://console.aws.amazon.com/) com uma identidade de laboratório. Mantenha **US East (N. Virginia)**, `us-east-1`, em todas as etapas.
- [ ] Confira se pode criar e excluir os dois tipos de bucket, o índice, a base e a fonte de dados. Você também precisa de acesso para sincronizar, recuperar trechos, gerar respostas, invocar o Nova Lite e passar o papel de serviço. Se não administra o IAM, peça ajuda na etapa 3.
- [ ] Reserve de 30 a 45 minutos. Você pode fazer tudo pelo navegador, sem CLI nem CloudFormation.

**Custo** · Estimativa inferior a US$ 1 para este teste em us-east-1 (dezembro de 2026), com limpeza logo em seguida. Entram na conta armazenamento, requisições, texto enviado ao Titan e tokens do Nova. Consulte os preços do [S3](https://aws.amazon.com/s3/pricing/) e do [Bedrock](https://aws.amazon.com/bedrock/pricing/) antes de ampliar o teste.

## Conhecendo a estrutura do projeto

📂 `samples/` · Envie apenas estes quatro arquivos.  
📄 [thermal.txt](samples/thermal.txt) · TERM-17, aquecimento.  
📄 [battery.txt](samples/battery.txt) · BAT-23, alimentação.  
📄 [wifi.txt](samples/wifi.txt) · NET-31, rede sem fio.  
📄 [display.txt](samples/display.txt) · VID-08, monitor externo.

☁️ Comece em **Create bucket** para guardar os originais. Em seguida, crie o índice vetorial e conecte os dois pelo Bedrock. Os arquivos em `iam/` são modelos de políticas. Baixar o repositório não cria recursos.

## Passo a passo pelo console

### 1. Envie os manuais

No GitHub, clique em **Code → Download ZIP**, descompacte e abra `samples/`. Leia os dois primeiros procedimentos para saber qual código esperar. Em **Amazon S3 → General purpose buckets → Create bucket**, escolha **General purpose** e digite `vectorpilot-docs-<sufixo>`. Troque o trecho entre os sinais, incluindo os sinais, por letras minúsculas e números exclusivos. Guarde o sufixo para a próxima etapa.

![O primeiro bucket recebe os textos originais.](images/infra-create-01.png)

*O primeiro bucket recebe os textos originais.*

Mantenha as ACLs desativadas, **Block all public access** marcado, o versionamento desativado para o exercício e a criptografia SSE-S3. O Bedrock vai ler os arquivos pelo IAM. Clique em **Create bucket**.

![O papel de serviço permite a leitura sem tornar os manuais públicos.](images/infra-create-02.png)

*O papel de serviço permite a leitura sem tornar os manuais públicos.*

Abra o bucket, clique em **Upload → Add files** e escolha diretamente os quatro TXT. Confira o destino. Se você enviar o projeto inteiro, os prints e as políticas também entrarão no escopo da ingestão.

![Os quatro arquivos estão prontos para envio.](images/infra-create-03.png)

*Os quatro arquivos estão prontos para envio.*

Clique em **Upload** e aguarde os quatro envios. Se algum falhar, reenvie apenas o arquivo afetado.

![Cada envio terminou com o status Succeeded.](images/infra-console-04.png)

*Cada envio terminou com o status Succeeded.*

Clique em **Close** e confira **Objects**. Os arquivos devem aparecer na raiz, sem o prefixo `samples/`.

![A fonte contém apenas os quatro manuais.](images/infra-console-05.png)

*A fonte contém apenas os quatro manuais.*

### 2. Crie o bucket vetorial e o índice

Em **S3 → Vector buckets → Create vector bucket**, use `vectorpilot-vectors-<sufixo>`. Mantenha **Don’t specify encryption type** para usar a criptografia padrão SSE-S3. Clique em **Create vector bucket**.

![O bucket vetorial tem nome e configuração de criptografia próprios.](images/infra-create-06.png)

*O bucket vetorial tem nome e configuração de criptografia próprios.*

Abra o novo bucket e clique em **Create vector index**. Digite `vectorpilot-manuals`, informe `1024` em **Dimension** e mantenha **Cosine**. Cada vetor do Titan terá 1.024 números. O cosseno compara a direção dos vetores. Se o modelo gerar outra quantidade de números, a gravação no índice vai falhar.

![Confira a dimensão antes de criar o índice.](images/infra-create-07.png)

*Confira a dimensão antes de criar o índice.*

Na aba **Non-filterable metadata**, use **Add key** duas vezes. Coloque uma chave em cada campo. Assim o texto original e os metadados do Bedrock ficam fora do limite reservado aos campos usados em filtros. Essa lista não pode ser alterada depois da criação.

```text
AMAZON_BEDROCK_METADATA
AMAZON_BEDROCK_TEXT
```

![As duas chaves ficam na aba Non-filterable metadata.](images/infra-create-08.png)

*As duas chaves ficam na aba Non-filterable metadata.*

Mantenha a criptografia padrão e clique em **Create vector index**. Confira se `vectorpilot-manuals` aparece no bucket. Veja o [exemplo de configuração da AWS](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/tutorial-build-rag-with-bedrock.html).

![Revise a criptografia e conclua a criação do índice.](images/infra-create-09.png)

*Revise a criptografia e conclua a criação do índice.*

### 3. Autorize o Bedrock a acessar os recursos

Você usa seu login para operar o console. Para ler os manuais e atualizar o índice, o Bedrock precisa de um **papel de serviço do IAM**. Abra os dois arquivos JSON em um editor de texto. Substitua `ACCOUNT_ID` pelos 12 dígitos da conta, `DOCS_BUCKET` pelo nome do bucket de uso geral e `VECTOR_BUCKET` pelo nome do bucket vetorial. Use os nomes sem `s3://`.

1. Acesse **IAM → Roles → Create role → Custom trust policy**. Cole [trust.json](iam/trust.json). A política permite que o Bedrock assuma o papel para bases da sua conta nessa região.
2. Clique em **Next** duas vezes, sem marcar políticas gerenciadas. Dê ao papel o nome `VectorPilotBedrockRole` e clique em **Create role**.
3. Abra o papel e vá a **Add permissions → Create inline policy → JSON**. Substitua o conteúdo pelo [data-access.json](iam/data-access.json). Clique em **Next**, informe `VectorPilotDataAccess` e selecione **Create policy**.

Na execução, o papel tinha acesso aos índices do bucket exclusivo. O exemplo restringe esse acesso ao índice `vectorpilot-manuals`. Seu usuário precisa de `iam:PassRole` para passar esse papel. Depois de criar a base, você pode substituir o asterisco de `knowledge-base/*` pelo ID dela na política de confiança. Consulte as [permissões do Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-permissions.html).

### 4. Conecte os documentos ao índice

Em **Amazon Bedrock → Knowledge Bases**, clique na seta ao lado de **Create Managed KB** e escolha **Unstructured Vector Store KB**. Esse caminho permite selecionar o modelo de embeddings e o índice que você acabou de criar.

![Abra o menu ao lado do botão principal de criação.](images/infra-create-10.png)

*Abra o menu ao lado do botão principal de criação.*

Digite `VectorPilot`, marque **Use an existing service role**, selecione `VectorPilotBedrockRole` e mantenha **Amazon S3** como fonte. Clique em **Next**.

![Confira qual papel vai ler os documentos.](images/infra-create-11.png)

*Confira qual papel vai ler os documentos.*

Em **Data source name**, digite `vectorpilot-manuals`. Marque **This AWS account** e use **Browse S3** para selecionar o bucket de uso geral. A URI começa com `s3://vectorpilot-docs-`. Mantenha **Amazon Bedrock default parser** para ler texto simples.

![A URI aponta para os arquivos originais.](images/infra-create-12.png)

*A URI aponta para os arquivos originais.*

Abra **Chunking strategy**. Um chunk é a unidade de texto que a busca pode devolver. Um livro inteiro talvez precise de muitos trechos. Aqui os procedimentos já estão separados em arquivos.

![O menu mostra as formas de dividir um documento.](images/infra-create-13.png)

*O menu mostra as formas de dividir um documento.*

Escolha **No chunking** e clique em **Next**. Assim o código de suporte fica junto das instruções. Para mudar a estratégia depois, será preciso criar outra fonte.

![Cada manual curto permanece inteiro.](images/infra-create-14.png)

*Cada manual curto permanece inteiro.*

Em **Embeddings model**, escolha **Select model → Amazon → Titan Text Embeddings V2 → Apply**. O Titan representa o texto em números. Você vai escolher o modelo que redige as respostas na etapa 7.

![O Titan Text Embeddings V2 converte textos em vetores.](images/infra-create-15.png)

*O Titan Text Embeddings V2 converte textos em vetores.*

Expanda **Additional configurations**. Confira **Floating-point vector embeddings** e **1024**. Marque **Use an existing vector store** para reaproveitar o índice.

![A saída do modelo tem a dimensão definida na etapa 2.](images/infra-create-16.png)

*A saída do modelo tem a dimensão definida na etapa 2.*

Abra **Select a vector store** e escolha **S3 Vectors**. A criação rápida provisionaria outro armazenamento.

![Selecione S3 Vectors entre as opções disponíveis.](images/infra-create-17.png)

*Selecione S3 Vectors entre as opções disponíveis.*

Clique em **Browse S3**, marque o círculo ao lado de `vectorpilot-vectors-…` e clique em **Choose**. Aguarde o carregamento da lista de índices.

![O ARN identifica o bucket vetorial.](images/infra-create-18.png)

*O ARN identifica o bucket vetorial.*

Em **S3 vector index ARN**, escolha a entrada terminada em `/index/vectorpilot-manuals`. Clique em **Next**. Na revisão, confira o papel e a URI de origem.

![Primeiro confira quais documentos o Bedrock vai ler.](images/infra-create-19.png)

*Primeiro confira quais documentos o Bedrock vai ler.*

Role a página. O valor **NO** em chunking é intencional. Confirme **Titan**, **1024** e os dois ARNs do S3 Vectors. Clique uma vez em **Create Knowledge Base** e aguarde **Available**.

![A revisão mostra o modelo e o índice de destino.](images/infra-create-20.png)

*A revisão mostra o modelo e o índice de destino.*

### 5. Indexe os manuais

![Como um manual se transforma em um vetor pesquisável.](architecture/2-pt.png)

*Como um manual se transforma em um vetor pesquisável.*

1. O S3 fornece `thermal.txt`.
2. O parser lê o arquivo inteiro.
3. O Titan transforma o trecho em vetor.
4. O Bedrock grava o vetor e o texto associado no índice. O processo se repete para cada arquivo.

**Available** indica que a base existe. Para carregar o conteúdo, marque a caixa ao lado de `vectorpilot-manuals` em **Data source** e clique em **Sync**. Aguarde a conclusão. Se alterar um arquivo depois, sincronize novamente.

![Selecionar a fonte habilita Sync. Esta tela foi reaberta após a ingestão.](images/infra-console-21.png)

*Selecionar a fonte habilita Sync. Esta tela foi reaberta após a ingestão.*

Clique no nome da fonte. Em **Sync history**, a primeira execução mostrou **4 lidos, 4 adicionados e 0 falhas**. Uma nova sincronização sem mudanças pode mostrar zero adições.

![Compare Scanned, Added e Failed na mesma execução.](images/infra-console-22.png)

*Compare Scanned, Added e Failed na mesma execução.*

Desça até **Documents** e confira cada URI. Se a lista estiver vazia com um aviso de permissão, confira `bedrock:ListKnowledgeBaseDocuments` para essa base.

![Os quatro documentos chegaram a INDEXED.](images/infra-console-23.png)

*Os quatro documentos chegaram a INDEXED.*

### 6. Compare seis buscas

![O caminho de uma consulta.](architecture/3-pt.png)

*O caminho de uma consulta.*

1. Você digita uma pergunta.
2. O Titan usa o mesmo modelo da ingestão para representá-la.
3. O S3 Vectors encontra vetores próximos.
4. O Bedrock devolve os trechos associados. Até aqui nenhum modelo redigiu uma resposta.

Volte a **VectorPilot → Test** e marque **Standard retrieval only**. Assim você consegue avaliar as fontes antes de ler uma resposta gerada.

![Comece apenas pela recuperação.](images/infra-console-24.png)

*Comece apenas pela recuperação.*

Expanda **Source chunks** e digite `2`. Para cada pergunta abaixo, clique em **Run** e abra **Details** na resposta correspondente. O painel pode continuar mostrando a consulta anterior. Leia o primeiro trecho e expanda **Source chunk 2** para conferir o segundo.

![O limite é de dois trechos por consulta.](images/infra-console-25.png)

*O limite é de dois trechos por consulta.*

**A · Título exato.** Digite `Superaquecimento do processador`. Esse controle verifica se a busca encontra o manual pelo próprio título.

![O KB-101 ficou em primeiro com 0,80.](images/infra-verify-26.png)

*O KB-101 ficou em primeiro com 0,80.*

**B · Linguagem cotidiana.** Tente `Meu computador está esquentando muito`. Quem abriu o chamado não usou o termo técnico. O procedimento continua o mesmo?

![A paráfrase manteve o KB-101 em primeiro lugar.](images/infra-verify-27.png)

*A paráfrase manteve o KB-101 em primeiro lugar.*

**C · Dois sintomas.** Digite `Notebook desligando quando fica quente`. Os dois manuais falam de desligamento. O detalhe que diferencia os casos é o calor.

![O procedimento de aquecimento ficou à frente do de bateria.](images/infra-verify-28.png)

*O procedimento de aquecimento ficou à frente do de bateria.*

**D · Informação ausente.** Pergunte `Como solicitar férias?`. Nenhum manual técnico explica esse processo. Mesmo assim, observe o que a busca trouxe.

![Wi-Fi ficou em primeiro. Nenhum dos dois trechos responde à pergunta.](images/infra-verify-29.png)

*Wi-Fi ficou em primeiro. Nenhum dos dois trechos responde à pergunta.*

**E · Um erro real de ordenação.** Digite `Meu notebook desliga quando tiro da tomada. Qual código devo informar ao suporte?`. Esperamos o KB-102. Confira os dois resultados antes de decidir.

![Aquecimento marcou 0,77 e alimentação, 0,74. O manual correto ficou em segundo.](images/infra-verify-30.png)

*Aquecimento marcou 0,77 e alimentação, 0,74. O manual correto ficou em segundo.*

**F · Especifique o sintoma.** Tente `O notebook desliga ao retirar o carregador. Como testar a bateria?`. Mencionar a bateria muda a ordem, mas também fornece uma pista que o usuário talvez não tenha.

![O procedimento de bateria passou para o primeiro lugar.](images/infra-verify-31.png)

*O procedimento de bateria passou para o primeiro lugar.*

#### Resultados desta execução

| Consulta | Primeiro | Segundo |
|---|---|---|
| A | KB-101 · 0.80 | KB-102 · 0.63 |
| B | KB-101 · 0.70 | KB-102 · 0.60 |
| C | KB-101 · 0.78 | KB-102 · 0.68 |
| D | KB-103 · 0.54 | KB-102 · 0.52 |
| E | KB-101 · 0.77 | KB-102 · 0.74 |
| F | KB-102 · 0.78 | KB-101 · 0.71 |

Das cinco consultas com resposta nos manuais, quatro trouxeram o procedimento certo em primeiro. Nas cinco, ele apareceu entre os dois primeiros. Repetimos as buscas com o limite padrão de cinco. Voltaram os quatro manuais e a ordem dos dois primeiros se manteve. A amostra é pequena. Um score de 0,77 não significa 77% de chance de acerto.

### 7. Confira a resposta na fonte

Mude para **Standard retrieval with answer generation**. Em **Select model**, escolha **Amazon → Nova Lite 1.0 → On-demand → Apply**. Agora o modelo pode redigir uma resposta usando os trechos recuperados. Essa combinação é conhecida como geração aumentada por recuperação, ou RAG.

![O Nova Lite redige a resposta. O Titan continua responsável pelos embeddings.](images/infra-console-32.png)

*O Nova Lite redige a resposta. O Titan continua responsável pelos embeddings.*

Mantenha o limite em dois e repita **E** sem acrescentar a palavra “bateria”. Se tivéssemos usado só o primeiro trecho da busca anterior, o manual correto teria ficado de fora.

![Mantenha a pergunta original e o mesmo limite de trechos.](images/infra-console-33.png)

*Mantenha a pergunta original e o mesmo limite de trechos.*

Clique em **Run → Details**. O Nova Lite respondeu **BAT-23**. Abra a citação e compare com [battery.txt](samples/battery.txt). A referência [1] identifica a fonte usada na resposta. Ela não indica que o manual ficou em primeiro no teste E.

![O trecho citado do KB-102 contém BAT-23.](images/infra-verify-34.png)

*O trecho citado do KB-102 contém BAT-23.*

Repita **D**. No teste, o Nova Lite devolveu um texto parecido com `Action: GlobalDataSource.search(...)`, sem citar nenhum trecho. Esse texto não comprova que houve uma busca externa. A resposta falhou. Numa central de suporte, seria melhor informar que a base não cobre férias e encaminhar a pessoa ao RH.

![Nenhuma fonte citada para uma pergunta fora do escopo.](images/infra-verify-35.png)

*Nenhuma fonte citada para uma pergunta fora do escopo.*

### 8. Remova os recursos na ordem correta

Feche o painel de testes. Em **Bedrock → Knowledge Bases → VectorPilot**, clique em **Delete**, digite `delete` e confirme. Mantenha o papel de serviço e o índice disponíveis até a exclusão terminar.

![Confira o nome da base antes de confirmar.](images/infra-cleanup-36.png)

*Confira o nome da base antes de confirmar.*

Atualize a lista até o VectorPilot desaparecer. Os buckets criados separadamente continuam existindo.

![O VectorPilot já não aparece na lista de bases.](images/infra-cleanup-37.png)

*O VectorPilot já não aparece na lista de bases.*

Abra **S3 → Vector buckets**, entre no seu bucket, selecione `vectorpilot-manuals` e clique em **Delete**. Digite `confirm` e clique em **Delete vector index**.

![Selecione o índice dentro do bucket exclusivo do lab.](images/infra-cleanup-38.png)

*Selecione o índice dentro do bucket exclusivo do lab.*

Confira se a lista de índices ficou vazia. Se a exclusão falhar, verifique se a base já foi removida.

![O S3 confirma a exclusão do índice.](images/infra-cleanup-39.png)

*O S3 confirma a exclusão do índice.*

Volte a **Vector buckets**, selecione o bucket do lab, clique em **Delete**, digite `confirm` e escolha **Delete vector bucket**.

![O bucket vetorial foi excluído.](images/infra-cleanup-40.png)

*O bucket vetorial foi excluído.*

Em **General purpose buckets**, abra o bucket dos documentos e selecione somente os quatro TXT. Como o versionamento ficou desativado, você evita a permissão adicional de listar versões exigida pelo botão **Empty**.

![Confira os quatro nomes antes de excluir.](images/infra-cleanup-41.png)

*Confira os quatro nomes antes de excluir.*

Clique em **Delete**, digite `permanently delete` e confirme em **Delete objects**. Aguarde a mensagem de sucesso.

![A confirmação mostra quais arquivos serão removidos.](images/infra-cleanup-42.png)

*A confirmação mostra quais arquivos serão removidos.*

Volte a **General purpose buckets**. Selecione o bucket vazio do lab, clique em **Delete**, digite o nome exato e confirme em **Delete bucket**.

![Use o nome do seu bucket na confirmação.](images/infra-cleanup-43.png)

*Use o nome do seu bucket na confirmação.*

Pesquise o nome novamente. Se criou um papel IAM exclusivo para a prática, exclua-o depois de verificar que ninguém mais o utiliza. Para reutilizá-lo, revise os ARNs dos buckets, o nome do índice e as políticas vinculadas ao ID da base antiga.

![A busca pelo nome do bucket não retorna resultados.](images/infra-cleanup-44.png)

*A busca pelo nome do bucket não retorna resultados.*

## Se algo der errado

- **AccessDenied** · Confira quem recebeu o erro. O usuário lista buckets e inicia a sincronização. O papel de serviço lê objetos, invoca o Titan e grava vetores. Após mudanças no IAM, aguarde a propagação e recarregue a página.
- **Índice ausente** · Use **Browse S3** e marque o círculo de seleção. Confira a região, as 1.024 dimensões e o ARN do índice.
- **Busca vazia** · Confira **Sync history**, o prefixo e **Documents**. Abra **Details** na consulta mais recente. Veja [como testar a base](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-test.html).

## Dicas para o exame

Se o trecho correto não aparece, investigue a ingestão, a divisão dos documentos e a busca. Se ele aparece e o modelo ainda inventa uma regra, avalie como a resposta usa as fontes e como a aplicação trata a falta de evidência. O teste D mostra por que encontrar um vizinho próximo não basta para responder.

## Resumo e conclusão

A descrição informal levou ao guia de aquecimento. A pergunta sobre tirar o notebook da tomada revelou um erro na ordem dos resultados. Com dois trechos, o Nova Lite conseguiu citar o procedimento da bateria e devolver BAT-23. Antes de escolher um limite para uma central real, reúna chamados representativos, identifique os manuais esperados e inclua perguntas que a base deve deixar sem resposta.

*Capturas do console em us-east-1. Algumas telas de configuração foram reabertas para retirar o ponteiro. Os scores e as respostas são exemplos observados e podem variar.*