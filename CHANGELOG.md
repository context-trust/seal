# Histórico de versões de `@contexttrust/seal`

Cada versão publicada no npm é imutável. Esta lista diz o que mudou em cada uma, para quem audita o histórico. "Só documentação" quer dizer que o código compilado (`dist/`) é byte a byte o da versão anterior.

| Versão | Data | O que mudou |
|---|---|---|
| 1.4.8 | preparada em 21/dez/2026 | Só documentação e pacote. O `tsconfig.json` passa a ir no pacote, e `npm run build` funciona a partir do tarball. `README.md` ganha um exemplo de uso que roda e explica o que `authorClaimed`, `authorVerified` e `protocolVersion` dizem e o que não dizem. O `dist/` é byte a byte o da 1.4.7. |
| 1.4.7 | 15/dez/2026 | Documentação e comentários. O símbolo de proibido sai de um comentário de `src/seal.ts` e do nome de um teste; o `dist/` difere da 1.4.6 só nesse comentário. `POS-QUANTICO.md`: a linha de estado do topo passa a dizer que partes do desenho já estão em produção, e a contagem do Bitcoin é a de 15/dez/2026. `README.md` aponta para o whitepaper. |
| 1.4.6 | 15/dez/2026 | Só documentação. `POS-QUANTICO.md` com o estado de 15/dez/2026 (âncora no Bitcoin, raízes encadeadas, atestado SLH-DSA das épocas em produção, com a chave pública). `CONTRATOS.md`: esclarece o alcance dos contadores do CTXToken, com o bloco da leitura, e distingue o registro experimental das funções da biblioteca; os papéis foram conferidos de novo. `SPEC.md` §7.4: a linha do V1.0 passa a dizer o que o código faz (confere e sinaliza formato obsoleto). Este arquivo passa a existir. |
| 1.4.5 | 9/dez/2026 | Só documentação. `CONTRATOS.md` com os papéis medidos de novo; faltava a conta que ancora as épocas. |
| 1.4.4 | 8/dez/2026 | Só documentação. A pasta `test/` passa a ir no pacote; `version()` 8.1.0 dito; escopo do estado pós-quântico. |
| 1.4.3 | 8/dez/2026 | Só documentação. `CONTRATOS.md` e `POS-QUANTICO.md` passam a ir no pacote. |
| 1.4.2 | 20/ago/2026 | Só documentação. A SPEC publicada é realinhada com a do espelho. |
| 1.4.1 | 16/ago/2026 | Só documentação. O pacote passa a apontar para o espelho público `github.com/context-trust/seal`. |
| 1.4.0 | 12/ago/2026 | `verifySeal` passa a conferir o `sealId` por prefixo (SPEC §3.4). Antes, um envelope com `sealId` adulterado era aceito. Dependência `@noble/ed25519` v3. |
| 1.3.0 | 4/ago/2026 | Versão publicada antes do espelho público. |
| 1.2.0 | 28/jul/2026 | Primeira versão publicada. |

Conferido em 14/dez/2026 a partir dos tarballs do npm: o `dist/` é idêntico da 1.4.0 à 1.4.5; nenhuma versão contém chave, senha, token de acesso ou caminho de máquina.
