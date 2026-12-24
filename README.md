# Projeto Zeus — Mesa Virtual (MVP)

Mesa virtual enxuta do universo Zeus, sistema Storyteller, identidade
vermelho/preto do Terminal da Cúpula. Protótipo para teste e veredito
de Leandro, agora com sala online entre aparelhos.

> Atualização de 24/12/2026: **efeito na tela inicial**. Partículas
> vermelhas subindo, scanlines, ruído leve e glow vermelho no logo,
> título e botão principal, adaptados do CSS enviado por Leandro só
> à tela de entrada — layout e fluxo aprovados intactos, sem
> biblioteca externa, animação para ao entrar na sala e respeita
> movimento reduzido do aparelho.
>
> Atualização de 22/12/2026: **Zeus, dano contra o Vigor**. No target
> Storyteller são três batidas na mesma cena, sem menu novo: ataque,
> defesa na tela do defensor e, se passar, a chamada **Rolar dano ×
> Vigor** — um clique e os dados de dano da arma caem no tabuleiro,
> seguidos dos dados de Vigor (+ absorção de armadura da ficha).
> Sucessos extras do ataque somam dados de dano; o que sobrar do
> Vigor vira dano proposto na Vitalidade, só entrando ao confirmar
> (ou direto, se o mestre escolheu esse modo — mas nunca antes do
> Vigor). **1 no dano e no Vigor não anula sucesso** (ataque, defesa
> e parada comum seguem a configuração da sala). Arma, dano (d10) e
> absorção ficam na ficha Zeus. TPK e sala própria não mudaram.
>
> Atualização de 22/12/2026: **dado 3D rolando no tabuleiro**. Ao
> rolar, o poliedro de verdade (d20 no TPK, d10 no Zeus, dado da
> expressão na sala própria) é lançado de uma borda do mapa, quica
> nas bordas, colide com os outros dados, perde velocidade pelo
> atrito e pousa na face do valor rolado, com sombra e número em
> cada face. A trajetória é a mesma em todas as telas (semente
> enviada junto da rolagem pública); a secreta continua só na tela
> do mestre. Nenhum cálculo mudou.
>
> Atualização de 21/12/2026: **uma mesa, três portas**. Ao criar sala
> (e ao entrar na conta), abre o modal de sistema: **TPK — Blood
> Combat** (Eldanya grimdark, criação guiada com trava de pontos,
> HP/Estamina/MP/RD/CD calculados e dados d20 de teste, ataque e dano
> com custos debitados), **Projeto Zeus** (como estava) e **sala
> própria** (atributos, recursos e motor genérico de dados definidos
> pelo mestre: expressão como 2d6+3, d20 + bônus ou pool de sucessos).
> Conta, convite só de jogador, tokens, assets, turnos e segurança são
> os mesmos nos três sistemas; quem entra por convite recebe o sistema
> da sala do mestre.
>
> Correção de 22/12/2026: **botão Passar turno funcionando**. O toque
> no botão da barra de iniciativa subia para o tabuleiro, que capturava
> o ponteiro para arrastar o mapa e o clique nunca chegava ao botão;
> agora botões sobre o mapa (passar turno, zoom, ordem) recebem o
> toque. O jogador na vez passa o turno por pedido validado pelo
> mestre hospedeiro (fora da vez ou pedido duplicado é recusado), e a
> vez é reconhecida também pelo token dele, mesmo com o nome do
> personagem diferente do nome de entrada.
>
> Correção de 22/12/2026: **abas de volta no celular**. Sem o bloco
> de turno no topo, a barra de abas ficava atrás do cabeçalho; agora o
> painel abre acima dele, com Cena, Ficha, Dados, Iniciativa, Registro
> e Mestre sempre visíveis e tocáveis (duas fileiras de três no
> celular). Ficha inteira e turno na aba Dados continuam como aprovado.
>
> Atualização de 22/12/2026: **painel sem poluição**. O bloco de
> turno saiu do topo fixo do painel (onde cortava a ficha em todas as
> abas) e foi para dentro da aba **Dados**, junto da rolagem:
> passar/voltar turno, iniciar e encerrar combate ficam ali. A aba
> **Ficha** mostra só a ficha completa, com a altura toda do painel
> para rolar. Vale nos três sistemas (TPK, Zeus e sala própria);
> nenhuma regra ou permissão mudou.
>
> Correção de 22/12/2026: **cenas de Eldanya no TPK**. A sala TPK
> abria com os fundos da Cidade Cinza só renomeados; agora tem quatro
> cenas próprias vista de cima, grimdark: **Masmorra** (cena inicial),
> **Taverna**, **Floresta morta e cemitério** e **Castelo em ruínas**,
> cada uma com seu clima sonoro (goteira, lareira, vento e corujas,
> vento e brasas). Sala Zeus continua só com Baixa Luz, Alta Cúpula e
> Setor 7/Biolab; sala própria enxerga as duas bibliotecas de cenas.
> Sala TPK salva com cena Zeus migra sozinha para a Masmorra ao abrir;
> fundo próprio enviado pelo mestre não é tocado.
>
> Atualização de 22/12/2026: **assets de Eldanya** na sala TPK, em
> biblioteca separada da Zeus (36 peças ilustradas vista de cima,
> grimdark/pergaminho sombrio, embutidas no arquivo). **Monstros**
> (goblin, orc, esqueleto, zumbi, lobo sombrio, aranha gigante, ogro,
> cultista, cavaleiro morto-vivo, dragão jovem, vampiro e verme
> carniçal) nascem como **tokens NPC do mestre**, com HP, iniciativa,
> seta de ataque e caveira ao zerar. **Armas** (espada, alfange,
> machado, arco, besta, cajado e escudo sagrado), **itens** (poção,
> baú, pergaminho, chave, tocha, corda e moedas), **cenário** (porta
> de masmorra, mesa de taverna, barril, fogueira, altar, sarcófago,
> árvore morta, grade de cela e estátua) e **armadilha** são peças
> arrastáveis abaixo dos tokens. Arrastar da biblioteca ou tocar para
> colocar no centro; só o mestre coloca e move, jogador não move nem
> por mensagem forjada. Sala Zeus continua só com os 27 assets Zeus;
> sala própria enxerga as duas bibliotecas.
>
> Atualização de 21/12/2026: refinamento visual aprovado aplicado na
> entrada, no painel, nas abas e nos popups — fonte de leitura (mono só
> em código e números), escrita curta em caixa normal, campos neutros,
> um botão vermelho principal por tela e brilho reservado para turno,
> ataque e morte. Nenhuma funcionalidade mudou.
>
> Atualização de 21/12/2026: entrada limpa. No convite, só nome do
> personagem, código da sala e **Entrar como jogador**; textos
> explicativos removidos. A **Conta Zeus** continua com login, cadastro
> e recuperação de senha, recolhida num item discreto no fim da tela.
>
> Correção de 20/12/2026: o botão Criar sala nova criava a sala, mas a
> tela de entrada não saía da frente (o CSS anulava o `hidden`). Corrigido
> e testado nos fluxos criar como Mestre e entrar por código como Jogador.
> Use este zip novo, não o anterior.
>
> Atualização de 20/12/2026: aba **👑 Mestre** com anotações só do
> mestre (notas da cena e por token, dano/cura e uso de equipamento
> registrados com quem/quando, linha do tempo automática de rolagens e
> iniciativa, editável e exportável). Correção: trocar de token limpa
> o atributo/habilidade marcados na ficha anterior.
>
> Correção de 20/12/2026 (celular): retratos dos tokens e mapas agora
> estão embutidos no próprio `index.html`, então abrir só esse arquivo
> no celular não quebra as imagens; salas antigas com caminhos
> `assets/...` são migradas automaticamente. Barra de ferramentas sem
> cortar “Desenhar”/“Revelar” e caixa de ajuda acima dos botões de zoom,
> sem sobreposição.

