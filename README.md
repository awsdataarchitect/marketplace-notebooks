# AWS Marketplace ML Model Notebooks

Sample notebooks for 83 SageMaker ML models and algorithms available on [AWS Marketplace](https://aws.amazon.com/marketplace/search/results?CREATOR=4bf1a800-d6fc-4c1f-8e88-76ef2dbfb77c&FULFILLMENT_OPTION_TYPE=SAGEMAKER_MODEL&filters=CREATOR%2CFULFILLMENT_OPTION_TYPE). Model packages run on `ml.m5.xlarge` (CPU, no GPU required); algorithm products use the instance type specified in their notebook.

## Models

| Notebook | Task | HuggingFace Model | Size | AWS Marketplace |
|---|---|---|---|---|
| [BGE Large EN v1.5](notebooks/bge-large-en-v1-5.ipynb) | Text Embeddings | BAAI/bge-large-en-v1.5 | 796MB | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-ojxdraj4oledq) |
| [BGE Base EN v1.5](notebooks/bge-base-en-v1-5.ipynb) | Text Embeddings | BAAI/bge-base-en-v1.5 | 238MB | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-itxv37aowdu6w) |
| [BGE Small EN v1.5](notebooks/bge-small-en-v1-5.ipynb) | Text Embeddings | BAAI/bge-small-en-v1.5 | 73MB | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-ve2ckii4jsz3m) |
| [mxbai-embed-large-v1](notebooks/mxbai-embed-large-v1.ipynb) | Text Embeddings | mixedbread-ai/mxbai-embed-large-v1 | 590MB | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-63f6m2fcncrwg) |
| [all-MiniLM-L6-v2](notebooks/all-minilm-l6-v2.ipynb) | Text Embeddings | sentence-transformers/all-MiniLM-L6-v2 | 80MB | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-l7xvngtsasawi) |
| [all-mpnet-base-v2](notebooks/all-mpnet-base-v2-embeddings.ipynb) | Text Embeddings | sentence-transformers/all-mpnet-base-v2 | 438MB | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-kbnor7nv3st5u) |
| [multilingual-e5-base](notebooks/multilingual-e5-base.ipynb) | Multilingual Embeddings | intfloat/multilingual-e5-base | 622MB | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-4eb7o2f2yma7o) |
| [multilingual-e5-small](notebooks/multilingual-e5-small.ipynb) | Multilingual Embeddings | intfloat/multilingual-e5-small | 470MB | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-lhedmusf6hwk6) |
| [paraphrase-multilingual-mpnet](notebooks/paraphrase-multilingual-mpnet.ipynb) | Multilingual Embeddings | sentence-transformers/paraphrase-multilingual-mpnet-base-v2 | 1.1GB | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-ng255yz3p3bha) |
| [BGE-M3 Multilingual Hybrid](notebooks/bge-m3-multilingual-hybrid.ipynb) | Hybrid Retrieval | BAAI/bge-m3 | 1.1GB | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-y6u5flacvy5xk) |
| [BGE Reranker Base](notebooks/bge-reranker-base.ipynb) | Reranking | BAAI/bge-reranker-base | 943MB | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-kgk43qbgoytzi) |
| [MS-MARCO MiniLM-L6 Reranker](notebooks/ms-marco-minilm-l6-reranker.ipynb) | Reranking | cross-encoder/ms-marco-MiniLM-L-6-v2 | 90MB | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-ixdwjbmfr4tdm) |
| [MS-MARCO MiniLM-L12 Reranker](notebooks/ms-marco-minilm-l12-reranker.ipynb) | Reranking | cross-encoder/ms-marco-MiniLM-L-12-v2 | 134MB | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-la7ol5wbc4bsc) |
| [MS-MARCO MiniLM-L4 Reranker](notebooks/ms-marco-minilm-l4-reranker.ipynb) | Reranking | cross-encoder/ms-marco-MiniLM-L-4-v2 | 23MB | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-vuvoy2k6qfqeq) |
| [DeBERTa Prompt Injection v2](notebooks/deberta-v3-prompt-injection-v2.ipynb) | Security / LLM Guardrails | protectai/deberta-v3-base-prompt-injection-v2 | 628MB | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-dmh2wwx4moqzq) |
| [Toxic Content Detector](notebooks/toxic-content-detector.ipynb) | Content Moderation | unitary/toxic-bert | 110MB | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-zwigeadh4rrn4) |
| [BERT Base NER](notebooks/bert-base-ner.ipynb) | Named Entity Recognition | dslim/bert-base-NER | 384MB | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-kljm3cibleqsc) |
| [DistilBERT NER English](notebooks/distilbert-ner-english.ipynb) | Named Entity Recognition | elastic/distilbert-base-uncased-finetuned-conll03-english | 260MB | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-apxamlrsf277w) |
| [Biomedical NER](notebooks/biomedical-ner-all.ipynb) | Medical NER | d4data/biomedical-ner-all | 268MB | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-hqxancvrkug6w) |
| [XLM-RoBERTa Language Detector](notebooks/xlm-roberta-language-detect.ipynb) | Language Identification | papluca/xlm-roberta-base-language-detection | 278MB | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-ft4e3vtqxrnmu) |
| [Emotion Detection RoBERTa](notebooks/emotion-detection-roberta.ipynb) | Emotion Analysis | j-hartmann/emotion-english-distilroberta-base | 83MB | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-t5glaz4iilbaq) |
| [FinBERT Financial Sentiment](notebooks/finbert-financial-sentiment.ipynb) | Finance Sentiment | ProsusAI/finbert | 438MB | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-q7k732f7honkw) |
| [Multilingual Sentiment 6-Lang](notebooks/multilingual-sentiment-6lang.ipynb) | Multilingual Sentiment | nlptown/bert-base-multilingual-uncased-sentiment | 669MB | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-g7lzzchrbi4ge) |
| [TinyBERT Sentiment](notebooks/tinybert-fast-sentiment.ipynb) | Sentiment Analysis | philschmid/tiny-bert-sst2-distilled | 15MB | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-exwucatfeso5m) |
| [BART Large MNLI](notebooks/bart-large-mnli.ipynb) | Zero-Shot Classification | facebook/bart-large-mnli | 905MB | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-lztg56x3qti64) |
| [MiniLM NLI Zero-Shot](notebooks/minilm-nli-zero-shot.ipynb) | Zero-Shot Classification | cross-encoder/nli-MiniLM2-L6-H768 | 71MB | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-6jgrktr3235hq) |
| [RoBERTa Base SQuAD2](notebooks/roberta-base-squad2.ipynb) | Extractive QA | deepset/roberta-base-squad2 | 438MB | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-5r6ihji6kfznc) |
| [DistilBART CNN Summarization](notebooks/distilbart-cnn-summarization.ipynb) | Summarization | sshleifer/distilbart-cnn-12-6 | 819MB | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-a6s5pykebmtgm) |
| [Whisper Tiny](notebooks/whisper-tiny-multilingual.ipynb) | Speech Recognition | openai/whisper-tiny | 39MB | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-d4zu67ub74nvc) |
| [Whisper Base](notebooks/whisper-base-multilingual.ipynb) | Speech Recognition | openai/whisper-base | 74MB | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-uocqw2snlruxi) |
| [Whisper Small](notebooks/whisper-small-multilingual.ipynb) | Speech Recognition | openai/whisper-small | 244MB | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-hyiniwytzhcva) |
| [Wav2Vec2 English ASR](notebooks/wav2vec2-speech-recognition.ipynb) | Speech Recognition | facebook/wav2vec2-base-960h | 95MB | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-sjpv5cvsds53c) |
| [OPUS-MT EN-ES Translator](notebooks/opus-mt-en-es-translation.ipynb) | Machine Translation | Helsinki-NLP/opus-mt-en-es | 298MB | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-qwuebth2q6y5y) |
| [DistilGPT2 Text Generation](notebooks/distilgpt2-text-generation.ipynb) | Text Generation | distilbert/distilgpt2 | 82MB | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-qvnvapjxbsz5a) |

