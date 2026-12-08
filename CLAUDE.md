# Treino na Sala

App de treino em casa sem equipamento (força, condicionamento e perda de gordura), feito para o Mardonyo usar no celular. É um PWA publicado pelo GitHub Pages e instalado no Android pelo Chrome.

- Endereço: https://mdmorais25-bot.github.io/treino-na-sala/
- Repositório: mdmorais25-bot/treino-na-sala, branch `main`, publicado a partir da raiz (`/`).

## Arquivos

- `index.html`: o app inteiro (HTML, CSS e JavaScript num arquivo só, sem build nem dependências).
- `manifest.webmanifest`: nome, cores e ícones para instalar.
- `sw.js`: service worker. Busca a página na rede primeiro e cai para o cache quando estiver offline.
- `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`: ícone azul com o boneco agachado.

## Como o app está organizado (dentro do index.html)

- Abas: Hoje, Plano, Histórico, Perfil (rota pelo `#hash`).
- Treinos: A (pernas e core, força), B (peito, costas e braços, força), C (circuito de condicionamento). Cada um tem 3 níveis: Iniciante, Intermediário, Avançado (`W`).
- Cada sessão: aquecimento geral, 2 min de mobilidade específica do treino (`MOB`), o treino, alongamento específico no final (`COOLS`). Mobilidade e alongamento nunca são cortados.
- Tempo disponível (15/20/30/45 min): `config()` escolhe exercícios, séries ou voltas para caber no tempo.
- Perfil opcional (peso, altura, objetivo, atividade, teste de flexões e agachamentos, dias, saúde): `recommend()` define níveis, frequência e fase de adaptação para sedentários.
- Sessão guiada: demonstração dos exercícios (pode pular), contagem "3, 2, 1", voz em pt-BR (pode desligar).
  - Narração por fases (`INTRO`, `announce`): aquecimento, mobilidade, transição de 20 s "Aquecimento concluído" (passo com `tr:1`), começo do treino, alongamento, respiração.
  - Contagem guiada das repetições (`repTick`): a voz fala cada número no ritmo do exercício (`CAD` em segundos por repetição, vezes `PACE`), trata os lados (`repInfo`, `SIDE`): exercícios alternados (nome com "alternado", "com salto" ou "Perdigueiro") falam "Direita 1, Esquerda 1…"; os unilaterais contam um lado inteiro e dizem "Agora, a perna esquerda". Passa sozinha para o descanso.
  - Voz ajustável no cartão "Ajustes do treino": velocidade (`S.vrate`, padrão rápida) e quanto fala (`S.vmode`: completa ou resumida; `V(completa, resumida)` escolhe a frase). Botão "Testar voz".
  - O exercício só começa depois que a voz termina a instrução (`say` com callback, `X.wait`, `go()`), com botão "Começar agora". Sem voz ou se a fala falhar, começa na hora. O boneco se move no mesmo ritmo. Pode desligar (`S.count`).
  - Descanso ajustável (`S.restPref`: 'auto' ou segundos; gestante no mínimo 60 s), mais botões −15 s e +15 s no descanso. Ajustes ficam no cartão "Ajustes do treino" da aba Plano.
