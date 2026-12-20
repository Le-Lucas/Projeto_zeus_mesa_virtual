# Projeto Zeus — Mesa Virtual
## Conceito e plano da fatia vertical jogável (v1 enxuta)

> Status: **conceito para aprovação de Leandro. Nada implementado.**
> Direção dele: começar pela versão enxuta, com sistema próprio e o universo Zeus, que usa Storyteller.

---

## 1. A ideia em uma frase

Uma mesa virtual no navegador, estilo Owlbear Rodeo na simplicidade de entrar e jogar, mas com identidade e regras do Projeto Zeus: o mestre cria a sala, manda o link, os jogadores entram sem instalar nada, movem tokens num mapa da Cidade Cinza, rolam dados Storyteller e abrem a ficha do personagem — tudo sincronizado em tempo real.

Não é uma cópia genérica de VTT. É **a mesa do universo Zeus**: quem joga o TCG, lê os quadrinhos ou acompanha a lore entra aqui para viver a Cidade Cinza em RPG de mesa.

## 2. Por que enxuta primeiro

VTTs morrem de excesso: cem ferramentas, nenhuma partida. A v1 precisa provar uma coisa só:

**Um mestre e 3–4 jogadores conseguem jogar uma cena inteira do Zeus pelo link, sem instalar, sem manual e sem travar.**

Se isso funcionar e der vontade de jogar de novo, cada ferramenta seguinte entra com motivo. Se não funcionar, nenhuma ferramenta salva.

## 3. A fatia vertical jogável (o que entra na v1)

### 3.1 Sala por link
- Mestre cria a sala com um clique e recebe um link curto (ex.: `mesa/.../sala/ABC123`).
- Jogador abre o link, digita o nome do personagem (ou escolhe um pronto) e entra. **Sem cadastro na v1** — atrito zero, igual ao espírito do Owlbear.
- Papéis: **Mestre** (quem criou) e **Jogador**. Mestre pode promover outro a co-mestre depois; na v1, um mestre só.
- Sala guarda o estado: fechar e reabrir o link volta para o mesmo mapa, tokens e fichas.

### 3.2 Mapa
- Um mapa de fundo por cena, com grade opcional (quadrada, ligável/desligável, tamanho ajustável pelo mestre).
- Mestre troca o mapa da cena (upload de imagem ou mapas prontos do Zeus: Baixa Luz, Setor 7, alta cúpula, Berçário).
- Zoom e arrastar o mapa com mouse e toque; todos veem o mesmo mapa, cada um com seu zoom.
- Desenho simples sobre o mapa (caneta do mestre e dos jogadores, cores por jogador) — barato de fazer e resolve 80% dos “é aqui, ó”.

### 3.3 Tokens
- Token circular com retrato, nome e anel colorido por jogador; NPCs e ameaças com anel vermelho/preto do Terminal da Cúpula.
- Arrastar e soltar com mouse e toque, encaixe na grade opcional.
- Barra de vida/integridade visível no token, editável pelo dono e pelo mestre.
- Mestre adiciona/remove tokens, esconde token dos jogadores (invisível até revelar) e trava movimento fora do turno se quiser.
- Tokens prontos do universo: Adão, Glorya, Moryah, Alice (fachada ONG), Major Voss, EAO, drones, cobaias — reaproveitando as artes já uniformizadas do TCG.

### 3.4 Dados Storyteller (o coração do sistema)
- Rolagem de parada de d10: jogador monta a parada (atributo + habilidade) ou clica direto na ficha.
- Dificuldade ajustável (padrão do sistema), 1s cancelam sucessos conforme a regra adotada, 10s explodem se a mesa usar — **regras configuráveis pelo mestre na sala**, porque “sistema próprio” dele manda, não o padrão de livro.
- Resultado aparece para todos na hora, com animação curta e registro no histórico da sala: quem rolou, parada, dificuldade, sucessos e falha crítica quando houver.
- Rolagem secreta do mestre (só ele vê) e rolagem oculta de NPC.
- Botão rápido: repetir última rolagem e “rolar de novo com +1 dado” (vontade/esforço, se o sistema dele usar).

### 3.5 Ficha de personagem Zeus
- Ficha enxuta em painel lateral, abrível pelo token: nome, conceito, atributos, habilidades, vantagens/qualidades do universo, vitalidade, vontade/força de vontade, e campos livres de notas.
- Clicar num atributo+habilidade monta a parada e rola — ficha e dados são a mesma coisa, não duas telas.
- Jogador edita a própria ficha; mestre vê e edita todas.
- Personagens prontos para entrar jogando (arquétipos da Baixa Luz e do EAO), e ficha em branco para criar.
- Ficha salva na sala e exportável/importável em JSON (o jogador leva o personagem para outra mesa).

### 3.6 Ferramentas de cena que cabem na v1
- **Iniciativa:** lista simples ordenada, token do turno atual destacado, botão “próximo turno” do mestre. Sem automação de regra — só ordem e destaque.
- **Régua/medição:** arrastar de um ponto a outro e ver distância em casas/metros. Barata e muito usada.
- **Névoa simples:** mestre cobre áreas do mapa com retângulos escuros e revela apagando — sem iluminação dinâmica, sem linha de visão. É a versão que funciona sem pesar.
- **Ping:** clicar com tecla/segurar marca um ponto pulsante para todos (“olha aqui”).
- **Histórico/chat curto da sala:** rolagens, entradas/saídas e mensagens rápidas. Sem virar rede social.