## Como testar

1. **Mestre:** abra a página da mesa, digite seu nome, deixe **Sala
   online** marcada, escolha **Mestre** e toque **Criar sala nova**.
   A cena abre pronta na Baixa Luz com Glorya, Adão e um Drone Argus.
   Mantenha essa tela aberta: ela hospeda a sala.
2. Toque **Copiar convite** e mande o link para o jogador. O convite
   (`#convite/CODIGO`) entra **somente como jogador** — não há opção de
   mestre nesse caminho. Links antigos `#sala/CODIGO` também viraram
   convite de jogador.
3. **Jogador, em outro aparelho:** abra o convite, digite o nome do
   personagem e toque **Entrar como jogador**. O código vem travado
   pelo link e a sala online já vem ligada.
4. No topo, o mestre vê “online · aguardando jogador” e depois
   “online · 1 jogador”; o jogador vê “online · conectado ao mestre”.
   Mover token, rolar dado, névoa, desenho e passar turno sincronizam.
5. Sem internet ou com **Sala online** desmarcada, o arquivo local
   continua funcionando sozinho/entre abas e salvo no navegador.

## O que já funciona

- Sala por código/link de convite (`#convite/CODIGO`, entra só como
  jogador), sem cadastro; papéis mestre/jogador; mestre pode trancar a sala.
