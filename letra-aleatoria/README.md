# Letra Aleatória (Minecraft Bedrock Edition)

A cada rodada uma letra é sorteada. Você tem **10 segundos** para se posicionar em cima de um bloco que começa com aquela letra em **português (PT-BR)** — todo o resto desaparece até a bedrock.

## Instalação rápida

Baixe o arquivo **`LetraAleatoria-Bedrock-1.0.0.mcpack`** nesta pasta e abra com o Minecraft. Ative em **Pacotes de Comportamento** (*Behavior Packs*) no seu mundo.

- Não exige recursos experimentais.
- Não exige *Resource Pack* separado.
- Compatível com Minecraft Bedrock `1.26.0+` (`@minecraft/server 2.0.0`).
- Veja o passo a passo completo em [`INSTALACAO.md`](./INSTALACAO.md).

## Como funciona

- **Início automático:** o ciclo começa 2 segundos após o primeiro jogador entrar no mundo e se repete a cada 30 segundos.
- **Sorteio inteligente (`presentes`):** por padrão, analisa os blocos da sua área e sorteia apenas letras realmente presentes (ignorando `bedrock`).
- **Remoção rápida:** usa `fillBlocks` nativo em C++ com cache de `BlockTypes.getAll()` para apagar fatias `16×16×16` sem travar o jogo.
- **Dicionário PT-BR:** nomes oficiais em português mapeados em `scripts/letras.js`, com regras por sufixo para minérios (`M`), tábuas (`T`), lajes (`L`), lã (`L`), vidro (`V`), gerador (`G`), lava (`L`) e mais.

## Comandos

Todos os comandos estão no namespace `letra:` e funcionam sem exigir cheats:

| Comando | Função |
| --- | --- |
| `/letra:start` | Inicia o desafio automático. |
| `/letra:stop` | Pausa o desafio. |
| `/letra:girar [letra]` | Gira uma nova letra imediatamente (opcionalmente forçando uma letra). |
| `/letra:proxima <letra>` | Fixa a próxima letra a ser sorteada. |
| `/letra:sortear` | Volta ao sorteio aleatório. |
| `/letra:tamanho <1-6>` | Ajusta o tamanho da área em chunks (padrão: `2`). |
| `/letra:modo <presentes\|todas>` | Alterna entre só letras presentes na área ou todas. |
| `/letra:olhar` | Mostra o nome em PT-BR e a letra inicial do bloco que você está olhando. |

## Estrutura da pasta

- `LetraAleatoria-Bedrock-1.0.0.mcpack` — Pacote pronto para importar e jogar.
- `mod.yml` — Metadados do mod para listagem e download no site.
- `README.md` — Visão geral e documentação do add-on.
- `INSTALACAO.md` — Guia de instalação para celular e PC.
- `pack_icon.png` — Ícone do pacote.
- `src/LetraAleatoria_BP/` — Código-fonte completo do *Behavior Pack*.

## Informações técnicas

- **Versão:** `1.0.0`
- **Plataforma:** Minecraft Bedrock Edition
- **Motor mínimo (`min_engine_version`):** `1.26.0`
- **Dependência:** `@minecraft/server 2.0.0`
