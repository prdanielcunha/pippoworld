# Fase 1 — Consolidação da v31 como versão oficial

Data: 19/12/2026. Decisão do responsável: arrumar o Pippo em fases, começando por
consolidar o que já funciona, sem reescrever o jogo e sem trocar a técnica de
animação nesta fase.

## Versão oficial

A **v31 2,5D** (`prototypes/pippo-25d/dist/`) é a versão oficial do Pippo World:
quintal, jardim e Casa da Música com cinco instrumentos de gravações reais
licenciadas. A base 3D Babylon na raiz e a PR #1 em rascunho são frentes
históricas/provisórias e **não** devem receber funcionalidades novas; arquivar ou
encerrar é decisão separada do responsável. A regra anatômica v31 continua
canônica: pulso preso a pixels opacos do corpo durante todo o golpe; não
restaurar a rotação com pulso solto das v28–v30.

Endereço público planejado: `https://games.millionsnest.com/pippo-world/`
(hub MillionsNest Games). A prévia anterior segue em
`https://pippoworld-preview.vercel.app/`.

## Verificação executada nesta fase

- 21 suítes Node em `tests/*.cjs`: todas aprovadas.
- 3 suítes Python (`activity-assets`, `recorded-assets`, `wrist-registration`):
  aprovadas.
- Ensaio no Chromium local (mobile 390×844 e desktop 1280×800), com capturas:
  quintal, carinho, bola, jardim, rega até a flor abrir, Casa da Música e os
  cinco instrumentos (teclado, bateria, xilofone, chocalho, pandeiro)
  responderam ao toque; sem overflow horizontal.
- Isto **não** é aceite em iPhone físico, não mede FPS/latência reais nem
  qualidade auditiva no aparelho. O aceite continua sendo o responsável jogando
  no iPhone dele.

## Defeitos reais encontrados e corrigidos

1. **404 no console ao abrir** — faltava favicon. Adicionado ícone SVG inline
   no `index.html`.
2. **Texto de dica do jardim tampado pelo botão "Vamos regar"** no celular
   (lia-se só "…gador para abrir a flor"). A dica do jardim agora ocupa a
   metade direita do palco, sem ficar atrás do botão.
3. **Imagem de referência de 1,6 MB carregando na abertura** mesmo escondida no
   diálogo de comparação (`assets/original.png` era a única sem
   `loading="lazy"`). Agora carrega só quando necessária.
4. **Sem descrição/prévia de compartilhamento** — adicionadas meta description
   e Open Graph apontando para o endereço público planejado.

Artes originais, atlas, áudios e licenças não foram alterados.

## Pendências conhecidas (fases seguintes)

- **Fase 2 — animação na raiz:** caminhada de 4 poses, transições e anatomia
  dos instrumentos continuam limitadas pela técnica de recorte articulado;
  rótulos da bateria (prato/chimbal/tom) ficam parcialmente cobertos no
  celular. Resolver a técnica antes de multiplicar poses.
- **Fase 3 — coração do produto:** voz pt-BR do Pippo, amigos (Mimi, Tico,
  Belinha, Lolo), sons naturais licenciados, offline/PWA validado e área
  adulta completa.
- **Peso:** `dist/` tem ~35 MB; há assets históricos não referenciados pelo
  runtime. Otimizar/comprimir exige conferir hash/licença de cada arquivo —
  não apagar por chute.
- **Marca:** disponibilidade do nome Pippo no segmento infantil não confirmada;
  busca de marca antes de qualquer venda.
- **Aceite:** iPhone físico do responsável e, depois, piloto com famílias.