- Mapa com grade opcional (tamanho ajustável), encaixe na grade, zoom
  (pinça, roda e botões) e arrastar o fundo. Mapas prontos por sistema:
  Zeus tem Baixa Luz, Alta Cúpula e Setor 7/Biolab; TPK tem Eldanya —
  Masmorra, Taverna, Floresta morta e cemitério e Castelo em ruínas;
  sala própria vê os dois conjuntos. Imagem própria do mestre sempre
  pode ser usada.
- Tokens arrastáveis com mouse e toque, retrato, nome e barra de
  vitalidade; token escondido do jogador (só mestre vê, semitransparente).
- Personagens prontos com artes do TCG: Adão, Glorya, Dra. Moryah,
  Alice Moor (fachada ONG), Major Voss, Branko, Batedor da Resistência
  e Drone Argus. Token novo em branco também.
- Ficha Zeus clicável: 9 atributos, 18 habilidades, vitalidade, vontade
  e notas. Toque num atributo + habilidade e role a parada direto da ficha.
  Exportar ficha em JSON.
- Dados Storyteller configuráveis pelo mestre: parada de d10, dificuldade
  (padrão 6), 1 cancela sucesso, 10 explode, falha crítica — tudo ligável
  e salvo na sala. Rolagem secreta, repetir última e rolar com +1 dado.
  Todo resultado entra no registro da sala.
- Iniciativa: montar dos tokens (1d10 + Prontidão), ordem, turno destacado
  no token, próximo turno.
- Ferramentas de cena: desenho sobre o mapa, régua em casas/metros,
  névoa por retângulos (cobrir/revelar, só mestre) e ping.
- Registro da sala com rolagens, entradas e mensagens rápidas.
- Anotações do mestre (aba 👑 Mestre, só para o mestre): notas livres
  da cena e de cada token, botões de dano/cura e registro de uso de
  equipamento/item no token selecionado, linha do tempo automática
  (dano, cura, equipamento, rolagens, iniciativa e turnos, com quem e
  quando), filtro por tipo, editar/apagar registros e exportar tudo em
  texto. Fica salvo na sala; jogador não vê a aba nem recebe as
  anotações ao exportar o estado.
- Exportar/importar o estado inteiro da sala em JSON.
- PC e celular (retrato e paisagem); painel lateral vira gaveta no celular.

## Limite honesto desta versão

A sala online usa PeerJS/WebRTC: o navegador do mestre hospeda a sala
e os jogadores conectam direto nele, sem conta e sem custo. Por isso a
tela do mestre precisa ficar aberta; se ele fechar, os jogadores ficam
“procurando o mestre” até ele voltar para a mesma sala. Algumas redes
muito fechadas podem impedir a conexão direta (não há servidor TURN
pago nesta versão); nesse caso, testar no mesmo Wi-Fi costuma resolver.
Anotações do mestre e tokens escondidos não são enviados aos jogadores.
O estado também persiste no navegador do mestre (localStorage).

## Decisões que seguem com Leandro

Nome definitivo da mesa, regra de dados padrão da casa dele, campos
finais da ficha do sistema próprio, personagens prontos da estreia e
primeira cena jogável.

## Atualização — voltar ao tabuleiro e som (20/12/2026)

- **← Voltar ao tabuleiro**: botão grande e sempre visível no topo do
  painel (ficha, dados, iniciativa, registro e mestre). Volta para a
  aba Cena e, no celular, fecha a gaveta do painel — sem perder o token
  selecionado, a parada montada nem o estado da sala. O **✕** ao lado
  fecha o painel no celular; no PC volta para a Cena. A tecla **Esc**
  também volta. O ☰ Painel reabre onde você estava.