- Treinos 01 e 02 (`ROUT`): rotinas fixas montadas pelo Mardonyo, cada uma em 4 blocos. São o padrão fora do modo gestante (`usingT1()`; `S.plan`: 'abc' volta aos treinos A, B e C).
  - Biblioteca única de exercícios em `EX` (cada exercício uma vez só, reaproveitado). Cada rotina lista blocos por tipo: `warm` (tempo), `cardio` (40 s/20 s, sem saltos), `str` (séries com repetições `r` a 4 s por repetição, ou tempo `t`), `stretch` (30 s por lado). `bItems()` calcula as doses e `stepsR(id, modo)` monta a sessão.
  - T01 "Condicionamento inicial" (halteres de 4 kg, cadeira, parede). T02 "Resistência e mobilidade" (sem halteres: cardio de 6 exercícios, prancha na parede, extensão braço/perna em pé, equilíbrio com cadeira, 6 alongamentos).
  - Aba Hoje: seletor Treino 01/02 (`S.rsel`), sugere o próximo alternando pela última rotina feita (`nextR()`). Versões: completa, leve (1 série de força e cardio 30 s/30 s) e só mobilidade e alongamento (`RMODE`; `data-mode`).
  - Explica o movimento por voz, faz "3, 2, 1" antes de cada exercício (`X.pc`), avisa "Fim do descanso" e a troca de lado/sentido/perna na metade (`sw`: `SWLADO`, `SWSENT`, `SWPERNA`).
  - No fim pergunta como foi (`FEELT1`). Fica no histórico com `type` 'T1'/'T2' e `var` (versão). "Senti dor" mostra aviso na aba Hoje (`S.lastPain`) com atalho para só mobilidade e alongamento. Use essas avaliações para montar os próximos treinos.
  - Para um Treino 03: acrescente exercícios novos em `EX` (e o desenho em `PO`/`FIG`) e uma entrada em `ROUT`.
- Ilustrações: bonecos de traço animados entre duas poses (`PO` e `FIG`). No modo gestante o boneco ganha barriga (`.bel`; `front:1` marca poses de frente).
- Modo gestante (`S.profile.mode==='gest'`): dados em `WG`, `WARMG`, `MOBG`, `COOLSG` (alongamento + respiração e assoalho pélvico), `LVG`. O nível é o trimestre, calculado pela semana informada mais o tempo passado (`gWeek`, `triOf`). `applyMode()` troca as variáveis `W`, `MOB`, `COOLS` etc. a cada `route()`.
  - Sem liberação do obstetra ou com alguma condição de `CONDS`, os treinos ficam pausados (`gBlocked`).
  - A partir do 2º trimestre não há exercício deitada de costas. Sem saltos, sem prender a respiração, sempre com apoio.
  - Sem sugestão de subir de nível e sem registro de peso. O fim do treino tem a opção "Senti desconforto", que mostra os sinais de alerta (`DANGER`).
  - Baseado nas recomendações do ACOG para exercício na gravidez. Qualquer mudança aqui deve manter esses cuidados.
- Tela sempre ligada na sessão (`keepAwake`/`letSleep`): Wake Lock que é pedido de novo quando o celular solta, mais um vídeo preto, mudo e invisível em loop como plano B.
- Dados ficam no `localStorage` do aparelho (chave `treino-sala`). Não há servidor.

## Para publicar uma versão nova

1. Edite `index.html`.
2. Em `sw.js`, aumente o número em `const CACHE = 'treino-na-sala-vN'`.
3. Commit e push na `main`. O GitHub Pages atualiza em cerca de 1 minuto.
4. Confira com `curl` se o site publicado já está igual ao arquivo (o domínio `mdmorais25-bot.github.io` está liberado na rede).
5. No celular, a versão nova chega ao abrir o app com internet.

## Preferências do Mardonyo para este app

- Tudo em português do Brasil, linguagem simples.
- Ilustrações enxutas, só o necessário para entender o movimento.
- Ele usa pelo celular e prefere que o Claude faça e confira tudo pelo chat.

## APK para Android (TWA)

- `android/twa-manifest.json`: configuração do app Android (pacote `io.github.mdmorais25bot.treinonasala`). Para uma versão nova do APK, aumente `appVersionCode` e `appVersionName`.
- `android/android.keystore`: chave de assinatura (PKCS12, alias `treino`). A senha fica no segredo `KEYSTORE_PASSWORD` do repositório, nunca no código.
- `.github/workflows/apk.yml`: monta o APK com Bubblewrap no GitHub Actions e publica em Releases. Se falhar, o registro vai para o branch `build-logs` (dá para ler pelo raw.githubusercontent.com).
- O repositório `mdmorais25-bot/mdmorais25-bot.github.io` guarda `.well-known/assetlinks.json` com a impressão digital SHA-256 da chave. Sem ele, o app abre com barra de endereço.
- O conteúdo do app continua vindo do site, então mudanças no `index.html` chegam ao APK sem gerar um novo.
