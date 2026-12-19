# Karaoke Studio AI — pacotes de modelos

Repositório público dos pacotes de modelos de IA do aplicativo
**Karaoke Studio AI** (Android). Os modelos são baixados pelo próprio
aplicativo, por idioma, para o instalador ficar pequeno (~15–20 MB).
Depois de baixados, o aplicativo funciona sem internet e todo o
processamento é local, no aparelho.

> **Estado atual:** este repositório contém apenas esta explicação e o
> manifesto esqueleto `manifesto-modelos-v1.json`, **sem endereços de
> download e sem arquivos de modelo**. A publicação dos pacotes entra
> depois da reconversão licenciada dos modelos em inglês, da decisão
> sobre os pesos de separação de vocal e da criação do espelho
> primário no Hugging Face.

## Pacotes

| pacote | conteúdo | tamanho |
|---|---|---|
| `comum` | separação de vocal/instrumental (UVR MDX-Net 9482 e Voc_FT) | 96,5 MB |
| `pt` | alinhamento de letra em português (wav2vec2 XLSR-53, conversão q4f16) | 196,6 MB |
| `en` | inglês completo: alinhamento, Whisper small e tradução en→pt-BR | 400,2 MB |

Na primeira abertura, o aplicativo mostra os tamanhos antes de baixar:
português soma 293 MB com o pacote comum; inglês soma 497 MB. Quem já
tem os modelos no aparelho não baixa nada de novo na atualização.

## Como funciona a atualização

- O arquivo `manifesto-modelos-v1.json` é a lista oficial: cada pacote
  tem número de versão e cada arquivo tem tamanho e impressão digital
  SHA-256. Na publicação, ele ganha também os endereços de download
  (primário no Hugging Face e espelho aqui no GitHub, com a mesma
  impressão digital).
- O aplicativo lê a lista ao abrir as configurações de modelos ou ao
  tocar em "verificar atualizações" e baixa só o que mudou, arquivo a
  arquivo, com retomada se a conexão cair.
- O modelo novo só substitui o antigo depois de baixar inteiro e a
  impressão digital conferir. Se algo falhar, o antigo continua
  funcionando.
- **Versões antigas nunca são apagadas deste repositório.** Se uma
  versão nova der problema, voltar atrás é apontar a lista oficial de
  volta para a versão anterior.

## Manutenção

A manutenção é feita pela Muse, assistente do dono deste repositório:
preparar o pacote novo, subir os arquivos, atualizar a lista oficial.
O dono não precisa mexer em arquivos; no aplicativo, ele só aceita o
download quando uma atualização é oferecida. Senhas e chaves de acesso
nunca passam por conversa.

Passo a passo de uma atualização de modelo:

1. Preparar e testar o pacote novo fora daqui, com a mesma suíte de
   sincronia do aplicativo.
2. Subir os arquivos novos com versão nova (nunca sobrescrever os da
   versão anterior).
3. Atualizar o manifesto com a nova versão, tamanhos e impressões
   digitais, e conferir a leitura de volta.
4. No aplicativo, verificar atualizações e aceitar o download.

## Licenças e créditos

- **Português** — `jonatasgrosman/wav2vec2-large-xlsr-53-portuguese`,
  Apache-2.0. A conversão q4f16 é modificação nossa, com atribuição.
- **Whisper small** (OpenAI) e **whisper.cpp** — MIT.
- **Inglês, alinhamento** — `facebook/wav2vec2-base-960h`, Apache-2.0
  na fonte. Antes da publicação, a conversão será refeita a partir da
  fonte, com prova de equivalência.
- **Tradução en→pt-BR** — OPUS-MT (Helsinki-NLP), Apache-2.0 na fonte;
  mesma reconversão antes da publicação.
- **Separação de vocal** — UVR MDX-Net: código MIT com pedido de
  crédito; o repositório dos pesos não declara licença própria, ponto
  ainda em decisão antes de redistribuir os pesos aqui.
- **ONNX Runtime** — MIT; vai dentro do aplicativo, não neste
  repositório.

Nenhum arquivo pessoal, música ou letra é enviado para este
repositório. Ele contém apenas modelos públicos de IA, a lista oficial
de versões e esta explicação.