- **Sistema de som local**: botão **🔇 Som** no topo e controles na aba
  Cena (ligar/desligar neste aparelho, volume, mudo, ambiente e efeitos
  separados). Nada toca sozinho ao abrir: cada pessoa liga no seu
  aparelho. O som é gerado no navegador (WebAudio), sem arquivos e sem
  internet.
  - Ambiente por mapa/cena: no Zeus, Baixa Luz (chuva e rua), Alta
    Cúpula (salão e máquinas) e Setor 7 (laboratório e tanques); no
    TPK, Masmorra (goteira e pedra), Taverna (lareira), Floresta morta
    (vento e corujas) e Castelo em ruínas (vento e brasas). O mestre
    pode fixar o clima na aba Cena; trocar de mapa troca o ambiente.
  - Efeitos: dados rolando e resultado (sucesso/falha/falha crítica),
    ping, dano, cura, uso de equipamento, iniciativa e próximo turno.
    Nas abas sincronizadas do mesmo aparelho o efeito também toca na
    outra tela — menos a rolagem secreta, que fica só na tela do mestre.
  - Volume, mudo e preferências ficam salvos neste aparelho.

## Atualização — voltar, grade, iniciativa visual e fundos (20/12/2026)

- **Voltar de verdade**: da ficha do personagem, o botão grande
  **← Voltar ao menu Cena / cenário** (dentro da própria ficha) e o
  **← Menu Cena** no topo do painel levam ao menu que altera cenário,
  mapa, grade e personagens prontos — no celular o painel **continua
  aberto mostrando esse menu** (antes ele fechava e parecia travado).
  O botão **Tabuleiro** (ou ✕) fecha o painel para ver só o mapa.
- **Grade visível**: linhas brancas grossas (3px) com contorno vermelho,
  porque a linha fina sumia quando o mapa encolhia no celular. O botão
  Grade fica marcado quando ligada e a caixa Grade da aba Cena acompanha.
- **Iniciativa visual**: número da ordem sobre cada token e barra de
  iniciativa no topo do tabuleiro. **Dourado pulsante = age agora**,
  **ciano = próximo**, **verde = já agiu**, cinza = aguarda. Passar o
  turno (botão na barra ou na aba Iniciativa) muda as cores na hora e
  sincroniza nas abas. A aba Iniciativa também mostra número e estado.
- **Fundos/backgrounds**: um fundo fica **ativo por vez** no tabuleiro,
  mas agora a sala **guarda vários fundos** na aba Cena (os 3 prontos +
  imagens próprias enviadas, comprimidas para caber). Trocar de fundo é
  um toque e não perde tokens, névoa nem desenhos. Cenas completas
  separadas (cada uma com seus tokens/névoa) são o próximo passo se
  Leandro quiser.

## Atualização — turnos do mestre e do jogador (20/12/2026)

- **Mestre indica a iniciativa ao sistema**: rola dos tokens ou adiciona
  nomes, edita valor e jogador dono em cada linha, sobe/desce na ordem,
  ordena por valor e marca quem age agora.
- **Combate com estado próprio**: iniciar, passar turno, voltar turno e
  encerrar. O sistema sabe quem age agora, quem é o próximo e quem já
  agiu; ao fechar o ciclo, a rodada avança sozinha. Cores nos tokens e
  na barra: dourado age agora, ciano próximo, verde já agiu.
- **Visão do jogador diferente da do mestre**: no painel lateral do
  jogador aparece o bloco do turno com “SUA VEZ” ou quem está agindo,
  o próximo da ordem, a escolha do próprio personagem e o botão
  **Passar meu turno**, habilitado só quando é a vez dele. Fora da vez,
  o botão fica desabilitado (“Aguardando minha vez”). O mestre sempre
  pode passar ou voltar o turno.
- Para o sistema reconhecer o jogador, ele entra com o nome do
  personagem, escolhe “Meu personagem” no painel, ou o mestre escreve o
  nome do jogador dono na linha da iniciativa.
- Passagens de turno sincronizam entre as abas, entram no registro da
  sala e nas anotações do mestre, e o som de turno continua tocando.

## Atualização — sala online entre aparelhos (20/12/2026)

- **Mestre hospeda, jogador entra pelo link/código**: PeerJS/WebRTC
  embutido no arquivo, sem cadastro e sem custo. Funciona abrindo a
  página hospedada ou o `index.html` local nos dois aparelhos, desde
  que haja internet para os navegadores se encontrarem.
- O mestre é a autoridade da sala: recebe as ações dos jogadores,
  guarda anotações e tokens escondidos só na tela dele e devolve o
  estado público atualizado para todos.
- Jogador que entra com estado velho salvo não sobrescreve a sala:
  primeiro recebe o estado atual do mestre.
