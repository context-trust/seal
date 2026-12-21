# Whitepaper cøntextTrust · o protocolo da prova

**Versão 6.1 · 21 de dezembro de 2026** · Rodrigo Tenuta Reche e Alberto Kalin Youssef Matulaitis

> **Uma frase.** Fabricar realidade ficou mais barato do que verificá-la. O cøntextTrust é uma camada de infraestrutura aberta que permite comparar um conteúdo com um registro assinado e, quando há âncora verificável, examinar evidência de que ele já existia antes de um instante. Qualquer pessoa confere sem depender de nós. A validação não diz se o relato é verdadeiro.

Este documento descreve o protocolo cøntextTrust: o modelo de prova, o selo, a criptografia, a ancoragem, os contratos, a governança e o que o protocolo **não** garante. Foi escrito para criptógrafos, engenheiros, pesquisadores e auditores. Só entra aqui o que está em produção e pode ser conferido; cada número tem procedência e data, e a §12 dá os comandos para conferir tudo sem depender de nós.

**Versão 6.1 (21/dez/2026).** Corrige o exemplo de código da §10. Na Versão 6 ele não rodava: a chave pública vai em hexadecimal e o `baseUrl` é obrigatório. O resto do texto é igual ao da Versão 6.

**O que mudou desde a Versão 5 (15/dez/2026).**

- O documento passou a descrever só o que está em produção. Desenhos, estudos e planos saíram do texto.
- Saiu a seção sobre a linha de estudo do CTX. O contrato `CTXToken` continua listado na §7, ao lado dos outros contratos sem uso, com o que ele é de fato.
- A parte pós-quântica ficou só com o que já vale (§8). O desenho dos próximos passos continua público no espelho do selo.
- Entrou o carimbo do tempo RFC 3161 da raiz de cada época (§6.2), no ar desde 15/dez/2026.
- A biblioteca citada passou para a 1.4.7, e os números foram medidos de novo em 21/dez/2026.

---

## 1. Motivação e modelo de ameaça

Houve uma era em que ver bastava e ouvir era prova. Essa era acabou: imagem, voz e texto sintéticos custam perto de zero, e fabricar realidade ficou mais barato do que verificá-la.

A resposta instintiva, **detectar** o falso, é assimétrica e perde:

