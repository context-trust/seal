# Selo cøntextTrust: caminho pós-quântico

Estado: **desenho público, com partes já em produção** (a seção 6 diz quais). Este documento diz o que o selo prova hoje, onde ele depende de criptografia que pode cair, e o que vai mudar. Publicado em 3 de dezembro de 2026.

Nada aqui altera a especificação vigente ([SPEC.md](SPEC.md), V1.2). Selos já emitidos continuam verificando do mesmo jeito, para sempre.

## 1. O que resiste hoje e o que não resiste

| Propriedade | Do que depende hoje | Diante de um computador quântico ou de uma quebra da curva |
|---|---|---|
| Existência e integridade (os bytes existiam na data) | BLAKE3, árvore de Merkle em keccak256, data do bloco | Resiste. Funções de hash de 256 bits perdem margem, não caem |
| Autoria (quem selou) | Assinatura Ed25519 sobre o `compositeHash` | **Não resiste.** Ver a seção 2 |
| Sigilo (modalidade cifrada) | AES-256-GCM no conteúdo; troca de chave por X25519 nas aplicações | O AES-256 resiste. A troca de chave por curva, não |

## 2. A limitação que declaramos

O `compositeHash` compromete o conteúdo e a chave pública do autor (SPEC, seção 3.3). A assinatura é feita **sobre** ele e, por isso, fica **fora** dele. O que a âncora de tempo data é o `compositeHash`, não a assinatura.

Enquanto o Ed25519 for seguro, isso não importa: só o dono da chave produz a assinatura. Se o Ed25519 cair, uma assinatura apresentada depois deixa de provar que o dono assinou. A prova de existência continua de pé; a de autoria passa a depender de quem guardou a assinatura.

Preferimos escrever isso antes de alguém precisar descobrir.

## 3. As regras do desenho

1. **Nenhuma criptografia própria.** Só primitivas padronizadas e publicamente atacadas há anos (FIPS 203, 204 e 205, mais as que já usamos).
2. **Híbrido sempre.** Clássico e pós-quântico juntos; a prova vale só se os dois fecham. Um ataque precisa derrubar as duas famílias.
3. **Famílias diferentes por camada.** Curva, reticulado e hash. O que é de longo prazo se apoia em hash.
4. **O tempo é defesa.** O que foi datado antes de uma quebra continua sendo prova depois dela.
5. **Aditivo.** Regra nova vale para a emissão, nunca para a verificação. V1.0, V1.1 e V1.2 verificam para sempre.
6. **Um identificador de suíte** dentro do que é assinado, para que trocar algoritmo seja trocar um número.
7. **Quem verifica não depende de nós.** O verificador avulso aprende a suíte nova e continua funcionando sem servidor nosso.

## 4. O que vai mudar

| Camada | Hoje | Proposto |
|---|---|---|
| Hash | BLAKE3 no conteúdo, keccak256 na árvore | A folha passa a comprometer também o SHA-256 do conteúdo |
| Tempo | Raiz da época na Polygon | Segunda âncora no Bitcoin (OpenTimestamps) em toda época; cada raiz inclui a raiz anterior; atestado da raiz com SLH-DSA |
| Autoria | Ed25519, fora da folha | A folha compromete o hash das assinaturas; assinatura composta Ed25519 + ML-DSA-65; SLH-DSA nos atos de maior valor |
| Sigilo | X25519 | X-Wing (X25519 + ML-KEM-768) |

Para o que já foi emitido: uma **época de renovação**, em que o conjunto das assinaturas existentes é comprometido e datado antes de qualquer quebra.

## 5. Onde este desenho pode falhar

- **Sigilo não tem defesa de tempo.** Uma assinatura antiga se salva pela data; um cifrado antigo não. Se as duas famílias de troca de chave caírem, quem tiver guardado a chave embrulhada abre o conteúdo.
- **Cifrado em rede pública permanente** depende do AES-256 para sempre.
- **Composição.** Combinar primitivas boas de forma errada é o erro mais comum. Este desenho ainda não passou por revisão criptográfica externa, e não deve ser tratado como seguro até passar.
- **Implementação.** As bibliotecas pós-quânticas em JavaScript são recentes.
- **A cadeia que nos ancora** usa curva elíptica. Por isso a segunda âncora e o encadeamento das épocas.

## 6. Estado

| Item | Estado em 15/dez/2026 |
|---|---|
| Desenho e análise de falhas | escritos e datados em 3/dez/2026 (hashes abaixo) |
| Época de renovação, primeiro manifesto | feita em 3/dez/2026 |
| Segunda âncora no Bitcoin | em produção: 146 épocas diárias confirmadas por OpenTimestamps até 15/dez/2026 |
| Cada raiz inclui as raízes anteriores | em produção desde a época 143 (13/dez/2026) |
| Atestado da raiz com SLH-DSA | **em produção desde 15/dez/2026**: cada época ancorada recebe uma assinatura SLH-DSA-SHA2-128s (FIPS 205) da raiz; as épocas antigas são atestadas aos poucos. Chave pública abaixo |
| Assinatura composta Ed25519 + ML-DSA-65 no selo | **não implementado**; a SPEC continua V1.2 |
| A folha compromete também o SHA-256 do conteúdo | **não implementado** |

Esta tabela trata da **especificação do selo** (SPEC.md) e do serviço de âncora das épocas. Aplicações construídas sobre o selo podem adotar partes deste desenho antes; isso não muda a especificação nem a forma de verificar um selo.

Um exemplo, medido em 14/dez/2026: o embrulho híbrido de chaves de conteúdo (X-Wing, X25519 + ML-KEM-768) já roda no serviço de uma aplicação, o trustLayers Proof, e chega aos usuários dela com as próximas versões. Isso é da aplicação, não da especificação do selo.

Histórico desta tabela: em 3/dez/2026, só o desenho, o manifesto e a âncora no Bitcoin existiam; em 8/dez/2026 eram 129 épocas confirmadas no Bitcoin; em 14/dez/2026 eram 142 confirmadas e o atestado SLH-DSA aguardava a criação da chave.

### Chave pública do atestado das épocas

```
db1caf4271501ba278ba0f5918aea85e560f58ab2b58c2742065d646669c4f89
```

SLH-DSA-SHA2-128s (FIPS 205), 32 bytes em hexadecimal. Gerada em 15/dez/2026 numa cerimônia feita pelo responsável pelo protocolo, Rodrigo Tenuta Reche, no computador dele, sem nenhum assistente de IA em execução. A semente foi gravada direto no serviço de âncora e não existe em nenhuma outra cópia. A primeira assinatura (época 143) foi conferida no mesmo dia, fora do serviço, com duas implementações independentes do FIPS 205.

Esta é a chave que vale. Uma troca de chave, se houver, será anunciada aqui, com data, antes de valer.

## 7. Prova de data deste desenho

Dois documentos internos foram ancorados em 3 de dezembro de 2026, na época diária que fecha às 00:00 UTC:

- Desenho e análise de falhas: BLAKE3 `add7797fc6ca3a77c7f9796d68083c1ce56a77f3ac5bcae9cba5a91d2e909c70`
- Manifesto da época de renovação: BLAKE3 `23f5b32727d08741ea1058166dca59fc05d465149254228bf8cea4197f0646bc`

A prova cobre a existência, a integridade e a anterioridade dos bytes. Não prova que o conteúdo é verdadeiro.

## 8. Como contestar

Achou um erro neste desenho? É o que queremos. Abra uma issue neste repositório.