- Status no topo mostra aguardando jogador, conectado ao mestre ou
  procurando o mestre, com reconexão automática do jogador.
- Código de sala novo tem 8 caracteres. Sala trancada recusa jogador
  online. Desmarcar **Sala online** volta ao modo local/abas.

## Atualização — token ao entrar, permissões e presença (20/12/2026)

- **Jogador entra, token aparece**: ao entrar com o nome do personagem,
  o token dele é colocado na mesa automaticamente e ligado ao jogador.
  Se já existir um token com aquele nome/dono (ex.: Glorya na cena
  inicial), ele **assume o existente, sem duplicar**. Nome de
  personagem pronto (Adão, Glorya, Moryah, Alice, Branko…) entra com
  retrato e ficha do pronto; nome novo entra com token e ficha em branco.
- **Permissões de verdade**: o **mestre move e edita qualquer peça**;
  o **jogador só move o token dele** (marcado 🎭) e só edita a ficha
  dele. NPC e token de outro jogador aparecem com 🔒 para o jogador:
  ele pode tocar para ver a ficha (somente leitura), mas não arrasta,
  não edita, não rola por eles e não remove. A trava vale também no
  mestre que hospeda a sala: movimento/ficha vindos de um jogador só
  são aceitos no token dele — mapa, névoa, grade, dados, iniciativa e
  tokens alheios não mudam por mensagem de jogador.
- O mestre pode entregar um token a um jogador no campo **Jogador dono**
  da ficha (ou na linha da iniciativa). O jogador também pode assumir
  um token livre que não seja NPC pelo seletor “Meu personagem”.
- **Rodapé de presença**: embaixo da mesa, quantas pessoas estão
  online e quem são, com papel (👑 mestre / 🎭 jogador) e “você”.
- **Notificação de entrada/saída**: aviso visual na tela e som discreto
  (se o som estiver ligado no aparelho) quando um novo membro entra
  ou sai. Reconexão automática rápida não gera aviso repetido.

## Correção — vários jogadores na mesa (20/12/2026)

- **Presença e token de todos os jogadores**: corrigido o bug em que, do
  segundo jogador em diante, o token não nascia na mesa e o rodapé travava
  em "mestre + 1 player". A causa era a identidade do jogador ficar salva
  no navegador e ser a mesma em todas as abas do mesmo aparelho — o novo
  jogador sobrescrevia o anterior na presença e assumia o token dele.
  Agora cada tela/aba tem identidade própria ao abrir: mestre + vários
  jogadores aparecem todos no rodapé, cada um com seu token na mesa,
  sincronizado para todas as telas.
- **Sem duplicar**: recarregar a página ou reconectar com o mesmo nome de
  personagem assume o token existente e não duplica a pessoa no rodapé.
  Sair remove da lista; voltar recoloca.
- **Heartbeat de presença**: jogador online avisa o mestre a cada poucos
  segundos e o mestre devolve a lista completa, então todas as telas
  convergem para quem está de fato na sala.

## Atualização — assets de cenário e imagem personalizada (20/12/2026)

- **Biblioteca de assets do mestre** (aba Cena): itens, objetos de
  cenário, perigos e marcadores no tema Zeus — porta blindada, caixa,
  tanque de imersão, terminal, barreira, mesa, maca, veículo, câmera
  Argus, gerador, kit médico, soro, arma, munição, chave, documento,
  HDs, mochila, ração, perigo, fogo, tóxico, alarme, objetivo e
  marcador, com filtro por categoria.
- Arraste o asset da biblioteca para o mapa ou toque para colocar no
  centro. Na mesa, o mestre arrasta para mover e usa os controles da
  aba Cena para **redimensionar, girar, esconder dos jogadores, trazer
  para frente/enviar para trás, duplicar e remover**. Assets ficam na
  camada de cenário, **abaixo dos tokens**, sincronizam para todos e
  **jogador não move asset do mestre** (nem por mensagem forjada: o
  mestre hospedeiro ignora assets vindos de jogador).
- **Imagem personalizada do jogador**: na ficha do próprio personagem,
  **📷 Escolher imagem** pega foto/imagem do aparelho, recorta o centro
  em círculo, comprime para no máximo 256×256 (arquivo original até
  15 MB) e sincroniza para toda a mesa. O jogador só troca a imagem do
  token dele; o mestre pode trocar/remover a de qualquer token.
  Remover volta ao retrato pronto, quando houver.

## Atualização — assets ilustrados (20/12/2026)