- provar a ausência de manipulação é mais difícil do que provar a presença;
- o atacante precisa enganar uma vez, e o defensor precisa acertar sempre;
- a simples existência da falsificação protege o falsário real: "isso foi gerado por IA" vira defesa (o *liar's dividend*).

A pergunta certa não é "isto é falso?". É **"isto é provadamente verdadeiro?"**.

O cøntextTrust não é um detector, é um **registro**: guarda na origem o que alguém assinou, em vez de perseguir o falso depois. O registro não decide se o conteúdo é verdadeiro.

O modelo de ameaça que ele endereça:

- adulteração de conteúdo;
- falsificação de autoria;
- falsificação de anterioridade temporal;
- replay de prova entre redes;
- a quebra futura de uma família criptográfica, até onde a §8 diz.

O que ele explicitamente **não** endereça está na §11.

---

## 2. O modelo de prova

### 2.1 Três camadas independentes

A especificação normativa do selo (SPEC V1.2, §1) define três camadas que dependem de coisas diferentes. Cada uma prova o mínimo e depende do mínimo.

| Camada | O que prova | Depende de |
|---|---|---|
| **Selo** | integridade do conteúdo e posse da chave | de nada (é autocontido) |
| **Âncora** | anterioridade temporal | de redes públicas: hoje Polygon e Bitcoin |
| **Identidade** | quem é o dono da chave | de um emissor de atestação externo (por exemplo, ICP-Brasil) |

Um selo é uma afirmação assinada de que um conteúdo existia, com uma autoria declarada, antes de um certo instante. **FATO DE CÓDIGO** (SPEC §1).

### 2.2 Protocolo e operadora

A segunda separação é organizacional, e é ela que sustenta a neutralidade.

- **cøntextTrust, o protocolo:** os contratos na Polygon mainnet, a especificação normativa e a biblioteca de referência, sob Apache 2.0. Vive em endereços on-chain. Qualquer pessoa integra, bifurca ou constrói em cima sem pedir licença.
- **trustLayers, a operadora.** É quem opera em cima do protocolo, com cobrança, suporte e responsabilidade jurídica. Os produtos de hoje:
    - **trustLayers Proof:** prova de existência datada para arquivos, notas, decisões e trabalho de IA, com app para Mac, conector para as IAs e serviço;
    - **Proof ADV:** a edição para escritórios de advocacia;
    - **trustLayers (rede social):** publicar e provar no mesmo gesto. Não recebe selo novo desde 10/out/2026 (§6.5).

Quem opera o produto não pode capturar o padrão. O protocolo não depende da operadora: se ela deixar de existir, quem guardou o recibo confere a prova só com ele e com nós públicos.

### 2.3 Onde isto se encaixa no que já existe

Nenhuma peça daqui é primitiva nova. O que o protocolo faz é juntar peças conhecidas num artefato só.

| Já existe | O que faz bem | O que o cøntextTrust acrescenta ou faz diferente |
|---|---|---|
| OpenTimestamps | data um hash no Bitcoin, sem servidor de confiança | é usado aqui como segunda âncora. O selo acrescenta autoria assinada, o envelope autocontido, o desenho legível e uma âncora em contrato que responde na hora |
| Carimbo de tempo RFC 3161 | data emitida por uma autoridade de carimbo | depende de confiar na autoridade e no certificado dela. Aqui ele é uma testemunha a mais da raiz de cada época (§6.2); a data principal vem de redes públicas |
| C2PA | proveniência dentro do arquivo, com cadeia de certificados de fabricantes | os metadados costumam ser removidos no upload. O selo não depende de metadado no arquivo nem de certificado de fabricante |
| Sigstore e logs de transparência | registro público e auditável de assinaturas de software | mesmo princípio de transparência. Aqui o registro é uma raiz por dia em rede pública, para qualquer conteúdo |

Quem só precisa de data para um hash pode usar o OpenTimestamps direto, e deve. O cøntextTrust serve quando se quer data, assinatura e um artefato que se confere sozinho, juntos.

Um carimbo do tempo emitido por autoridade credenciada na ICP-Brasil é outro mecanismo. A ancoragem descrita aqui não equivale a esse carimbo nem a uma assinatura qualificada.

---

## 3. O selo · a prova é o artefato, não um link para ela

Um QR code aponta para um servidor: se o domínio cai, expira ou é sequestrado, a "prova" some. O selo cøntextTrust carrega a prova **para dentro**: o hash do conteúdo e a assinatura do autor ficam codificados no desenho, legíveis por máquina e por humano. O selo é gerado deterministicamente a partir do hash: mesmo conteúdo, mesmo selo; um byte diferente, outro selo.

**Anatomia.** O padrão é emprestado da sinalização de segurança ISO 3864, feita para permanecer legível impressa, desbotada e fotografada de lado:

- anéis de dados concêntricos;
- esferas orbitais (no apex, cinco, com triangulação);
- três diamantes de calibração a 120°;
- o microtexto "ContextTrust Protocol™" no anel externo;
- o centro Ø.

**Tamanhos.** Pico, nano, micro, mini, core, prime, mega, apex e Rosetta.

- A capacidade cresce com o número de anéis e com o modo de cor (mono, duo e rgb).
- Nos tamanhos em que o bloco cabe, o hash vai com correção de erro **Reed-Solomon RS(64,32)**: até 16 dos 64 bytes podem se perder e o hash volta exato.
- Nos menores, o selo grava o hash direto ou só uma parte dele, que serve para conferir contra o envelope.

**Rosetta, o tamanho máximo.** A mesma prova gravada três vezes:

1. 20 anéis de dados, que a máquina lê;
2. o microtexto, que o humano lê;
3. o cofre: linhas de texto cifrado com AES-GCM entre os anéis, que só a senha abre.

**Leitor do selo** (medido em 11/dez/2026; nos apps da trustLayers desde 13/dez/2026):

- lê direto dos pixels, no navegador, sem servidor;
- em 651 imagens do selo Rosetta (PNG, JPEG e WebP, de 300 a 3000 px, giradas, com margem e em print de página), leu 619;
- **com a correção de erro fechada, nenhum hash errado**;
- quando a leitura não fecha, ou a imagem não tem selo, o leitor diz que não leu, em vez de devolver um hash;
- abaixo de uns 450 px não lê;
- a leitura por foto de câmera não foi medida;
- o pacote do npm não inclui o leitor.

**FATO DE CÓDIGO** nos apps.

---

## 4. Criptografia do selo

Cada passo faz uma coisa pequena; encadeados, vinculam o conteúdo a uma chave, a um fingerprint e, com âncora, a um instante. Tudo em padrões abertos.

**Normalização canônica.** Antes de qualquer hash, o texto passa por Unicode NFC, sem espaços no fim de cada linha e sem espaços no fim do texto. Quebras internas e espaços no início da linha são conteúdo e ficam. **FATO DE CÓDIGO** (SPEC §2).

**Hash de conteúdo.** BLAKE3-256: `contentHash = BLAKE3(utf8(normalize(text)))`. Cada mídia recebe um `mediaHash` calculado sobre os bytes originais.

**Hash composto com amarra de domínio:**

```
parts = [contentHash] ++ sort(mediaHashes) ++ [author.pubkey, bindingDomain]   (mais ancestry, se houver)
compositeHash = BLAKE3(utf8(join(parts, ":")))
```

- O `bindingDomain` é exatamente `cøntextTrust:polygon-mainnet:137`. Trocar de rede invalida a assinatura, de propósito, contra replay entre redes.
- O `sealId` são os 16 primeiros caracteres hexadecimais do composto.
- Verificadores **devem** recomputar o composto e conferir o prefixo, nunca confiar no campo.

**FATO DE CÓDIGO** (SPEC §3).

**Assinatura.**

- Ed25519 (RFC 8032) sobre a **string hexadecimal** do `compositeHash`. A SPEC traz o vetor de teste e a prova negativa.
- A chave privada nasce e fica no aparelho.
- O DID `did:trust:<pubkey>` é a própria chave que assina.

**FATO DE CÓDIGO** (SPEC §5).

**DNA do conteúdo.** Fingerprint perceptual (pHash, dHash, wavelet e BLAKE3 exato) que sobrevive a corte, recompressão e captura de tela. É metadado descritivo e não entra no hash da prova (SPEC §4).

**Endereçamento de mídia.** IPFS CID v1: o endereço do arquivo é o hash dele. A permanência fica no **Arweave**, pago uma vez. A primeira mídia permanente subiu em 12/ago/2026. **FATO DE SERVIÇO.**

**Cofre (modalidade protegida).**

- O conteúdo viaja cifrado e a prova continua pública.
- Derivação de chave: Argon2id (`m=19456 KiB, t=2, p=1`), com os parâmetros no envelope. Cifra: AES-256-GCM.
- A implementação de referência confere selos dos formatos antigos e sinaliza o formato obsoleto. A conferência futura depende de conservar o envelope, o conteúdo e o formato.
- A senha nunca sai do cliente, e não há recuperação: toda porta de recuperação é uma porta de leitura.

**FATO DE CÓDIGO** (SPEC §6.1).

---

## 5. Verificação · independente por construção

O envelope é **autocontido**: tudo de que um verificador precisa está dentro dele.

A ordem normativa (SPEC §7):

1. **Integridade.** Recomputar o `contentHash` e comparar (no conteúdo cifrado, este passo fica provado pelo passo 2).
2. **Hash composto.** Recomputar e comparar, aceitando as variantes legadas.
3. **Assinatura.** Verificar o Ed25519.
4. **Data.** Presente e dentro de tolerância (deriva futura recomendada de no máximo 5 min).
5. **Âncora** (opcional). A prova de inclusão Merkle fecha na raiz registrada on-chain.

Um selo só é válido se os passos 1 a 3 passarem. Os passos 4 e 5 qualificam a prova temporal, não a autoria.

Versões do envelope:

- V1.0 é legado: a emissão foi encerrada, e os selos V1.0 reais continuam verificáveis.
- V1.1 introduziu a amarra de domínio.
- V1.2 é a atual: SPEC pública de 27/jul/2026.

Três caminhos de adoção, por soberania decrescente:

1. **você roda:** reimplementa a SPEC e verifica direto na Polygon;
2. **você integra:** usa a biblioteca no seu app;
3. **você usa:** o trustLayers Proof, sem código.

---

## 6. Ancoragem e custódia

### 6.1 A época diária

**FATO ON-CHAIN e FATO DE SERVIÇO**, medidos em 21/dez/2026.

- **Quando fecha:** às 00:00 UTC, sozinha, ou antes a pedido.
- **A árvore:** a fila de hashes do dia vira uma árvore de Merkle.
    - folha: `keccak256(keccak256(blake3))`;
    - nó: o keccak256 do par ordenado.
- **O que vai para a rede:** só a raiz, no ContentRegistry, numa transação por época. Depois disso, `knownRoots(raiz)` responde `true` em qualquer nó.
- **A data da prova** é a do bloco, nunca a que o serviço diz.
- **Na fila não é prova.** Um item só vira prova quando a época fecha.

Até a época das 00:00 UTC de 21/dez/2026: **153 épocas ancoradas** na Polygon.

### 6.2 Testemunhas da mesma raiz: Bitcoin e carimbo RFC 3161

- **Bitcoin.** A mesma raiz é carimbada no Bitcoin por **OpenTimestamps**, e o arquivo `.ots` vai dentro do recibo. Em 21/dez/2026: **153 de 153 épocas confirmadas** no Bitcoin.
- **Carimbo RFC 3161.** Desde 15/dez/2026, a raiz de cada época também recebe um carimbo do tempo RFC 3161 da DigiCert, sobre o SHA-256 dos 32 bytes da raiz; as épocas anteriores foram carimbadas no mesmo dia. Em 21/dez/2026: **153 de 153**. O carimbo vai no recibo e se confere com `openssl ts -verify`. É prova técnica de anterioridade, sem presunção legal própria.
- São caminhos independentes da raiz até o tempo: se um contrato na Polygon for trocado, o carimbo no Bitcoin e o carimbo RFC 3161 não dependem dele.

**FATO DE SERVIÇO**, conferível pelo `.ots` e pelo carimbo de cada recibo.

### 6.3 Épocas encadeadas

- Desde a época 143 (13/dez/2026), cada época carrega na própria árvore as raízes das épocas que ainda não tinham sido encadeadas. A 143 carregou as 141 anteriores; a 144 carregou a 143. Por transitividade, datar a raiz mais recente data o histórico inteiro.
- Na rede, `leafCount` conta só os itens da fila. A árvore tem também os elos das épocas anteriores, e quem a refaz precisa saber disso.

**FATO DE SERVIÇO.**

### 6.4 O recibo

- `GET https://proof.trustlayers.com.br/v1/recibo/<blake3>` devolve, em JSON público e sem conta: o hash, o índice da folha, os irmãos, a raiz, a transação na Polygon, o `.ots` e o carimbo RFC 3161.
- A página `https://proof.trustlayers.com.br/verify/<blake3>` refaz a conta na frente de quem confere.
- **A dependência que resta, e está dita:** quem guardou o recibo confere sem o serviço, só com ele e com nós públicos, enquanto conservar o recibo, o conteúdo e o acesso aos dados da rede. Quem não guardou depende do serviço para obtê-lo.

### 6.5 Outros registros no mesmo ContentRegistry e em contratos vizinhos

- **Lotes da rede social.** A aplicação trustLayers ancora os selos dela em lotes no mesmo ContentRegistry (`anchorBatch`), só em hora com selo novo. Medido em 14/dez/2026: 28 lotes confirmados, com 124 selos, o último em 10/out/2026. Desde então não houve selo novo na rede social.
- **HourlyAnchor.** Publica, só em hora com movimento, a raiz de uma medição interna de uso mantida pela operadora (§7).
- **MirrorAnchor.** Testemunha diária assinada com ML-DSA-65 (§8).

---

## 7. Contratos na Polygon mainnet (chainId 137)

Estado lido em 21/dez/2026, perto do bloco 99.438.065, por `eth_call`. As implementações atrás dos proxies foram lidas pelo slot ERC-1967 e conferidas na Sourcify em 14/dez/2026. Se algo aqui não for verificável, não é protocolo, é promessa.

**Em uso pelo protocolo:**

| Contrato | Endereço | Implementação | Sourcify | Estado em 21/dez/2026 |
|---|---|---|---|---|
| ContentRegistry (V3) | `0x70a656FDcf9Cab966a5C9c283563a22f3D813c32` | `0xCb7D14A2…a183` | exact_match | `version() = 8.1.0`; não pausado; guarda as raízes das épocas e o hash da evidência, nunca o documento |
| PreservationVault | `0x40F152A25E2B7F0d55Ea5A76C49BCD8E03b28852` | `0x041385b9…bb02` | match | não pausado; guarda a referência da mídia preservada |
| HourlyAnchor | `0x1B627fF9d6A341b27bD24207a3F6C8F9E8c1CDE9` | `0xA6D00dbb…b716` | exact_match | não pausado; raízes da medição interna de uso (abaixo) |
| MirrorAnchor | `0xD950cDdc624A9C16D6018B8DF95dfE9ED0729e38` | deploy direto | exact_match | `latestEpochId() = 20807` (dia 20/dez/2026; publica o dia já fechado) |

**Implantados e sem uso:**

| Contrato | Endereço | Implementação | Sourcify | Estado em 21/dez/2026 |
|---|---|---|---|---|
| TrustSealNFT | `0x751D70C3ac2b60A13603f1D61a480edcB82f563e` | `0x22633274…b438` | exact_match | `totalSeals() = 0` |
| ValidatorRegistry | `0xeD9941279ce8949abEFE25C18b1E227d2012a63c` | `0x1Cda4184…C0Ab` | exact_match | `activeValidatorCount() = 0` |
| DisputeResolution | `0x7350B4E6fb59FeC74E736CB9eEFd13aF8800C1F4` | `0xAe0f20DB…Cc710` | match | `disputeCount() = 0` |
| CTXToken | `0xB39a061E3776D8a0120Aaa3E20A1a1A93766afe1` | `0xa0881952…C579` | exact_match | `totalSupply() = 0`; `totalVerifications() = 0` |

- **Contagem:** são **8 contratos**, 7 proxies UUPS mais o MirrorAnchor em deploy direto. Proxies e implementações estão verificados na Sourcify (e no Polygonscan desde 19/ago/2026).
- **Timelock:** existe ainda um contrato de governança (`CtxTimelock`, OpenZeppelin), desligado, que não entra na contagem (§9).
- **Onde conferir:** a lista de quem detém cada papel, com o comando que confere cada linha, está em `CONTRATOS.md`, no pacote do npm e no espelho público.

**O que são os contratos sem uso.** Foram implantados em fases anteriores do projeto, para ideias que os autores quiseram poder testar: o selo como NFT, uma rede de validadores, um mecanismo de disputas e uma forma pública de medir o uso verificável de uma rede de prova. Nenhum deles é usado pelo protocolo, nenhum emitiu nada e nenhum produto da operadora depende deles. Continuam na rede porque contrato implantado não se apaga, e listá-los é mais honesto do que omiti-los.

**O CTXToken, pelo que ele é.** É a última dessas ideias, e só uma linha de raciocínio dos autores: se o uso real de um serviço de prova pode ser medido de forma pública e auditável. O protocolo não usa token. Selar, ancorar e verificar não exigem adquirir nem manter token nenhum. O contrato nunca emitiu unidade nenhuma, nada é vendido, e este documento não convida à aquisição de tokens nem anuncia lançamento, distribuição ou cronograma. Como parte da mesma linha, a operadora mede internamente eventos de verificação e publica só a raiz dessa medição no HourlyAnchor; a medição não é saldo, reserva, prioridade, direito de conversão nem remuneração, e não aparece no produto. O contrato atual concentra poderes administrativos e não confere na rede cada verificação. Qualquer uso econômico exigiria outro desenho, documento próprio e avaliação dos direitos, das responsabilidades e dos requisitos regulatórios antes de qualquer passo.

O MirrorAnchor publica, uma vez por dia, a testemunha do **dia anterior já fechado**. Quem lê `latestEpochId()` antes da execução do dia vê dois dias atrás.

---

## 8. Diante de um computador quântico

| Propriedade | Depende hoje de | Diante de um computador quântico |
|---|---|---|
| Existência e integridade | BLAKE3, árvore em keccak256, data do bloco, carimbo no Bitcoin | **resiste**: funções de hash de 256 bits perdem margem, não caem |
| Autoria | Ed25519 sobre o `compositeHash` | **não resiste sozinha**: se a curva cair, uma assinatura apresentada depois deixa de provar autoria |
| Sigilo | AES-256-GCM no conteúdo; troca de chave por curva nas aplicações | o AES-256 resiste; a troca de chave por curva, não |

A data de uma prova já feita não se perde por causa do quântico: ela depende de hash.

O que já está em produção (21/dez/2026):

- **Atestado da raiz só com hash.** A raiz de cada época ancorada recebe uma assinatura SLH-DSA-SHA2-128s (FIPS 205, sem estado): 153 de 153. A chave pública é `db1caf4271501ba278ba0f5918aea85e560f58ab2b58c2742065d646669c4f89`, publicada no `POS-QUANTICO.md` do pacote. **FATO DE SERVIÇO.**
- **MirrorAnchor.** Testemunha diária com ML-DSA-65 (FIPS 204), fora do app e separada da assinatura do selo (§7).
- **Segunda âncora e encadeamento** (§6.2 e §6.3): a data do histórico inteiro fica presa a hash e a mais de uma rede.

O que não resiste hoje, e está dito: a autoria do selo depende só da Ed25519, porque a SPEC V1.2 não tem assinatura pós-quântica. O desenho dos próximos passos está público desde 3/dez/2026 no `POS-QUANTICO.md` do espelho do selo (`github.com/context-trust/seal`) e do pacote do npm. Ele não faz parte deste documento porque ainda não está em produção.

O SLH-DSA é norma do NIST, mas não está na lista CNSA 2.0 da NSA para assinatura. Não chamamos o atestado de "padrão NSA".

---

## 9. Governança

- **Administração hoje:** **uma única conta**, numa carteira de hardware, administra, atualiza e pausa os contratos. Quem ancora não administra: são contas diferentes, e os papéis estão listados com o comando de conferência em `CONTRATOS.md`.
- **Não há multisig hoje.** O contrato de timelock existe e está desligado.
- **O que a governança não alcança:** a prova dos selos já emitidos não depende dela. O envelope é autocontido, e as raízes já registradas não se apagam.

---

## 10. Biblioteca e conformidade

`@contexttrust/seal` **1.4.7** (npm, 15/dez/2026) é a implementação de referência do selo V1.2:

- normalização, BLAKE3, hash composto, Ed25519 e verificação;
- sem rede, sem banco, sem servidor;
- TypeScript com ESM; roda no navegador e no Node;
- dependências: só `@noble/hashes` e `@noble/ed25519`;
- licença Apache-2.0.

**FATO DE CÓDIGO.**

**Dentro do pacote:**

- `SPEC.md` (normativa);
- `CONTRATOS.md` (endereços, verificação e papéis);
- `POS-QUANTICO.md` (o desenho público citado na §8);
- a suíte de conformidade.

**Conformidade:**

- 24 testes, 24 passando, rodados a partir do tarball da 1.4.7 com Node.js 22 em 21/dez/2026;
- os 5 vetores são **selos reais de produção**, do autor e marcados como registros de teste;
- uma reimplementação da SPEC escrita do zero reproduziu selos reais byte a byte.

**Publicação:** exige 2FA humano; CI não é superfície de publicação. O espelho público somente leitura fica em `github.com/context-trust/seal`.

```ts
import { sealContent, verifySeal, generateKeyPair, exportKeyPair } from '@contexttrust/seal'
const kp = await generateKeyPair()
const { publicKey } = exportKeyPair(kp)   // a chave pública em hexadecimal
const { envelope } = await sealContent({
  text: 'o texto a selar',
  author: { displayName: 'Ana', pubkey: publicKey },
  privateKey: kp.privateKey,
  platforms: [],
  baseUrl: 'https://exemplo.org',          // para onde aponta o verifyUrl do envelope
})
const r = await verifySeal(envelope)       // r.valid · r.checks.hashMatch · r.checks.signatureValid · r.checks.sealIdMatch
```

O exemplo foi rodado com a 1.4.7 e passa na checagem de tipos do TypeScript em modo estrito (21/dez/2026).

---

## 11. O que o protocolo NÃO prova

Declaração normativa (SPEC §8):

1. **Não prova identidade civil.** Prova posse de uma chave; ligar a chave a uma pessoa é papel de uma atestação externa.
2. **Não prova veracidade.** Um conteúdo falso pode ser selado com perfeição.
3. **Não prova origem.** A URL de verificação, a plataforma e o nome de exibição são metadados, não assinados.
4. **Não prova anterioridade sem âncora.** O `timestamp` é autodeclarado; só a inclusão on-chain dá data conferível por terceiros.
5. **Não guarda o conteúdo por você.** A permanência é opcional e explícita.

Uma assinatura válida vincula os dados assinados a uma chave pública. O selo isolado não identifica civilmente a pessoa, não prova autoria intelectual nem demonstra consentimento com um negócio. O vínculo com uma pessoa depende de evidências adicionais.

O horário declarado pelo usuário não é uma data independente. A inclusão verificada vincula o compromisso ao bloco de referência, sob as premissas da rede. Ela não determina a hora exata de criação, a primeira autoria nem a precedência sobre toda obra anterior. Um elo posterior de encadeamento não recria a precisão temporal da âncora original.

Limites técnicos, além dos normativos:

- **Conteúdo previsível pode ser adivinhado.** A folha da árvore deriva só do hash do conteúdo, sem sal, e o recibo é público para quem tem o hash. Quem desconfia de um conteúdo curto ou previsível pode calcular o hash e descobrir se e quando ele foi ancorado. O conteúdo em si nunca vai para a rede.
- **As testemunhas dependem das mesmas funções de hash.** Polygon, Bitcoin e o carimbo RFC 3161 recebem a mesma raiz, feita com BLAKE3 e keccak256. Se uma dessas funções cair, as testemunhas caem juntas.
- **O recibo depende do serviço para ser obtido** (§6.4), e o serviço de época é operado por uma única empresa.
- **Quem ancora é uma conta só**, com chave de curva elíptica (§9).

---

## 12. Reproduza as provas você mesmo

Qualquer RPC público da Polygon responde:

```bash
RPC=https://polygon-bor-rpc.publicnode.com
# ContentRegistry.version() == "8.1.0"
curl -s $RPC -X POST -H 'Content-Type: application/json' \
 -d '{"jsonrpc":"2.0","id":1,"method":"eth_call","params":[{"to":"0x70a656FDcf9Cab966a5C9c283563a22f3D813c32","data":"0x54fd4d50"},"latest"]}'
# CTXToken.totalSupply() == 0 (contrato sem uso, §7)
curl -s $RPC -X POST -H 'Content-Type: application/json' \
 -d '{"jsonrpc":"2.0","id":1,"method":"eth_call","params":[{"to":"0xB39a061E3776D8a0120Aaa3E20A1a1A93766afe1","data":"0x18160ddd"},"latest"]}'
# MirrorAnchor.latestEpochId(): dia UTC da última testemunha
curl -s $RPC -X POST -H 'Content-Type: application/json' \
 -d '{"jsonrpc":"2.0","id":1,"method":"eth_call","params":[{"to":"0xD950cDdc624A9C16D6018B8DF95dfE9ED0729e38","data":"0x73e2144f"},"latest"]}'
# implementação atrás de um proxy (slot ERC-1967)
curl -s $RPC -X POST -H 'Content-Type: application/json' \
 -d '{"jsonrpc":"2.0","id":1,"method":"eth_getStorageAt","params":["0x70a656FDcf9Cab966a5C9c283563a22f3D813c32","0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bbc","latest"]}'
```

Para conferir uma prova:

1. baixe o recibo em `https://proof.trustlayers.com.br/v1/recibo/<blake3 do arquivo>`;
2. recalcule a folha e suba pelos irmãos até a raiz;
3. confirme que `knownRoots(raiz)` responde `true` no ContentRegistry;
4. confira o `.ots` com qualquer cliente OpenTimestamps;
5. confira o carimbo RFC 3161 com `openssl ts -verify`, como o próprio recibo descreve.

A biblioteca e a conformidade: `npm pack @contexttrust/seal@1.4.7`, depois `npm install --ignore-scripts` e `node --test test/*.test.mjs` dentro do pacote.

---

## 13. Estado em 21/dez/2026

Só o que está em produção.

| Frente | Estado |
|---|---|
| Época diária na Polygon | **no ar:** 153 épocas |
| Segunda âncora no Bitcoin | **no ar:** 153 confirmadas |
| Carimbo RFC 3161 da raiz | **no ar:** 153 carimbadas |
| Épocas encadeadas | **no ar** desde 13/dez/2026 |
| Atestado SLH-DSA da raiz | **no ar:** 153 de 153 |
| Recibo e verificação públicos | **no ar** |
| Biblioteca e conformidade | **no ar:** 1.4.7, 24 de 24 |
| Leitor do selo com correção de erro | **no ar** nos apps |
| TrustSealNFT, ValidatorRegistry, DisputeResolution e CTXToken | **implantados e sem uso** (§7) |
| Lotes da rede social | **sem selo novo** desde 10/out/2026 |

---

**proof, not promises.**

*cøntextTrust · protocolo aberto · operado por trustLayers · medido em 21/dez/2026.*

Texto original do whitepaper © 2026 Rodrigo Tenuta Reche e Alberto Kalin Youssef Matulaitis, sob [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), salvo indicação distinta. Ao compartilhar, atribua autoria, indique alterações e observe a licença aplicável às adaptações. A biblioteca `@contexttrust/seal`, a SPEC e a suíte incluídas no pacote seguem a [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) e os avisos do pacote. Dependências, contratos externos e materiais de terceiros seguem suas licenças próprias. Não se concede licença geral de marca.
