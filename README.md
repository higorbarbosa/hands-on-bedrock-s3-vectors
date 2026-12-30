# Hands-on | Semantic search with Amazon Bedrock Knowledge Bases and Amazon S3 Vectors

[Português (Brasil)](README.pt-BR.md) · **VectorPilot** · AIP-C01 · Skill 1.4.1

A support team might file a repair procedure under “processor overheating.” Someone opening a ticket is more likely to say their laptop gets hot. How does a search engine find that procedure when the words differ?

Semantic search represents both the question and the documents as lists of numbers called **embeddings**. Comparing these vectors helps find related passages. There’s a catch. Even if none of the manuals answers the question, one will still be the closest match.

## Meet VectorPilot

VectorPilot is a small help desk experiment you run entirely in the AWS console. Imagine you’re deciding which troubleshooting guide to send an employee. Two procedures mention a laptop shutting down. One points to heat, the other to a battery problem.

> Meu notebook desliga quando tiro da tomada. Qual código devo informar ao suporte?

The employee is asking which support code to use when unplugging the laptop makes it shut down. First inspect what search returns. Then let Amazon Nova Lite answer and check its citation. All four manuals and six queries stay in Portuguese in both editions so you can reproduce the same comparison.

## Architecture | Documents and vectors in Amazon S3

![Two buckets serve different purposes in the same Region.](architecture/1-en.png)

*Two buckets serve different purposes in the same Region.*

1. In the **AWS console**, you upload four files and start synchronization.
2. A general purpose **S3 bucket** holds the original text.
3. **Amazon Bedrock Knowledge Bases** assumes a service role to read the text and invoke Titan.
4. An **S3 Vectors** bucket holds the index used to find related content.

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

## Before you start