- Os ícones da biblioteca foram trocados por **arte ilustrada vista de
  cima** no vermelho/preto do Zeus, nos 27 assets (cenário, itens e
  perigos/marcadores), embutida no próprio `index.html` — continua
  funcionando local, sem pasta de imagens, e legível no celular.
- Nada mudou no uso: arrastar da biblioteca ou tocar para colocar no
  centro, mover na mesa, redimensionar, girar, esconder dos jogadores,
  trazer para frente/enviar para trás, duplicar e remover, sempre na
  camada **abaixo dos tokens** e só o mestre move. Assets já colocados
  em salas salvas ganham a arte nova automaticamente.

## Consistência e segurança (20/12/2026)

Auditoria aplicada sem mudar o jeito de jogar:

- Sala trancada não envia a cena para quem ainda não foi aceito; quem já
  estava dentro não é expulso ao trancar.
- Identidade do jogador fica amarrada à conexão no primeiro hello:
  mensagem forjada em nome de outro jogador é ignorada, e escrita na sala
  só depois do hello aceito.
- Rolagem secreta do mestre não entra mais no registro público.
- Dado de jogador, com o mestre online, quem rola é o mestre hospedeiro.
- Estado importado/salvo/antigo é conferido e limitado antes de entrar
  (tamanhos, listas, imagens, campos), com migração das salas antigas.
- Turno público remapeado quando há token escondido na iniciativa;
  anotações do mestre, tokens/assets escondidos e ids de conexão não
  são enviados aos jogadores.
- Limites honestos: sem conta/senha, quem tem o código/link pode tentar
  entrar com qualquer nome (inclusive de outro personagem) se o mestre
  estiver offline ou a sala destrancada — tranque a sala com a mesa
  completa. Fichas de tokens visíveis são legíveis pelos jogadores
  (somente leitura), então segredo vai nas anotações do mestre.

## Criação Storyteller e rolagem flutuante (20/12/2026)

- Personagem novo de jogador nasce em **criação guiada**, com a
  pontuação básica definida e contadores na ficha: **atributos 7/5/3**
  por prioridade Físicos/Sociais/Mentais, **habilidades 13/9/5** por
  Ação/Social/Técnica e **virtudes 7** (Consciência, Autocontrole e
  Coragem). Atributos e virtudes começam em 1; na criação, atributo e
  virtude vão até 5 e habilidade até 3.
- O botão **+** trava no limite de cada grupo. **Finalizar criação** só
  libera com todos os pontos distribuídos exatamente; depois disso os
  pontos ficam travados para o jogador. Vontade máxima inicial é a
  Coragem e a vitalidade máxima inicial é 7.
- O mestre pode **reabrir a criação**, **reiniciar os pontos**,
  conceder **pontos extras** de atributos/habilidades/virtudes ou
  liberar **edição livre** de uma ficha. Jogador não consegue se liberar
  nem injetar pontos por mensagem forjada: o mestre hospedeiro confere
  orçamento, tetos e estado da criação antes de aceitar a ficha.
- Fichas prontas/antigas entram como já finalizadas, sem perder pontos.
- **Rolagem pública**: resultado aparece para toda a mesa no registro,
  nos dados e como flutuante sobre o token — por exemplo **6S** para
  seis sucessos, **FALHA** ou **💀 FALHA CRÍTICA**. A rolagem secreta
  continua só para o mestre: sem flutuante público e sem registro
  público.

## Indicações de combate e morte (20/12/2026)

- **Seta de ataque**: na barra lateral, toque **⚔️ Atacar**, depois no
  atacante e no alvo. Uma seta vermelha animada, com pulso no alvo,
  mostra para toda a mesa quem ataca quem. O jogador só marca ataque do
  token dele; o mestre marca ataque de qualquer peça. O ataque entra no
  registro público e nas anotações do mestre.
- As setas ficam durante a rodada e **limpam sozinhas ao fim dela**,
  quando a ordem volta ao primeiro. O mestre também pode limpar na hora
  pelo botão **🏹 Setas** da barra lateral ou na aba Iniciativa.
  Seta limpa não volta por estado velho de um jogador.
- **Vitalidade zerada**: o token fica ofuscado em cinza, com **💀**
  grande sobre o retrato e nome ainda legível. Curar acima de zero
  restaura o token automaticamente, sincronizado para todos.

## Convite blindado e popups Zeus (20/12/2026)

