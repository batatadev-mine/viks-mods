# Clones 30s (Bedrock 5.0.0)

Add-on para Minecraft Bedrock (`min_engine_version: 1.26.0`, `@minecraft/server: 2.0.0`, sem toggles experimentais) que grava e reproduz clones em **20 TPS** com cópia fiel de poses, ações simultâneas, equipamentos, encantamentos e drops.

## Recursos da versão 5.0.0

- **16 poses base** (`clones:estado` 0–15): parado, caminhando, correndo, pulando, caindo, agachado (parado e andando via osso `waist`), nadando (`swim` e `swim_idle` com checagem real de pés + peito na água), voando de élitro, **riptide** (tridente com correnteza), escalando, montado e dormindo.
- **5 camadas independentes sobrepostas (28 animações Molang)**: `holding`, `swing` (incluindo golpe da **clava/mace** com hold de 8–10 ticks), `shield_main`, `shield_off` e `use_item` 0–7 (arco, comer/beber, besta carregando/carregada, tridente, luneta, chifre de cabra e pincel).
- **Movimento sem subir em blocos vizinhos**: `teleport` com `checkForBlocks: false` e `clearVelocity()`.
- **Equipamentos e drops fiéis**: armaduras, itens na mão principal/secundária e drops preservam encantamentos, brilho (*glint*) e `nameTag`.
- **Chat limpo**: mantém a skin padrão do mod e exibe apenas o aviso único sobre a limitação interna da Mojang para cópia automática de skins.

## Exclusões intencionais

- `is_pushable_by_piston: false` (sem empurrão/impulso por pistões).
- Sem ativação de circuitos de redstone.

## Skin

Consulte `src/Clones30s_RP/TROCAR_SKIN.md` para trocar a skin padrão manualmente.
