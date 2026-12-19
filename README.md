# Karaoke Studio AI — pacotes de modelos

![Logo do Karaoke Studio AI](logo.svg)

Repositório público dos pacotes de modelos de IA do aplicativo
**Karaoke Studio AI** (Android). Os modelos são baixados pelo próprio
aplicativo, por idioma, para o instalador ficar pequeno (~15 MB).
Depois de baixados, o aplicativo funciona sem internet e todo o
processamento é local, no aparelho.

> **Estado atual (2026-12-19):** o manifesto final v1
> (`manifesto-modelos-v1.json`) está publicado aqui e no Hugging Face.
> Os arquivos de modelo em português e inglês ficam no Hugging Face
> `Haworthya/Karaoke-studio-ai-models`, em `modelos/v1/`, com as URLs
> do manifesto fixadas no commit
> `bdc8b84275353982d45252942bc4536e6cdeda5c`. Este repositório no
> GitHub espelha **apenas o manifesto** — não há espelho dos arquivos
> de modelo aqui, porque a ferramenta de publicação disponível não
> cria release nem sobe binários grandes. A separação de vocal (UVR)
> baixa direto da fonte oficial do projeto, sem redistribuição.

## Pacotes v1

| pacote | conteúdo | tamanho |
|---|---|---:|
| `comum` | separação de vocal/instrumental (UVR MDX-Net 9482 e Voc_FT, da fonte oficial) | 96,5 MB |
| `pt` | alinhamento de letra em português (wav2vec2 XLSR-53, conversão q4f16) | 196,6 MB |
| `en` | inglês completo: alinhamento, Whisper small e tradução en→pt-BR | 400,0 MB |

Na primeira abertura, o aplicativo mostra os tamanhos antes de baixar:
português soma 293 MB com o pacote comum; inglês soma 496 MB. Quem já
tem os modelos da versão 0.4 no aparelho não baixa nada de novo na
atualização: os arquivos já instalados são reconhecidos (aceitação do
legado declarada no manifesto).

## Como funciona a atualização

- O arquivo `manifesto-modelos-v1.json` é a lista oficial: cada pacote
  tem número de versão e cada arquivo tem tamanho, impressão digital
  SHA-256 e endereço de download. O aplicativo lê a lista no Hugging
  Face e, se falhar, neste espelho do GitHub.
- O aplicativo baixa só o que mudou, arquivo a arquivo, com retomada
  se a conexão cair, e só ativa o modelo novo depois de baixar inteiro
  e a impressão digital conferir. Se algo falhar, o antigo continua
  funcionando.
- **Versões antigas nunca são apagadas.** Se uma versão nova der
  problema, voltar atrás é apontar a lista oficial de volta para a
  versão anterior.
- Limite conhecido: o manifesto ainda não tem assinatura digital
  (Ed25519). O aplicativo confere os arquivos contra os SHA-256
  declarados; a assinatura é o que falta para confiar nos hashes
  declarados sem confiar no servidor.

## Manutenção

A manutenção é feita pela Muse, assistente do dono deste repositório:
preparar o pacote novo, subir os arquivos, atualizar a lista oficial.
O dono não precisa mexer em arquivos; no aplicativo, ele só aceita o
download quando uma atualização é oferecida. Senhas e chaves de acesso
nunca passam por conversa.

Passo a passo de uma atualização de modelo:

1. Preparar e testar o pacote novo fora daqui, com a mesma suíte de
   sincronia do aplicativo.
2. Subir os arquivos novos no Hugging Face com versão nova (nunca
   sobrescrever os da versão anterior).
3. Atualizar o manifesto com a nova versão, tamanhos, impressões
   digitais e URLs com commit fixado; publicar no Hugging Face e
   neste espelho, e conferir a leitura de volta nos dois.
4. No aplicativo, verificar atualizações e aceitar o download.

## Licenças e créditos

- **Português** — `jonatasgrosman/wav2vec2-large-xlsr-53-portuguese`,
  Apache-2.0. A conversão q4f16 é modificação nossa, com atribuição.
- **Whisper small** (OpenAI) e **whisper.cpp** — MIT.
- **Inglês, alinhamento** — `facebook/wav2vec2-base-960h`, Apache-2.0.
  A conversão ONNX int8 publicada foi refeita por nós a partir da
  fonte, com equivalência provada contra o modelo anterior (logits
  idênticos na música de referência, alinhamento com delta 0 ms).
- **Tradução en→pt-BR** — OPUS-MT (Helsinki-NLP), Apache-2.0; mesma
  reconversão a partir da fonte, com tradução idêntica nas linhas de
  prova e tokenizer gerado da fonte.
- **Separação de vocal** — UVR MDX-Net (Ultimate Vocal Remover,
  arquitetura MDX-Net da KUIELab). Os pesos não são redistribuídos
  aqui nem no Hugging Face: o aplicativo baixa direto da fonte
  oficial do projeto (`TRvlvr/model_repo`), com crédito na tela de
  modelos. Pesos e grafo do arquivo oficial foram provados idênticos
  aos da versão 0.4 (a diferença é só metadado no arquivo).
- **ONNX Runtime** — MIT; vai dentro do aplicativo, não neste
  repositório.

Nenhum arquivo pessoal, música ou letra é enviado para este
repositório. Ele contém apenas a lista oficial de versões e esta
explicação; os modelos públicos ficam no Hugging Face e na fonte
oficial do UVR.