- **Convite somente jogador**: o botão **Copiar convite** gera link
  `#convite/CODIGO`. Quem abre vê o selo **🎭 CONVITE DE JOGADOR**, o
  código travado e só o botão **Entrar como jogador** — sem seletor de
  papel, sem criar sala e sem opção de mestre. Links antigos
  `#sala/CODIGO` continuam funcionando, mas também entram só como
  jogador. Criar sala como mestre continua só pela tela inicial, sem
  convite.
- **Blindagem no hospedeiro**: o convite carrega papel jogador na
  conexão, e o mestre que hospeda recusa e fecha conexão que tente se
  apresentar como mestre pelo convite (sem enviar a cena, sem criar
  token e sem entrar na presença). Depois de aceito como jogador,
  mensagem reivindicando mestre também é ignorada.
- **Popups personalizados**: todos os avisos da mesa usam modal próprio
  no vermelho/preto do Terminal da Cúpula, substituindo
  `alert`/`confirm`/`prompt` do navegador — entrada recusada, sala
  trancada, imagem inválida, criação incompleta, editar registro do
  mestre e copiar o convite quando a área de transferência falha.
  Funciona no celular, com fila de avisos, foco, Enter/Esc e toque fora.

## Conta Zeus / Firebase ativo (20/12/2026)

- Projeto Firebase do Leandro **`zeus-mesa-virtual`** ligado em
  `ZEUS_FIREBASE_CONFIG` (no `index.html`; configuração é identificador
  público, não é senha). Conta continua **opcional para jogar**: sem
  login, a mesa funciona como antes — local/abas e PeerJS com o mestre
  hospedando.
- Testado de verdade em 20/12/2026 com conta descartável (apagada depois):
  cadastro, login, perfil privado, salvar/carregar sala pública e
  documento privado do mestre, e acesso negado sem login a perfil, sala
  e privado. Authentication e-mail/senha, Firestore e regras estavam
  ativos/publicados no console.
- Tela **Conta Zeus** na entrada (vermelho/preto): cadastro com
  **e-mail (ID único) + senha + data de nascimento**, idade mínima 13,
  sem CPF; entrar, esqueci minha senha e sair. Data de nascimento fica
  no perfil privado (`users/{uid}`), só a própria conta lê, nunca
  aparece na mesa. Sessão salva no aparelho.
- Aba Cena → **Salvar sala na conta / Carregar da conta** (só mestre,
  logado): documento público `rooms/{codigo}` separado do privado
  `rooms/{codigo}/private/gm` (anotações e escondidos). Ao vivo
  continua PeerJS neste passo.
- Guia para o Leandro criar o projeto e as regras prontas:
  `../firebase-conceito/GUIA-CRIAR-PROJETO-FIREBASE.md` e
  `../firebase-conceito/firestore.rules`.

## Correção de cálculos TPK (22/12/2026)

- CD do Caminho do Ladino (Assassino/Espião) usa INT, conforme a V3.1.
- Acuidade exige o talento: com arma leve, ataque corpo a corpo usa DES; dano segue FOR.
- Campo próprio de Técnicas de Classe para Bárbaro, Guerreiro e Ladino, com orçamento por nível na criação guiada.

## Dado virtual rolando na tela (22/12/2026)

- Ao rolar, o dado cai e gira em 3D sobre o tabuleiro e pousa no valor
  real da rolagem, com legenda de quem rolou e o resultado. Painel,
  flutuante do token e som de sucesso/falha revelam ao pousar.
- Forma por tipo de dado: d20 no TPK (teste e ataque; dano com o dado da
  arma), d10 na parada do Zeus, e o dado da expressão na sala própria
  (d4/d6/d8/d10/d12/d20; outros viram círculo). Tema por sistema:
  Zeus vermelho/preto, TPK pergaminho/dourado, sala própria azulado.
- Rolagem pública anima em todas as telas com o mesmo valor final
  (mestre hospedeiro rola e transmite o resultado). Rolagem secreta
  anima só na tela do mestre, com cadeado na legenda, e não é enviada
  aos jogadores.
- Rolar iniciativa dos tokens também anima os dados, na tela do mestre
  e dos jogadores (tokens escondidos não entram na animação pública).
- Nenhum cálculo mudou: a animação é só apresentação do valor já rolado.
  Paradas grandes mostram até 20 dados na tela (+N); o painel e o
  registro continuam com todos os valores.

## Target: rolagem contra rolagem (22/12/2026)

