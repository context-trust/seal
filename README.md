# Espelho público de `@contexttrust/seal`

Este repositório é um **espelho somente-leitura** da implementação de referência do selo cøntextTrust e da sua especificação normativa. O desenvolvimento acontece em um monorepo privado; o que importa para quem verifica está aqui e no pacote publicado no npm.

Ele existe por um motivo específico: o protocolo afirma que **a verificação de um selo continua possível mesmo que a trustLayers deixe de existir**. Uma afirmação dessas exige que o código e a especificação estejam acessíveis fora da nossa infraestrutura, e não apenas dentro de um tarball.

## O que está aqui

| Caminho | O que é |
|---|---|
| `SPEC.md` | especificação **normativa** do selo V1.2: normalização canônica, BLAKE3, hash composto com binding de domínio, assinatura Ed25519, envelope, ordem de verificação, mapa de versões, e o que um selo **não** prova |
| `src/` | a implementação de referência em TypeScript, sem rede, sem banco e sem servidor |
| `test/` | vetores de conformidade (selos **reais**, ver abaixo) e a suíte que qualquer pessoa roda |
| `LICENSE` · `NOTICE` | Apache-2.0 |

## Rodar a conformidade

```bash
npm install
npm run build
npm test
```

Saída esperada (medida de novo em 21/dez/2026, a partir do tarball da 1.4.7): **24 testes, 24 passando**. A pasta `test/` vai também dentro do pacote do npm a partir da 1.4.4, e o `tsconfig.json` a partir da 1.4.8, então dá para compilar e rodar a conformidade a partir do tarball, sem clonar este repositório.

## Usar a biblioteca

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

Quem decide a validade é `r.valid`, que exige `hashMatch`, `signatureValid` e `sealIdMatch`. Dois campos do resultado dizem menos do que o nome sugere:

- `checks.authorClaimed` (e o alias antigo `checks.authorVerified`, marcado como obsoleto) só diz que o envelope traz chave e nome. Não confere identidade: com a chave do autor trocada, ele continua `true`, e a assinatura falha.
- `protocolVersion` é a fórmula que fechou o hash composto, não a versão declarada no envelope. Um envelope 1.2.0 sem `ancestry` fecha pela fórmula 1.1, que é idêntica (SPEC §7.4).

## De onde vêm os vetores de teste

Os cinco vetores em `test/vectors.json` são **selos reais**, extraídos da tabela de produção. Nenhum foi construído para o teste, e é justamente por isso que valem: eles exercitam as fórmulas contra dados que o produto gerou de verdade, com linhagem de 2, 8 e 9 ancestrais, texto com acento, emoji e quebra de linha, e casos com e sem mídia.

Três esclarecimentos que um auditor vai querer, e que preferimos dar antes da pergunta:

- **Todos os cinco pertencem a uma única pessoa, o autor deste repositório, e estão marcados como registros de teste** (`is_test`). Nenhum conteúdo de terceiro aparece aqui.
- **No produto, a visibilidade deles é privada ou protegida.** Isso significa que `api/verify` não devolve o texto, e este repositório devolve. Não é vazamento nem inconsistência do protocolo: é uma decisão de quem é dono dos cinco selos, tomada para que a conformidade possa ser conferida contra dado real. Se a visibilidade fosse a de outra pessoa, a decisão não seria nossa para tomar.
- **Nenhuma chave privada aparece.** Cada vetor traz apenas a chave pública, os hashes e a assinatura. A verificação de assinatura é feita com a pública, que é pública por definição.

Uma versão anterior deste README dizia que os vetores eram sintéticos. Estava errado, e a contradição foi apontada por uma auditoria externa em 19/ago/2026. O texto acima é o que os arquivos sempre disseram.

## O que NÃO está aqui, e por quê

- **Contratos, aplicação e infraestrutura.** Os contratos on-chain são auditáveis de outro jeito, e melhor: as oito implementações estão **verificadas no Sourcify** (seis `exact_match` e dois `match`) **e também no Polygonscan**, com o código-fonte navegável a partir do endereço. As três últimas foram publicadas no Polygonscan em 19/ago/2026, depois que uma auditoria externa apontou que a frase anterior era ampla demais. Onde os dois serviços divergirem, o Sourcify é a referência. Endereços, comandos e a história dessa correção estão em [`CONTRATOS.md`](./CONTRATOS.md).

## Conferir sem confiar em nós

O pacote publicado é imutável por versão:

```bash
npm view @contexttrust/seal@1.4.8 dist.integrity
```

Um selo real, verificável por qualquer um, sem cadastro:

```
https://trustlayers.com.br/api/verify/e2f47c2f3656ff3a
```

E o registro on-chain, em Polygon mainnet:

```bash
curl -s https://polygon-bor-rpc.publicnode.com -X POST -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"eth_call","params":[{"to":"0x70a656FDcf9Cab966a5C9c283563a22f3D813c32","data":"0x54fd4d50"},"latest"]}'
```

A resposta é a string ABI de `version()`; em 21/dez/2026 ela decodifica para `8.1.0`.

## Whitepaper

O whitepaper do protocolo (modelo de prova, selo, ancoragem, contratos, governança e o que o protocolo não garante), só com o que está em produção: <https://contexttrust.io/whitepaper>.

## Diante de um computador quântico

O que já está em produção está na §8 do whitepaper. O desenho dos próximos passos, que ainda não está em produção e não muda a especificação do selo, está em [POS-QUANTICO.md](POS-QUANTICO.md).

## Histórico de versões

O que mudou em cada versão, inclusive as que só trazem documentação: [CHANGELOG.md](CHANGELOG.md).

*cøntextTrust · Apache-2.0 · proof, not promises.*
