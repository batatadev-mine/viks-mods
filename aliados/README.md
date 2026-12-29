# Aliados (Minecraft Bedrock Edition)

Todo mob que você mata volta como seu aliado: te segue, te protege e te dá presentes quando você interage com ele.

## Instalação rápida

Baixe o arquivo **`Aliados-Bedrock-1.0.1.mcpack`** nesta pasta e abra com o Minecraft. Ative em **Pacotes de Comportamento** (*Behavior Packs*) no seu mundo.

- Não exige recursos experimentais.
- Não exige *Resource Pack* separado.
- Compatível com Minecraft Bedrock `1.26.0+` (`@minecraft/server 2.0.0`).
- Veja o passo a passo completo em [`INSTALACAO.md`](./INSTALACAO.md).

## Como funciona

- **Renascer como aliado:** ao derrotar qualquer mob, ele renasce após 25 ticks (~1,25 segundo) marcado como seu aliado (`aliado_de:`) com a mensagem `✦ <Mob> agora é seu aliado!`.
- **Seguir e proteger:** seus aliados seguem você quando ficam a mais de 6 blocos, se teleportam se ficarem muito longe e atacam inimigos próximos em um raio de 16 blocos.
- **Presentes:** clique/interaja com qualquer aliado para receber um item correspondente ao tipo dele (82 mobs mapeados, recarga de 20 segundos por aliado).
- **Poderes especiais:** mobs pacíficos e fofos contam com poderes de combate próprios adaptados da versão Java.

## Comandos

Todos os comandos estão no namespace `aliados:` e funcionam sem exigir cheats:

| Comando | Função |
| --- | --- |
| `/aliados:reunir [segundos]` | Inicia a contagem regressiva (5 a 3600 s, padrão 60 s) para teleportar você e seu exército para o End. |
| `/aliados:cancelar` | Cancela uma reunião em andamento. |
| `/aliados:quantidade` | Mostra quantos aliados seus estão carregados no mundo. |
| `/aliados:chamar` | Teleporta seus aliados carregados para perto de você. |

## Estrutura da pasta

- `Aliados-Bedrock-1.0.1.mcpack` — Pacote pronto para importar e jogar.
- `mod.yml` — Metadados do mod para listagem e download no site.
- `README.md` — Visão geral e documentação do add-on.
- `INSTALACAO.md` — Guia de instalação para celular e PC.
- `pack_icon.png` — Ícone do pacote.
- `src/Aliados_BP/` — Código-fonte completo do *Behavior Pack*.

## Informações técnicas

- **Versão:** `1.0.1` (porte de `Aliados 1.0.0+26.3` para Fabric)
- **Plataforma:** Minecraft Bedrock Edition
- **Motor mínimo (`min_engine_version`):** `1.26.0`
- **Dependência:** `@minecraft/server 2.0.0`