- A ferramenta ⚔️ Atacar agora **trava o alvo**: seta + mira no token e
  caixa "Target" na aba Dados. Jogador só trava a partir do próprio
  token; mestre, de qualquer peça; alvo escondido não é oferecido ao
  jogador. Tocar em outro alvo antes de rolar troca a trava.
- **Não é acerto automático contra número parado**: o atacante rola
  (d20 + Aptidão no TPK, parada de d10 no Zeus, expressão na sala
  própria) **sem veredito**, e o defensor responde na tela dele com a
  chamada "Rolar defesa" sobre o tabuleiro. NPC: o mestre rola a
  defesa. Defensor ausente/desconectado: o mestre rola por ele ou
  cancela — a mesa nunca fica travada esperando.
- TPK: defesa é Reflexos (ou Fortitude/Vontade), com bloquear/esquivar
  de escudo (leve +1/−1, pesado +2/−2) e extra situacional −2..+2.
  Empate é do defensor. 20 natural no ataque acerta direto (crítico);
  20 natural na defesa evita e oferece **revide** (nova disputa
  invertida, sem gerar outro revide); 20×20 compara os totais; 1
  natural no ataque é falha crítica. Passou: dano da arma − RD da
  ficha do alvo, conta aberta, HP antes → depois.
- Zeus: parada de ataque × parada de defesa (esquivar/bloquear/aparar/
  mental); sucessos da defesa cancelam os do ataque e os que sobram
  viram dano proposto na Vitalidade. Sala própria: total × total,
  margem vira dano proposto no primeiro recurso da ficha.
- **Dano só entra ao confirmar** (padrão), com valor ajustável e
  cancelar sem tocar na ficha. O mestre pode trocar o modo para
  **aplicar direto** após a disputa ou **só seta** (manual, como
  antes), cancelar a disputa a qualquer tempo e **desfazer o último
  dano**. Depois de aplicar, barra cai, flutuante sobre o alvo,
  registro completo e o alvo segue travado para o segundo ataque
  (que pede nova defesa).
- Fila: uma disputa por defensor; o segundo ataque contra o mesmo
  alvo só rola quando a disputa anterior fecha. Rolagem secreta do
  mestre continua secreta: disputa secreta/escondida não é enviada
  aos jogadores.
- O mestre hospedeiro valida dono, fase e fila de cada pedido;
  trava, ataque, defesa ou dano forjados no cliente são recusados.
- Ponto de restauração anterior a este recurso:
  `ponto-restauracao-2026-12-22-1816-antes-target/` (versão do dado
  3D com física). Backup imediato em `backup-target-rolagem-contra/`.

## Sistema de sons (22/12/2026)

- Nova aba **Sons**, só do mestre: ambientes em loop com troca suave
  (fade), efeitos disparados para a tela de todos e **Parar todos**.
- Ambientes: os 7 das cenas (Baixa Luz, Alta Cúpula, Setor 7,
  Masmorra, Taverna, Floresta morta, Castelo em ruínas) + **Chuva** e
  **Vento**, além de automático pelo mapa e sem ambiente. O ambiente
  vive no estado da sala: quem entra atrasado já ouve o clima atual.
- Efeitos: Espada, Arco, Tiro, Impacto, Magia, Trovão, Porta, Sino,
  Rugido, Passos, Vidro, Alarme, Drone, Explosão, Cura e Armadilha.
  Só o mestre dispara; jogador não manda som para a tela dos outros.
- Volume do mestre é o **teto da mesa**, separado para ambiente e
  efeitos. Cada jogador liga, ajusta e muta no próprio aparelho
  (Cena → Som da mesa) e pode desligar ambiente ou efeitos só para
  ele. Volume final = teto do mestre × volume do jogador.
- Biblioteca leve gerada localmente (sem YouTube e sem biblioteca de
  terceiros): 9 ambientes de 16s em loop + 16 efeitos, MP3 mono
  embutido no próprio `index.html` (~770 KB de áudio), porque a
  publicação só aceita arquivos de texto — assim funciona nos dois
  endereços e no zip, sem pasta externa. Sons automáticos (dado,
  sucesso/falha, dano, turno) continuam como estavam; se um arquivo
  não decodificar, o ambiente sintetizado antigo entra de reserva.
- Upload de sons próprios do mestre fica para a fase 2, como aprovado.
  Backup anterior em `backup-sons/`; gerador e teste em `sons/`
  (`gerar-sons.py`, `teste-sons.js`, 30/30).