## Small models

Compact models that run on small, low-cost instances (`ml.t2.medium` real-time, `ml.m5.large` batch). Each has a notebook below, and its listing carries the request/response example, deploy steps and measured results.

| Notebook | Task | HuggingFace Model | Size | Instances | AWS Marketplace |
|---|---|---|---|---|---|
| [TinyBERT-L2 Reranker](notebooks/tinybert-l2-reranker.ipynb) | Reranking | cross-encoder/ms-marco-TinyBERT-L2-v2 | 17.6MB | `ml.t2.medium` (real-time), `ml.m5.large` (batch) | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-aqkv2iue6pe2o) |
| [Email Spam Classifier](notebooks/bert-tiny-enron-spam-detection.ipynb) | Text Classification | mrm8488/bert-tiny-finetuned-enron-spam-detection | 17.6MB | `ml.t2.medium` (real-time), `ml.m5.large` (batch) | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-znxxqxm7joano) |
| [ALBERT Paraphrase Embeddings](notebooks/paraphrase-albert-small-embeddings.ipynb) | Text Embeddings | sentence-transformers/paraphrase-albert-small-v2 | 46.7MB | `ml.t2.medium` (real-time), `ml.m5.large` (batch) | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-5mcefklex2ils) |
| [MiniLM-L3 Paraphrase Embeddings](notebooks/paraphrase-minilm-l3-embeddings.ipynb) | Text Embeddings | sentence-transformers/paraphrase-MiniLM-L3-v2 | 69.6MB | `ml.t2.medium` (real-time), `ml.m5.large` (batch) | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-mh2upr7vr4aak) |
| [GTE-Small Embeddings](notebooks/gte-small-embeddings.ipynb) | Text Embeddings | thenlper/gte-small | 66.7MB | `ml.t2.medium` (real-time), `ml.m5.large` (batch) | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-wz2yhu7tdjuf2) |
| [mxbai-embed-xsmall Embeddings](notebooks/mxbai-embed-xsmall-embeddings.ipynb) | Text Embeddings | mixedbread-ai/mxbai-embed-xsmall-v1 | 48.2MB | `ml.t2.medium` (real-time), `ml.m5.large` (batch) | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-um4g4frgnsqwu) |
| [RuBERT-tiny2 Russian Embeddings](notebooks/rubert-tiny2-russian-embeddings.ipynb) | Text Embeddings | cointegrated/rubert-tiny2 | 117.5MB | `ml.t2.medium` (real-time), `ml.m5.large` (batch) | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-tv6ux4yzrwbii) |
| [BGE-Small Chinese Embeddings](notebooks/bge-small-zh-chinese-embeddings.ipynb) | Text Embeddings | BAAI/bge-small-zh-v1.5 | 95.8MB | `ml.t2.medium` (real-time), `ml.m5.large` (batch) | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-pueheboswzezs) |
| [MiniLM-L2 Reranker](notebooks/ms-marco-minilm-l2-reranker.ipynb) | Reranking | cross-encoder/ms-marco-MiniLM-L2-v2 | 62.5MB | `ml.t2.medium` (real-time), `ml.m5.large` (batch) | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-xnkhould6mnhc) |
| [Granite Embedding Small R2](notebooks/granite-embedding-small-english-r2.ipynb) | Text Embeddings | ibm-granite/granite-embedding-small-english-r2 | 95.3MB | `ml.t2.medium` (real-time), `ml.m5.large` (batch) | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-csyj6w6lmuzba) |
| [all-MiniLM-L12-v2](notebooks/all-minilm-l12-v2-embeddings.ipynb) | Text Embeddings | sentence-transformers/all-MiniLM-L12-v2 | 133.5MB | `ml.t2.medium` (real-time), `ml.m5.large` (batch) | Public once its pipeline run finishes; link added after AWS indexes it |
| [E5-small-v2](notebooks/e5-small-v2-embeddings.ipynb) | Text Embeddings | intfloat/e5-small-v2 | 133.5MB | `ml.t2.medium` (real-time), `ml.m5.large` (batch) | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-tz4hacu2a3dmc) |
| [paraphrase-MiniLM-L6-v2](notebooks/paraphrase-minilm-l6-v2-embeddings.ipynb) | Text Embeddings | sentence-transformers/paraphrase-MiniLM-L6-v2 | 90.9MB | `ml.t2.medium` (real-time), `ml.m5.large` (batch) | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-hn2ciwao3h3l4) |
| [msmarco-MiniLM-L6-v3](notebooks/msmarco-minilm-l6-v3-embeddings.ipynb) | Text Embeddings | sentence-transformers/msmarco-MiniLM-L6-v3 | 90.9MB | `ml.t2.medium` (real-time), `ml.m5.large` (batch) | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-hl5cpeexawiry) |
| [BGE-micro-v2](notebooks/bge-micro-v2-embeddings.ipynb) | Text Embeddings | TaylorAI/bge-micro-v2 | 34.8MB | `ml.t2.medium` (real-time), `ml.m5.large` (batch) | Public once its pipeline run finishes; link added after AWS indexes it |
| [GIST-small](notebooks/gist-small-embeddings.ipynb) | Text Embeddings | avsolatorio/GIST-small-Embedding-v0 | 133.5MB | `ml.t2.medium` (real-time), `ml.m5.large` (batch) | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-6endd3knkagog) |
| [Arctic-Embed-S](notebooks/arctic-embed-s-embeddings.ipynb) | Text Embeddings | Snowflake/snowflake-arctic-embed-s | 132.9MB | `ml.t2.medium` (real-time), `ml.m5.large` (batch) | Public once its pipeline run finishes; link added after AWS indexes it |
| [Granite Embedding 30M English](notebooks/granite-embedding-30m-english.ipynb) | Text Embeddings | ibm-granite/granite-embedding-30m-english | 60.6MB | `ml.t2.medium` (real-time), `ml.m5.large` (batch) | Public once its pipeline run finishes; link added after AWS indexes it |
| [RuBERT-tiny-turbo](notebooks/rubert-tiny-turbo-embeddings.ipynb) | Text Embeddings | sergeyzh/rubert-tiny-turbo | 116.8MB | `ml.t2.medium` (real-time), `ml.m5.large` (batch) | Public once its pipeline run finishes; link added after AWS indexes it |
| [RuBERT-tiny-lite](notebooks/rubert-tiny-lite-embeddings.ipynb) | Text Embeddings | sergeyzh/rubert-tiny-lite | 92.2MB | `ml.t2.medium` (real-time), `ml.m5.large` (batch) | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-d4dqxlmxvb4go) |
| [RuBERT-mini-FRIDA](notebooks/rubert-mini-frida-embeddings.ipynb) | Text Embeddings | sergeyzh/rubert-mini-frida | 129.1MB | `ml.t2.medium` (real-time), `ml.m5.large` (batch) | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-bwbncfxucf4p4) |
| [USER2-small](notebooks/user2-small-russian-embeddings.ipynb) | Text Embeddings | deepvk/USER2-small | 137.6MB | `ml.t2.medium` (real-time), `ml.m5.large` (batch) | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-jj5z43pa6i3j6) |
| [E5-small French](notebooks/multilingual-e5-small-french-embeddings.ipynb) | Text Embeddings | alphaedge-ai/multilingual-e5-small-fra-32768 | 136.9MB | `ml.t2.medium` (real-time), `ml.m5.large` (batch) | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-ezgudmqv32vgs) |
| [BERT-tiny GooAQ Reranker](notebooks/reranker-bert-tiny-gooaq-bce.ipynb) | Reranking | cross-encoder-testing/reranker-bert-tiny-gooaq-bce | 17.5MB | `ml.t2.medium` (real-time), `ml.m5.large` (batch) | Public once its pipeline run finishes; link added after AWS indexes it |
| [ELECTRA-small NER](notebooks/electra-small-ner.ipynb) | Token Classification (NER) | rv2307/electra-small-ner | 54.0MB | Being published; link added after AWS indexes it |
| [BERT-small PII Detector](notebooks/bert-small-pii-detection.ipynb) | Token Classification (PII) | gravitee-io/bert-small-pii-detection | 114.1MB | Being published; link added after AWS indexes it |
| [OpenMed PII Detector](notebooks/openmed-pii-clinical-small-detection.ipynb) | Token Classification (PII) | OpenMed/OpenMed-PII-ClinicalE5-Small-33M-v1 | 133.0MB | Being published; link added after AWS indexes it |
| [OpenMed Gene NER 33M](notebooks/openmed-ner-genome-33m.ipynb) | Token Classification (NER) | OpenMed/OpenMed-NER-GenomeDetect-ElectraMed-33M | 66.4MB | Being published; link added after AWS indexes it |
| [OpenMed Drug NER 33M](notebooks/openmed-ner-pharma-33m.ipynb) | Token Classification (NER) | OpenMed/OpenMed-NER-PharmaDetect-ElectraMed-33M | 66.4MB | Being published; link added after AWS indexes it |
| [OpenMed Disease NER 33M (NCBI)](notebooks/openmed-ner-pathology-33m.ipynb) | Token Classification (NER) | OpenMed/OpenMed-NER-PathologyDetect-ElectraMed-33M | 66.4MB | Being published; link added after AWS indexes it |
| [OpenMed Anatomy NER 33M](notebooks/openmed-ner-anatomy-33m.ipynb) | Token Classification (NER) | OpenMed/OpenMed-NER-AnatomyDetect-ElectraMed-33M | 66.4MB | Being published; link added after AWS indexes it |
| [OpenMed Species NER 33M](notebooks/openmed-ner-organism-33m.ipynb) | Token Classification (NER) | OpenMed/OpenMed-NER-OrganismDetect-ElectraMed-33M | 66.4MB | Being published; link added after AWS indexes it |
| [RuBERT-tiny Toxicity](notebooks/rubert-tiny-toxicity.ipynb) | Text Classification | cointegrated/rubert-tiny-toxicity | 47.2MB | Being published; link added after AWS indexes it |
| [MiniLM SQuAD2 QA](notebooks/minilm-squad2-extractive-qa.ipynb) | Question Answering | deepset/minilm-uncased-squad2 | 133.5MB | Being published; link added after AWS indexes it |
| [MobileBERT SQuAD2 QA](notebooks/mobilebert-squad2-extractive-qa.ipynb) | Question Answering | csarron/mobilebert-uncased-squad-v2 | 98.5MB | Being published; link added after AWS indexes it |
| [BERT-medium SQuAD2 QA](notebooks/bert-medium-squad2-distilled-qa.ipynb) | Question Answering | deepset/bert-medium-squad2-distilled | 164.5MB | Being published; link added after AWS indexes it |
| [OpenMed DNA RNA NER 33M](notebooks/openmed-ner-dna-33m.ipynb) | Token Classification (NER) | OpenMed/OpenMed-NER-DNADetect-ElectraMed-33M | 66.5MB | Being published; link added after AWS indexes it |
| [OpenMed Disease NER 66M (BC5CDR)](notebooks/openmed-ner-disease-66m.ipynb) | Token Classification (NER) | OpenMed/OpenMed-NER-DiseaseDetect-TinyMed-66M | 132.7MB | Being published; link added after AWS indexes it |
| [OpenMed Oncology NER 65M](notebooks/openmed-ner-oncology-65m.ipynb) | Token Classification (NER) | OpenMed/OpenMed-NER-OncologyDetect-TinyMed-65M | 130.4MB | Being published; link added after AWS indexes it |
| [Arctic-embed-xs](notebooks/arctic-embed-xs-embeddings.ipynb) | Text Embeddings | Snowflake/snowflake-arctic-embed-xs | 90.3MB | Being published; link added after AWS indexes it |
| [MS MARCO TinyBERT-L4](notebooks/ms-marco-tinybert-l4-reranker.ipynb) | Reranking | cross-encoder/ms-marco-TinyBERT-L4 | 57.4MB | Being published; link added after AWS indexes it |
| [DistilBERT NER (CoNLL-2003)](notebooks/distilbert-ner-conll03.ipynb) | Token Classification (NER) | dslim/distilbert-NER | 260.8MB | Being published; link added after AWS indexes it |
| [all-DistilRoBERTa (v1)](notebooks/all-distilroberta-v1-embeddings.ipynb) | Text Embeddings | sentence-transformers/all-distilroberta-v1 | 328.5MB | Being published; link added after AWS indexes it |
| [MS MARCO DistilBERT (dot-v5)](notebooks/msmarco-distilbert-dot-v5-embeddings.ipynb) | Text Embeddings | sentence-transformers/msmarco-distilbert-dot-v5 | 265.5MB | Being published; link added after AWS indexes it |
| [TinyRoBERTa SQuAD2 QA](notebooks/tinyroberta-squad2-qa.ipynb) | Question Answering | deepset/tinyroberta-squad2 | 326.1MB | Being published; link added after AWS indexes it |
| [gte-base](notebooks/gte-base-embeddings.ipynb) | Text Embeddings | thenlper/gte-base | 219.0MB | Being published; link added after AWS indexes it |
| [E5-base-v2](notebooks/e5-base-v2-embeddings.ipynb) | Text Embeddings | intfloat/e5-base-v2 | 438.0MB | Being published; link added after AWS indexes it |
| [MS MARCO TinyBERT-L6](notebooks/ms-marco-tinybert-l6-reranker.ipynb) | Reranking | cross-encoder/ms-marco-TinyBERT-L-6 | 267.8MB | Being published; link added after AWS indexes it |