### 3.7 Tempo real
- Tudo que um faz, os outros veem na hora: token movendo, dado rolando, ficha mudando, névoa abrindo.
- Presença visível: quem está na sala, cursor/ponteiro de cada um com nome (opcional, ligável).
- Reconexão automática: caiu a internet ou fechou a aba, volta pelo link e cai no estado atual, sem perder ficha nem posição.
- Funciona no PC e no celular (retrato e paisagem), porque a mesa dele já joga pelo celular no itch.

### 3.8 Identidade visual
- Vermelho/preto do Terminal da Cúpula, mesma linguagem do TCG e da vitrine: a mesa parece parte do mesmo universo, não um site genérico com skin.
- Legibilidade primeiro: nome no token, vida, resultado do dado e ficha legíveis em tamanho real no celular — lição já aprendida nas telas do TCG.

## 4. O que fica FORA da v1 (de propósito)

| Fora da v1 | Por quê | Quando entra |
|---|---|---|
| Cadastro/login e contas | Atrito para entrar; link resolve | Quando houver salas persistentes por usuário e monetização |
| Iluminação dinâmica / linha de visão | Caro, pesado e fonte de bug | Depois da névoa simples provada em mesa real |
| Automação completa de regras | Sistema próprio ainda evoluindo; automação errada trava a mesa | Regra a regra, com aval dele |
| Áudio/vídeo embutido | Discord já resolve; embutir custa e quebra | Talvez nunca — link do Discord na sala |
| Marketplace de mapas/tokens | Sem público ainda | Com comunidade e catálogo do universo |
| Campanhas/módulos prontos completos | Conteúdo depois da ferramenta | One-shot do Zeus como primeiro módulo, quando a mesa provar |
| App instalável | Navegador resolve PC e celular | Se o uso mobile pedir |
| Múltiplos mapas/abas por sala | Uma cena por vez basta para provar | v1.1, troca de cena guardando estados |

## 5. Riscos reais (sem maquiagem)

1. **Tempo real é a parte difícil.** Sincronizar tokens, dados e fichas entre 4–5 pessoas, com reconexão e sem um apagar o estado do outro, é o coração técnico. É viável com tecnologia pronta de sala em tempo real, mas é onde mora o maior esforço — não no desenho da tela.
2. **Celular.** Token pequeno, dedo cobrindo o mapa, ficha apertada. Precisa nascer pensando em toque, como a batalha do TCG em retrato, senão repete o problema do painel ilegível.
3. **Custo de manter no ar.** Sala em tempo real precisa de servidor/serviço rodando. Na escala inicial (mesas dele e da comunidade) o custo tende a ser baixo ou zero em planos gratuitos, mas **não é zero para sempre** se crescer — e isso precisa entrar na conta antes de prometer gratuidade eterna.
4. **Abuso de sala pública.** Link vazado = estranho na mesa. Mitigação simples na v1: código da sala, mestre pode expulsar e trancar a sala (ninguém novo entra).
5. **Escopo.** Cada “só mais uma ferramentinha” empurra a primeira partida jogável. A v1 acima já é ousada; cortar dela é melhor que somar.
6. **Regra do sistema próprio.** Dados Storyteller têm variantes (dificuldade, cancelamento, explosão, falha crítica). Se a mesa travar a regra errada, a ferramenta briga com o sistema dele. Por isso: regra configurável pelo mestre desde a v1.

## 6. Ordem de construção proposta

Cada etapa termina jogável/testável, no ritmo dele: prévia, aval, implementação.

1. **Prova da sala:** criar sala, link, entrar com nome, presença em tempo real. *Teste: duas pessoas em aparelhos diferentes se veem na mesma sala.*
2. **Mapa + tokens:** mapa de fundo, grade, tokens arrastáveis sincronizados, zoom/toque. *Teste: mover token no celular e ver mover no PC.*
3. **Dados Storyteller:** parada de d10, dificuldade, sucessos/falha, histórico, rolagem secreta do mestre. *Teste: cena de rolagem completa entre mestre e jogador.*
4. **Ficha Zeus:** painel, clicar e rolar da ficha, vitalidade/vontade, personagens prontos, exportar/importar. *Teste: criar personagem e jogar uma cena só pela ficha.*
5. **Ferramentas de cena:** iniciativa, régua, névoa simples, ping, desenho. *Teste: combate curto com iniciativa e névoa.*
6. **Polimento Terminal da Cúpula:** identidade visual, legibilidade mobile, reconexão, trancar sala/expulsar. *Teste: partida real dele com a mesa, no celular e no PC.*
7. **Primeira cena jogável do universo:** mapa e tokens prontos de uma cena curta do Zeus (ex.: inauguração do centro comunitário ou Setor 7), para a mesa estrear com história, não com tela vazia.

## 7. Decisões para o aval dele

1. **Nome da mesa:** algo do universo (ex.: “Mesa da Cidade Cinza”, “Terminal de Mesa Zeus”) ou nome próprio de plataforma?
2. **Regra de dados padrão:** dificuldade base, 1 cancela sucesso?, 10 explode?, falha crítica como? (configurável, mas precisa de um padrão dele)
3. **Ficha:** quais atributos/habilidades do sistema dele entram na v1, e vitalidade/vontade funcionam como?
4. **Personagens prontos:** quais arquétipos estreiam (EAO, Baixa Luz, resistência)?
5. **Primeira cena:** qual cena do Zeus vira a estreia jogável?
6. **Público inicial:** só a mesa dele primeiro, ou já abre para a comunidade do Discord testar?

---

*Documento de conceito. Nenhuma implementação iniciada. Próximo passo só com aval de Leandro sobre escopo e decisões da seção 7.*