- [ ] Sign in to the [AWS console](https://console.aws.amazon.com/) with a lab identity. Select **US East (N. Virginia)**, `us-east-1`, throughout.
- [ ] Confirm you can create and delete both kinds of buckets, the index, the knowledge base and its data source. You also need permission to sync, retrieve, generate, invoke Nova Lite and pass the service role. Ask an administrator to prepare step 3 if you cannot manage IAM.
- [ ] Allow 30–45 minutes. No CLI, local runtime or CloudFormation required.

**Cost** · Estimated under US$1 for this small run in us-east-1 (December 2026), assuming prompt cleanup. Storage and requests, embedding input and Nova tokens are metered. Review [S3 pricing](https://aws.amazon.com/s3/pricing/) and [Bedrock pricing](https://aws.amazon.com/bedrock/pricing/) before scaling up.

## Explore the project

📂 `samples/` · Only upload these four files.  
📄 [thermal.txt](samples/thermal.txt) · TERM-17, heat.  
📄 [battery.txt](samples/battery.txt) · BAT-23, power loss.  
📄 [wifi.txt](samples/wifi.txt) · NET-31, wireless access.  
📄 [display.txt](samples/display.txt) · VID-08, external display.

☁️ Start with **Create bucket** for the originals. You’ll create the vector index separately, then connect both through Bedrock. The files in `iam/` are policy templates. Nothing runs when you download the repository.

## Console walkthrough

### 1. Upload the manuals

On GitHub, choose **Code → Download ZIP**, extract it and open `samples/`. Read the first two procedures before testing so you know which code to expect. In **Amazon S3 → General purpose buckets → Create bucket**, choose **General purpose** and enter `vectorpilot-docs-<suffix>`. Replace the entire placeholder with a unique lowercase suffix and reuse it below.

![The first bucket holds plain text.](images/infra-create-01.png)

*The first bucket holds plain text.*

Keep ACLs disabled, **Block all public access** checked, versioning disabled for this exercise and SSE-S3 encryption. Bedrock will read the files through IAM. Click **Create bucket**.

![Public access stays blocked while the service role reads the files.](images/infra-create-02.png)

*Public access stays blocked while the service role reads the files.*

Open the bucket, choose **Upload → Add files**, select the four TXT files directly and check the destination. If you upload the whole project, screenshots and policy files will also enter the ingestion scope.

![Four small files are ready to upload.](images/infra-create-03.png)

*Four small files are ready to upload.*

Click **Upload** and wait for four successes. Retry individual failures before continuing.

![Each upload finished with Succeeded.](images/infra-console-04.png)

*Each upload finished with Succeeded.*

Choose **Close** and open **Objects**. The files should be at the root, without a `samples/` prefix.

![The source contains exactly the four manuals.](images/infra-console-05.png)

*The source contains exactly the four manuals.*

### 2. Create a vector bucket and index

Open **S3 → Vector buckets → Create vector bucket**. Name it `vectorpilot-vectors-<suffix>`. Leave **Don’t specify encryption type** selected for the SSE-S3 default and click **Create vector bucket**.

![The vector bucket has its own name and encryption settings.](images/infra-create-06.png)

*The vector bucket has its own name and encryption settings.*

Open the new bucket and click **Create vector index**. Enter `vectorpilot-manuals`, set **Dimension** to `1024` and keep **Cosine**. Each Titan vector will have 1,024 numbers. Cosine compares their directions. A different length at ingestion would be incompatible with this index.

![Match the dimension to the embedding model before creating the index.](images/infra-create-07.png)

*Match the dimension to the embedding model before creating the index.*

Under **Non-filterable metadata**, click **Add key** twice. Enter one key per field. These fields hold the original passage and Bedrock metadata without consuming the filterable metadata budget. You cannot change this list in place later.

```text
AMAZON_BEDROCK_METADATA
AMAZON_BEDROCK_TEXT
```

![Both keys belong under Non-filterable metadata.](images/infra-create-08.png)

*Both keys belong under Non-filterable metadata.*

Keep the default encryption and click **Create vector index**. Check that `vectorpilot-manuals` appears in the bucket. [AWS configuration example](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/tutorial-build-rag-with-bedrock.html).

![Review encryption and create the index.](images/infra-create-09.png)

*Review encryption and create the index.*

### 3. Give Bedrock access to this lab

Your login operates the console. Bedrock needs a separate **IAM service role** to read the manuals and maintain the index. Open both JSON files in a text editor. Replace `ACCOUNT_ID` with your 12 digits, `DOCS_BUCKET` with the general purpose bucket name and `VECTOR_BUCKET` with the vector bucket name. Use names without `s3://`.

1. **IAM → Roles → Create role → Custom trust policy**. Paste [trust.json](iam/trust.json). This lets Bedrock assume the role for knowledge bases in your account and Region.
2. Click **Next** twice without selecting managed policies. Name the role `VectorPilotBedrockRole` and choose **Create role**.
3. Open the role, then **Add permissions → Create inline policy → JSON**. Replace the editor contents with [data-access.json](iam/data-access.json). Choose **Next**, name it `VectorPilotDataAccess` and click **Create policy**.

The lab role used the dedicated bucket’s indexes. The sample narrows this to `vectorpilot-manuals`. Your operator needs `iam:PassRole` for this role. After creation, you can narrow the trust policy’s `knowledge-base/*` to your specific ID. See [Bedrock service role permissions](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-permissions.html).

### 4. Connect the documents and the index

In **Amazon Bedrock → Knowledge Bases**, open the arrow beside **Create Managed KB** and choose **Unstructured Vector Store KB**. This path lets you select your own embedding model and index.

![Open the menu beside the main creation button.](images/infra-create-10.png)

*Open the menu beside the main creation button.*

Enter `VectorPilot`, choose **Use an existing service role**, select `VectorPilotBedrockRole` and keep **Amazon S3** selected. Click **Next**.

![Check which role will read the documents.](images/infra-create-11.png)

*Check which role will read the documents.*

Set **Data source name** to `vectorpilot-manuals`. Choose **This AWS account** and use **Browse S3** to select the general purpose bucket. Verify the URI starts with `s3://vectorpilot-docs-`. Keep **Amazon Bedrock default parser** for plain text.

![The S3 URI points to the originals, not the index.](images/infra-create-12.png)

*The S3 URI points to the originals, not the index.*

Open **Chunking strategy**. A chunk is the unit search can return. A long book might need many chunks. Our procedures are already separate files.

![The menu offers several ways to split a document.](images/infra-create-13.png)

*The menu offers several ways to split a document.*

Select **No chunking** and choose **Next**. This keeps each support code with its instructions. Changing the strategy later requires a new data source.

![Each short manual remains a single searchable unit.](images/infra-create-14.png)

*Each short manual remains a single searchable unit.*

Under **Embeddings model**, choose **Select model → Amazon → Titan Text Embeddings V2 → Apply**. Titan represents the text numerically. You’ll choose the model that writes answers only in step 7.

![Titan Text Embeddings V2 converts text to vectors.](images/infra-create-15.png)

*Titan Text Embeddings V2 converts text to vectors.*

Expand **Additional configurations**. Verify **Floating-point vector embeddings** and **1024**. Select **Use an existing vector store** to reuse your index.

![The model output matches the index from step 2.](images/infra-create-16.png)

*The model output matches the index from step 2.*

Open **Select a vector store** and choose **S3 Vectors**. Quick creation would provision a separate store.

![Choose S3 Vectors from the existing store options.](images/infra-create-17.png)

*Choose S3 Vectors from the existing store options.*

Click **Browse S3**, mark the circle next to `vectorpilot-vectors-…` and click **Choose**. Wait for the list of indexes to load.

![The bucket ARN identifies the vector storage location.](images/infra-create-18.png)

*The bucket ARN identifies the vector storage location.*

In **S3 vector index ARN**, choose the entry ending in `/index/vectorpilot-manuals`. Click **Next**. On the review page, verify the role and the source URI.

![First verify which documents Bedrock will read.](images/infra-create-19.png)

*First verify which documents Bedrock will read.*

Scroll down. **NO** under chunking is intentional. Confirm **Titan**, **1024** and both S3 Vectors ARNs, then choose **Create Knowledge Base** once. Wait for **Available**.

![The review ties the model and the destination index together.](images/infra-create-20.png)

*The review ties the model and the destination index together.*

### 5. Index the manuals

![How one manual becomes one searchable vector.](architecture/2-en.png)

*How one manual becomes one searchable vector.*

1. S3 supplies `thermal.txt`.
2. The parser reads the entire file.
3. Titan encodes the passage.
4. Bedrock writes the vector and associated text to the index. Repeat for each file.

**Available** means the base exists. To load the content, select the checkbox next to `vectorpilot-manuals` under **Data source** and choose **Sync**. Wait for completion. If you edit a file later, sync again.

![Selecting the source enables Sync. This view was reopened after ingestion.](images/infra-console-21.png)

*Selecting the source enables Sync. This view was reopened after ingestion.*

Click the source name. In **Sync history**, our first run showed **4 scanned, 4 added, 0 failed**. A repeat sync with unchanged files can show zero added.

![Compare Scanned, Added and Failed in the same job.](images/infra-console-22.png)

*Compare Scanned, Added and Failed in the same job.*

Scroll to **Documents**. Check each URI before testing. An empty list alongside a permissions alert calls for checking `bedrock:ListKnowledgeBaseDocuments` on this base.

![All four documents reached INDEXED.](images/infra-console-23.png)

*All four documents reached INDEXED.*

### 6. Compare six searches

![What happens when you submit a question.](architecture/3-en.png)

*What happens when you submit a question.*

1. You enter a question.
2. Titan embeds it using the same model as ingestion.
3. S3 Vectors finds nearby vectors.
4. Bedrock returns the associated passages. No answer has been written yet.

Return to **VectorPilot → Test**. Choose **Standard retrieval only**. This isolates the search step so you can judge the sources before reading a generated answer.

![Start with retrieval only.](images/infra-console-24.png)

*Start with retrieval only.*

Expand **Source chunks** and enter `2`. For each question below, click **Run**, then **Details** on that specific result. The panel can keep showing the previous query. Check the first passage and expand **Source chunk 2** for the runner-up.

![The limit is two passages per query.](images/infra-console-25.png)

*The limit is two passages per query.*

**A · Exact title.** Type `Superaquecimento do processador`. This control checks that the expected guide can be found at all.

![KB-101 came first with 0.80.](images/infra-verify-26.png)

*KB-101 came first with 0.80.*

**B · Everyday language.** Try `Meu computador está esquentando muito`. The user says their computer gets very hot. Does the same procedure come back?

![The paraphrase still retrieved KB-101 first.](images/infra-verify-27.png)

*The paraphrase still retrieved KB-101 first.*

**C · Two symptoms.** Enter `Notebook desligando quando fica quente`. Both manuals discuss shutdowns. Heat is the detail that distinguishes them.

![The heat procedure outranked the battery procedure.](images/infra-verify-28.png)

*The heat procedure outranked the battery procedure.*

**D · Missing information.** Ask `Como solicitar férias?`. None of these technical guides explains how to request vacation. Read what search returned anyway.

![Wi-Fi ranked first. Neither passage answers the question.](images/infra-verify-29.png)

*Wi-Fi ranked first. Neither passage answers the question.*

**E · A real ranking miss.** Enter `Meu notebook desliga quando tiro da tomada. Qual código devo informar ao suporte?`. The expected guide is KB-102. Look at both results before deciding.

![Heat scored 0.77 and power loss 0.74. The correct guide came second.](images/infra-verify-30.png)

*Heat scored 0.77 and power loss 0.74. The correct guide came second.*

**F · Clarify the symptom.** Try `O notebook desliga ao retirar o carregador. Como testar a bateria?`. Naming the battery changes the ranking. It also gives the search a clue the employee might not have.

![The battery procedure moved to first place.](images/infra-verify-31.png)

*The battery procedure moved to first place.*

#### Results from this run

| Query | First | Second |
|---|---|---|
| A | KB-101 · 0.80 | KB-102 · 0.63 |
| B | KB-101 · 0.70 | KB-102 · 0.60 |
| C | KB-101 · 0.78 | KB-102 · 0.68 |
| D | KB-103 · 0.54 | KB-102 · 0.52 |
| E | KB-101 · 0.77 | KB-102 · 0.74 |
| F | KB-102 · 0.78 | KB-101 · 0.71 |

Among the five answerable questions, the right manual came first four times and appeared in the first two all five times. We also ran the queries with the default limit of five. All four manuals appeared and the top two stayed the same. These are observations from four files, not production accuracy estimates. A score of 0.77 does not mean a 77% chance of being right.

### 7. Check the answer against its source

Switch to **Standard retrieval with answer generation**. Under **Select model**, choose **Amazon → Nova Lite 1.0 → On-demand → Apply**. This adds a generation step, often called retrieval-augmented generation (RAG).

![Nova Lite writes the answer. Titan still handles embeddings.](images/infra-console-32.png)

*Nova Lite writes the answer. Titan still handles embeddings.*

Keep the limit at two. Repeat **E** exactly, without adding the word “bateria”. With only the top result, the correct manual would have been absent from the earlier retrieval.

![Reuse the original wording and the same retrieval limit.](images/infra-console-33.png)

*Reuse the original wording and the same retrieval limit.*

Click **Run → Details**. Nova Lite returned **BAT-23**. Open the citation and compare it with [battery.txt](samples/battery.txt). Citation [1] identifies the source of the answer. It does not imply that the manual ranked first in test E.

![The cited KB-102 passage contains BAT-23.](images/infra-verify-34.png)

*The cited KB-102 passage contains BAT-23.*

Repeat **D**. In our test, Nova Lite emitted text resembling `Action: GlobalDataSource.search(...)` with zero cited chunks. That text does not establish that any external search ran. Treat this as a failed answer. A help desk should tell the employee that the manuals don’t cover leave requests and direct them to HR.

![Zero cited sources for a question the manuals cannot answer.](images/infra-verify-35.png)

*Zero cited sources for a question the manuals cannot answer.*

### 8. Clean up in dependency order

Close the test panel. In **Bedrock → Knowledge Bases → VectorPilot**, click **Delete**, type `delete` and confirm. Leave the service role and vector index intact until deletion completes.

![Check the base name before confirming.](images/infra-cleanup-36.png)

*Check the base name before confirming.*

Refresh the list until VectorPilot disappears. The buckets you created separately still exist.

![VectorPilot no longer appears in Knowledge Bases.](images/infra-cleanup-37.png)

*VectorPilot no longer appears in Knowledge Bases.*

Open **S3 → Vector buckets**, open your bucket, select `vectorpilot-manuals` and click **Delete**. Type `confirm` and click **Delete vector index**.

![Select the index inside the dedicated bucket.](images/infra-cleanup-38.png)

*Select the index inside the dedicated bucket.*

Check that the index list is empty. If removal fails, check the base deletion status before trying again.

![S3 confirms the index was deleted.](images/infra-cleanup-39.png)

*S3 confirms the index was deleted.*

Return to **Vector buckets**, select the lab bucket, click **Delete**, type `confirm` and click **Delete vector bucket**.

![The vector bucket has been removed.](images/infra-cleanup-40.png)

*The vector bucket has been removed.*

In **General purpose buckets**, open the documents bucket. Select only the four TXT files. This avoids needing to list versions through **Empty** for this unversioned lab.

![Check the four filenames before deleting.](images/infra-cleanup-41.png)

*Check the four filenames before deleting.*

Choose **Delete**, enter `permanently delete` and choose **Delete objects**. Wait for the success message.

![The confirmation lists the files that will be removed.](images/infra-cleanup-42.png)

*The confirmation lists the files that will be removed.*

Return to **General purpose buckets**. Select the empty lab bucket, choose **Delete**, enter its exact name and choose **Delete bucket**.

![Match the confirmation to your own bucket name.](images/infra-cleanup-43.png)

*Match the confirmation to your own bucket name.*

Search for that name again. If you created an IAM role just for this exercise, remove it after checking it has no other users. For reuse, update the bucket ARNs, index name and any policy scoped to the old knowledge base ID before the next run.

![No matches remain for the documents bucket.](images/infra-cleanup-44.png)

*No matches remain for the documents bucket.*

## Troubleshooting

- **AccessDenied** · Check who failed. The operator lists buckets and starts sync. The service role reads objects, invokes Titan and writes vectors. After an IAM change, allow time for propagation and reload.
- **Index missing** · Use **Browse S3** and select the radio button. Check Region, 1024 dimensions and the index ARN.
- **Empty results** · Check **Sync history**, the source prefix and **Documents**. Open **Details** on the latest result. See [Testing a knowledge base](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-test.html).

## Exam tips

If the correct passage is missing, inspect ingestion, chunking and retrieval first. If it is present but the answer still invents a policy, check grounding and how the application handles missing evidence. Test D shows why a nearest match alone cannot justify a factual answer.

## Summary and conclusion

The everyday description found the overheating guide. Unplugging the laptop exposed a ranking error. Keeping two passages let Nova Lite cite the battery procedure and return BAT-23. Before picking a retrieval limit for a real help desk, collect representative tickets, mark the correct guides and include questions that should go unanswered.

*Console evidence from us-east-1. Some setup screens were reopened to hide the pointer. The scores and answers are observed examples and may vary.*