## Algorithms

SageMaker algorithm products: you supply training data and the algorithm trains a model in your account.

| Notebook | Task | Description | AWS Marketplace |
|---|---|---|---|
| [Dish Review Aspect Sentiment Trainer](notebooks/dish-aspect-sentiment-trainer.ipynb) | Aspect Sentiment Training | Train a dish-level review analyzer on your own reviews (CSV/JSONL). Scores taste, portion, price, service, freshness and presentation per dish. ml.m5.large, CPU only. | [View in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-c9qzjfn7qc0y9tpbrph9nlet2) |

## Usage

1. Open the model's AWS Marketplace listing from the table above, or browse all models in [AWS Marketplace](https://aws.amazon.com/marketplace/search/results?CREATOR=4bf1a800-d6fc-4c1f-8e88-76ef2dbfb77c&FULFILLMENT_OPTION_TYPE=SAGEMAKER_MODEL&filters=CREATOR%2CFULFILLMENT_OPTION_TYPE)
2. Open the notebook in Amazon SageMaker Studio or a SageMaker Notebook Instance
3. Replace the placeholder with the model package ARN shown on the product's launch page for your Region
4. Run all cells

The models in the first table run on `ml.m5.xlarge` (CPU); the small models and algorithm products list their own instance types. No GPU required.

## License

Notebooks: MIT. Model licenses vary — see individual model cards on HuggingFace.
Apache-2.0 and MIT models only (no NC/SA/GPL licenses in this catalog).