# Rising Lands — motor reimplementado (macOS e Windows)

[English version](README.en.md)

> **Beta 14 — teste público.** A décima quarta beta saiu para macOS e Windows: baixe em **[Releases → v0.1.0-beta.14](https://github.com/marciobarbato/rising-lands-public/releases/tag/v0.1.0-beta.14)**, jogue e conte o que encontrou. Correções: **o mouse sobre uma mina não para mais o jogo na missão 20**, e **a IA termina as obras antes de ocupá-las**. Desde a beta 13: **o helicóptero sempre sai do heliporto** depois do conserto. Desde a beta 12: **um Armazém inimigo inacabado** na tela não para mais o jogo ("AffGame"), nem armar a Nova perto da borda do mapa. Desde a beta 11: **instalar uma mina terrestre** com o Bombardeiro não para mais o jogo. Desde a beta 10: **roubar tecnologia** com o arqueiro vale em qualquer ramo em que o inimigo esteja à frente, e o jogo avisa quando não há nada para roubar (mudança de regra em relação ao original). Desde a beta 9: a tecla **E** agora manda as unidades selecionadas comer, e o jogo não para mais com "AffInfoSelection … unit health outside captured" depois do conserto no heliporto. Desde a beta 8: um saco de recursos sem lugar no mapa não para mais o jogo. Desde a beta 7: uma unidade da IA não fica mais em dois grupos ao mesmo tempo. Desde a beta 5: **redistribuir descobertas** no briefing (−/+ nos pilares de pesquisa) e o clique no claque de cinema de uma descoberta volta a abrir a animação. Desde a beta 4: **ROLAR COM WASD**. Como ajudar: [chamada de testes](https://github.com/marciobarbato/rising-lands-public/issues/10).

Este repositório contém uma reimplementação do motor do jogo **Rising Lands** (1997, Microïds) em Rust e aplicativos nativos que rodam o jogo sobre esse motor: o do macOS e o do Windows, hoje na **beta 14** (teste público). A lógica foi portada rotina por rotina do executável original e comparada com ele.

**O jogo não vem junto.** Para jogar, você precisa da imagem do **CD original brasileiro** do Rising Lands. Na primeira execução, o aplicativo lê todos os dados do jogo desse CD: gráficos, paleta, sons, música, textos, fases e filmes. Nenhum dado do jogo é distribuído aqui, nem dentro do aplicativo.

## Baixar e jogar (macOS)

1. Baixe o `.dmg` da versão mais recente em **[Releases](https://github.com/marciobarbato/rising-lands-public/releases)**. A versão atual é a **beta 14** (`v0.1.0-beta.14`, teste público). O aplicativo é assinado com Developer ID e notarizado pela Apple.
2. Abra o `.dmg` e arraste o **Rising Lands** para **Aplicativos**.
3. Consiga a imagem do CD (veja "Onde conseguir o CD").
4. Abra o aplicativo. Na janela **"Rising Lands — importar o CD original"**, clique em **Escolher o CD…** e selecione o arquivo **RISING_LANDS_BR_.BIN**. Também servem o .CUE, um .ISO ou a pasta com os arquivos do CD, mas a música só vem do .BIN.
5. Os arquivos são conferidos e copiados para a pasta de Suporte de Aplicativos uma única vez (cerca de 630 MB). Depois disso, o jogo abre direto no menu original. Para importar de novo: **Jogo → Importar o CD novamente…**.

Requisitos para jogar: Mac com **Apple Silicon** e **macOS 13** ou mais recente.

## Windows (beta)

O cliente Windows fica no diretório [`windows/`](windows/README.md) e está na **beta 14**, com as mesmas funções do macOS. **O teste num PC com Windows de verdade fica com a comunidade** ([#10](https://github.com/marciobarbato/rising-lands-public/issues/10)): o autor não vai testar no Windows.

1. Baixe o `RisingLands-windows-x86_64.exe` da versão mais recente (hoje a beta 14, `v0.1.0-beta.14`, a mesma release do macOS) em **[Releases](https://github.com/marciobarbato/rising-lands-public/releases)**. Desde a pré-alfa 4 o cliente é só x86-64: um PC com processador ARM pode rodar esse `.exe` pela emulação do próprio Windows, sem suporte (as pré-alfas 1 a 3 também traziam um `.exe` ARM64). Confira o SHA-256 publicado nas notas da release. O `.exe` foi compilado pelo próprio GitHub Actions a partir deste código (workflow `windows-client`).
2. **Aviso do SmartScreen:** o `.exe` **não é assinado**, então o Windows mostra "O Windows protegeu o computador". Clique em **Mais informações** e depois em **Executar assim mesmo**. Não há plano de assinar o executável; se preferir, compile você mesmo (veja abaixo).
3. Na primeira execução, uma janela pede o CD: escolha o **RISING_LANDS_BR_.BIN** (ou o .CUE, ou um .ISO). Os arquivos são conferidos por SHA-256 e copiados para `%LOCALAPPDATA%\RisingLands-ptbr\Dados`. Depois o jogo abre no menu original, com o ícone original do jogo (a abóbora, lido do `RISING.EXE` importado: nenhum byte do jogo vem no download). **Quem vem das pré-alfas 1 a 3:** o CD importado antes não tem os sons nem a música; use **Jogo → Importar o CD novamente…** (o jogo avisa uma vez).

Requisitos: Windows 10 ou 11 de 64 bits, x86-64 (as pré-alfas 1 a 3 também tinham um build ARM64). É um único `.exe`, sem instalador e sem DLLs extras.

O que já funciona:
- importação do CD (.BIN/.CUE, .ISO ou a pasta do CD);
- os menus originais: "Um jogador", "Novo jogo", briefing e objetivos, pausa (continuar, objetivos, abandonar, reiniciar), tela de resultado e próxima fase, créditos e "Sair";
- **saves**: as listas originais de salvar e carregar e o menu da janela (**F5** salva rápido, **F9** carrega rápido), com o autosave do início da fase. O formato é o mesmo do macOS: a pasta `Partidas` serve nos dois. Os saves entram a partir da pré-alfa 2;
- a **tela de Opções** no estilo original, nos menus principal e de pausa: dificuldade, velocidade, **Atalhos modernos** (os atalhos de tecla e a fila de ordens com Shift+clique) e **Caminhos melhores**, guardadas entre uma partida e outra, com os mesmos padrões do macOS (atalhos modernos ligados, caminhos melhores desligados; os atalhos modernos e os caminhos melhores valem a partir da pré-alfa 3);
- os **atalhos modernos** do macOS: o mesmo número duas vezes centraliza o grupo, **Home** vai ao último alerta, **.** e **,** escolhem o próximo trabalhador ou militar ocioso e **H** seleciona o santuário (a partir da pré-alfa 3);
- a **janela de configurar teclas** (item "Configurar teclas" das Opções ou menu **Jogo → Configurar teclas…**), com as mesmas regras do macOS: o jogo continua recebendo só as 24 teclas do original (a partir da pré-alfa 3);
- a campanha, com mouse e teclado iguais aos do macOS, rolagem pela borda, tela cheia (**F11**), pausa (**P**) e velocidades (**+** e **−**: 0,5x, 1x, 2x e 4x).
- Paridade com o macOS: com a mesma entrada, o driver do Windows e o do macOS produzem os mesmos quadros, tick a tick, e o mesmo passeio pelos menus e os mesmos arquivos de save.

Novidades da pré-alfa 4 (a beta 1 é o mesmo `.exe`):
- **áudio**: efeitos sonoros e o menu **Áudio** (silenciar e volume de efeitos e música), a **música do CD** (lida da imagem .BIN/.CUE do próprio jogador), as figuras de evento (FLC) durante o jogo e os **filmes** originais ([#4](https://github.com/marciobarbato/rising-lands-public/issues/4));
- o menu da janela agora se chama **Jogo**, como no macOS (pausa, velocidade, dificuldade, Opções…, Atalhos modernos, Caminhos melhores e os saves), com **Gerenciar partidas salvas…** (renomear e apagar para a Lixeira), o **salvamento automático** a cada 5, 10 ou 15 minutos de jogo, **Importar o CD novamente…** e **Criar atalho na Área de Trabalho**;
- o **ícone original** do jogo na janela, na barra de tarefas e num atalho no menu Iniciar (criado uma vez; o jogo também pergunta uma vez se quer um atalho na Área de Trabalho);
- uma partida salva pela lista da pausa volta jogando ao ser carregada, como no original;
- as **bandeirinhas da fila de ordens** (Shift+clique) desenhadas sobre o mapa, como no macOS;
- imagem nítida em telas com escala (DPI por monitor);
- só x86-64: sem build ARM64.

Novidades da beta 2: o volume que o jogo ajusta a cada quadro (o som de um veículo em movimento acompanha a câmera, como no original) e o som dos filmes seguindo o volume e o silenciar da música do menu **Áudio**.

Novidades da beta 3: fora da área do mapa (a barra de baixo com os ícones de construção, ou a borda da tela) aparece a seta do sistema, como no original, em vez de o cursor sumir; e o ícone de nível dos soldados não pisca mais em campanhas começadas antes de 11/11. Vale também para o macOS.

Novidade da beta 4: a opção **ROLAR COM WASD** na tela de Opções (desligada por padrão): W, A, S e D rolam o mapa como as setas. Vale também para o macOS.

Novidades da beta 5: a opção **REDISTRIBUIR DESCOBERTAS** (−/+ nos pilares de pesquisa do briefing; veja "Controles") e o clique no claque de cinema de uma descoberta, que agora abre a animação como no original. Vale também para o macOS.

Correção da beta 6: o jogo não para mais com "iagWarAffecteEnnemy invalid group list" quando a IA manda as unidades de um grupo contra quem a atacou (relato de jogador: arqueiros atacando unidades dos verdes). O original percorre a lista do grupo até cobrir a vida do alvo, mesmo quando a lista dá a volta; o port parava na primeira volta. Na mesma revisão, outras três rotinas da IA que percorrem listas de grupo (`iagWarAffecteEnnemy` pelo caminho da cidade, `iagUnitDeleteAllGroups` e `iagUnitReturnGroupToPool`) também deixaram de parar antes do original: uma lista que dá a volta só para o jogo onde o próprio original travaria. Vale também para o macOS.

Correções da beta 14 (relatos de um jogador na missão 20): o mapa dessa missão tem 21 minas e o jogo só guarda 20; passar o mouse sobre a que sobrou parava o jogo ("MineGetCapacite invalid index"), e agora ela aparece com 0 de pedra. E a IA não ocupa mais uma obra inacabada quando o construtor dela foge: chama outro construtor, termina e só depois manda o colono. Isso muda uma regra do jogo original, de propósito. A exceção é o primeiro Santuário de um clã. Vale também para o macOS.

Correção da beta 13 (relato de um jogador na missão 19): depois do conserto, o helicóptero muitas vezes não saía mais do heliporto. É um defeito do jogo original: o conserto costuma passar um pouco da vida máxima, e o helicóptero só levanta voo com a vida exatamente no máximo. Agora a vida volta ao máximo no fim do conserto. Um helicóptero já preso num save também sai. Vale também para o macOS.

Correção da beta 12 (relato de um jogador na missão 19): ao atacar o construtor de um Armazém inimigo, o jogo parava com "AffGame at 0x00407dd3". Quando o construtor morre, um colono inimigo pode entrar na obra, e o motor não aceitava um Armazém inacabado com dono. Outras três falhas, achadas por um bot que experimenta todas as ações do jogo, também foram corrigidas: armar a Nova perto da borda direita ou de baixo do mapa, os "caminhos melhores" com um destino fora do mapa e uma divisão por zero nas regras da IA. Vale também para o macOS.

Correção da beta 11 (relato de um jogador na missão 18): ao instalar uma mina terrestre com o Bombardeiro, o jogo parava com "AffVegetTerrain object code 70 outside validated catalog". A ordem já funcionava, mas faltava desenhar a mina. Agora ela aparece como no original, só para quem a instalou. Vale também para o macOS.

Mudança da beta 10 (relato do jogador da beta 9): roubar tecnologia com o arqueiro muitas vezes não dava em nada, sem aviso. Era assim no original, que só compara o ramo que o inimigo está pesquisando naquele momento. Agora vale qualquer ramo em que o inimigo esteja à frente, com preferência pelo que você está pesquisando, e o jogo avisa quando não há nada para roubar. É uma mudança de regra proposital. Vale também para o macOS.

Correções da beta 9 (relatos de um jogador que está na missão 12 no Windows): a tecla **E** não fazia nada, porque o aplicativo não a entregava ao motor; agora ela manda as unidades selecionadas comer, como no original, e aparece em **Configurar teclas…**. E o jogo parava com "AffInfoSelection … unit health outside captured 0..100 / max 100": no original, o conserto no heliporto deixa a unidade com um pouco mais que a vida máxima, e o desenho da barra de vida não aceitava isso. Vale também para o macOS.

Correção da beta 8: a beta 7 parava com "SacDepot repeated-cell retry continuation" (relato de jogador, ao destruir cavernas). Quando um saco de recursos não cabe mais numa casa, o jogo procura uma casa livre ao redor; se a área toda e o canto do mapa já estão cheios, o original repete a busca para sempre e trava. Agora esse saco é descartado e o jogo segue. O mesmo vale para um recurso carregado por uma unidade que morre e não acha onde cair. Vale também para o macOS.

Correção da beta 7: a beta 6 ainda parava com "iagWarAffecteEnnemy cyclic group list without progress" quando arqueiros atacavam unidades da IA (relato de jogador). A causa vem do próprio original: um colono da IA que entra numa construção pode sair antes de a IA tê-lo mudado de grupo, e fica ligado a dois grupos ao mesmo tempo; as duas listas se juntam e dão voltas sem fim. Agora a unidade sai do grupo antigo antes de entrar no novo, e uma lista que ainda dê voltas sem progresso só encerra aquela passada, em vez de parar o jogo (o original travaria). Na mesma revisão: um grupo da IA não recebe mais unidades de outro jogador (um número de grupo apagado podia ser reaproveitado por outro jogador), e um número de grupo inválido vindo das regras da IA (`RISING.RUL`) vale como "nenhum grupo". Vale também para o macOS.

Importante: a paridade foi verificada no macOS, compilando o driver do Windows contra o mesmo motor. No Windows de verdade, o CI testa a compilação, os testes unitários e o próprio `.exe` sem dados do jogo (autoteste do motor, as recusas da importação, a primeira execução com o diálogo do CD, o desenho das bandeirinhas, o DPI e o áudio). **Um jogador está jogando a campanha no Windows e já chegou à missão 12**; os relatos dele geraram as correções da beta 9. Quem tiver Windows e o CD pode ajudar muito: conte na [#10](https://github.com/marciobarbato/rising-lands-public/issues/10) o que funcionou e o que não funcionou, ou abra uma issue pelo modelo **Problema no jogo** e diga que é o Windows.

## Onde conseguir o CD

A imagem do CD original brasileiro pode ser encontrada no **Internet Archive**. Baixe os arquivos **RISING_LANDS_BR_.BIN** e **RISING_LANDS_BR_.CUE**.

## Estado atual

- A campanha roda nas 25 fases. Um bot automático jogou todas elas, cada partida com até 72.000 quadros, sem nenhuma parada do motor. As missões 1 a 6 também foram jogadas à mão, até o fim, sem problemas.
- Ninguém terminou a campanha inteira ainda. É aí que os testes de vocês ajudam.
- Se o jogo chegar a um trecho ainda não portado, ele não trava em silêncio: mostra um **painel de parada** com o endereço da rotina do original. Esse texto é o que mais ajuda num relato.
- macOS: beta 14 (`v0.1.0-beta.14`; a beta 1 era o mesmo app da alfa 3), com a correção da parada da mina na missão 20 (MineGetCapacite), a IA que termina as obras antes de ocupá-las, a correção do helicóptero preso no heliporto, a correção da parada do Armazém inacabado (AffGame), a da mina terrestre (AffVegetTerrain), o roubo de tecnologia em qualquer ramo, a tecla E (alimentar), a correção da parada da barra de vida (AffInfoSelection), a correção da parada SacDepot (saco sem lugar), a correção das paradas da IA em listas de grupo (unidade em dois grupos), redistribuir descobertas, a animação das descobertas, rolar com WASD, a seta do sistema sobre a barra do HUD, o volume a cada quadro, com a **tela de Opções**, os atalhos modernos e a fila de ordens com Shift+clique, os **caminhos melhores**, o menu **Áudio** e sons que antes não tocavam, o **gerenciador de partidas salvas** e o **salvamento automático** (veja "Controles").
- Windows: beta 14 (`v0.1.0-beta.14`), só x86-64; a correção da parada da mina na missão 20 (MineGetCapacite); a IA que termina as obras antes de ocupá-las; a correção do helicóptero preso no heliporto; a correção da parada do Armazém inacabado (AffGame); a da mina terrestre (AffVegetTerrain); o roubo de tecnologia em qualquer ramo; a tecla E (alimentar); a correção da parada da barra de vida (AffInfoSelection); a correção da parada SacDepot (saco sem lugar); a correção das paradas da IA em listas de grupo (unidade em dois grupos); redistribuir descobertas; a animação das descobertas; rolar com WASD; a seta do sistema sobre a barra do HUD; o volume a cada quadro e o som dos filmes no volume da música; jogo, menus, saves, tela de Opções, atalhos modernos, configurar teclas, caminhos melhores, áudio, música do CD, figuras de evento, filmes, o menu Jogo, o gerenciador de partidas salvas e o salvamento automático (veja "Windows (beta)").
- Só a versão brasileira do jogo, em português, é suportada.

## Controles

- **Velocidade:** menu **Jogo → Velocidade**, com 0,5x, 1x, 2x e 4x (15, 30, 60 e 120 quadros por segundo). A velocidade normal (1x) é 30 quadros por segundo. Atalhos: **⌘]** mais rápido, **⌘[** mais devagar, **⌘P** pausa e continua.
- **Partidas salvas** (desde a alfa 3): **Jogo → Gerenciar partidas salvas…** lista as partidas com nome, fase e data, para **renomear** (o nome aparece nas listas do jogo) ou **apagar** (vai para a Lixeira). Com a janela aberta o jogo fica pausado. **Jogo → Salvamento automático** (desligado por padrão): a cada 5, 10 ou 15 minutos de jogo, num slot próprio que nunca ocupa as suas posições; ele aparece em **Jogo → Carregar partida**.
- **Som:** menu **Áudio**, com silenciar e volume (100%, 75%, 50%, 25%) dos efeitos e da música, guardados e valendo na hora (desde a alfa 3).
- **Tela cheia:** menu **Janela → Tela cheia** (**⌃⌘F**). Em tela cheia aparece só o jogo, sobre fundo preto.
- **Andar pelo mapa:** encoste o mouse na borda. Em tela cheia, basta levar o mouse até a borda da tela. Em janela, o mapa rola enquanto o mouse estiver dentro da janela, junto à borda. As setas do teclado também rolam o mapa. Com **ROLAR COM WASD** ligado na tela de Opções (desde a beta 4; desligado por padrão), **W**, **A**, **S** e **D** rolam como as setas, a menos que você tenha dado a essas teclas outra função em **Configurar teclas…**. No Mac vale a posição das teclas (num teclado AZERTY, Z/Q/S/D).
- **Teclado:** Enter, Esc, Espaço, setas, Delete, X, **E** (as unidades selecionadas vão comer; desde a beta 9), Tab (minimapa) e os números 0–9, como no original. As teclas podem ser trocadas em **Jogo → Configurar teclas…**. A tecla F11 do original (trocar para 640x480) não é usada.
- **Atalhos modernos** (no estilo de Age of Empires II; desde a alfa 3). Cada atalho vira uma entrada que o original já aceita (tecla ou clique), pelo mesmo caminho do jogador; nada mexe no estado do jogo por fora.
  - **N duas vezes** (grupos 1–9): seleciona o grupo e centraliza nele (o Shift+N do original). Ctrl+N, N e Shift+N continuam como no original.
  - **Home:** último alerta (o X do original).
  - **.** (ponto): próximo trabalhador ocioso. **,** (vírgula): próximo militar ocioso.
  - **H:** seleciona o Santuário.
  - **Shift+clique** no chão com unidades selecionadas: enfileira um ponto de passagem. As unidades andam pelos pontos em ordem, e uma ordem comum substitui a fila. Os pontos aparecem como bandeirinhas ligadas por uma linha tracejada. No original, esse clique não faz nada; a fila é uma regra opcional do motor que segue a opção **Atalhos modernos**. Mudar a opção vale para os jogos começados depois; o jogo em andamento e as fases seguintes mantêm as regras com que ele começou, e um save guarda as suas.
  - Vêm ligados. Para desligar, desmarque **Jogo → Atalhos modernos**. As teclas podem ser trocadas em **Jogo → Configurar teclas…**. Os atalhos de tecla não funcionam nos menus, no briefing nem com o jogo pausado.
- **Caminhos melhores** (opcional, desligado por padrão; desde a alfa 3): menu **Jogo → Caminhos melhores**. As unidades planejam o caminho inteiro antes de andar, um grupo espalha os destinos em vez de brigar por uma célula, e uma unidade bloqueada espera e recalcula em vez de desistir. Combate, IA e velocidades não mudam. Vale a partir do início da próxima fase; um save guarda as regras da partida. Detalhes em [docs/MODERN_PATHS.md](docs/MODERN_PATHS.md).
- **Redistribuir descobertas** (desde a beta 5; opção **REDISTRIBUIR DESCOBERTAS** na tela de Opções, ligada por padrão): no briefing de cada missão, cada pilar de pesquisa ganha um **−** embaixo e um **+** em cima. O − devolve a última descoberta do pilar como ponto livre; o + gasta um ponto livre na próxima descoberta daquele pilar, na ordem do jogo. O − não tira as descobertas que a missão dá de graça, o + não passa do que a missão libera (o Religioso só abre na missão 7) e o total não muda. Pontos livres que sobrarem voltam aos pilares de onde saíram quando a missão começa. O resultado é sempre uma divisão que o original também alcança pesquisando outros ramos, então os saves continuam iguais.
- **Tela de Opções** (desde a alfa 3): o item **OPÇÕES**, no chão de madeira dos menus principal e de pausa, ou o menu **Jogo → Opções…** (**⌘O**), abre uma tela no visual do jogo com atalhos modernos, caminhos melhores, dificuldade, velocidade, rolar com WASD, redistribuir descobertas e configurar teclas. Durante a partida, o **⌘O** primeiro pausa o jogo, como o Esc, e abre a tela por cima do menu de pausa. **Esc** ou **Voltar** fecha a tela. São as mesmas opções dos menus do aplicativo. O jogo original não tem essa tela; ela é desenhada só com o material do seu CD.

## Problemas

Abra uma *issue* neste repositório com o modelo **Problema no jogo**. Ajuda muito informar:
- a versão do macOS e o modelo do Mac;
- a fase e o que você estava fazendo;
- o texto inteiro do painel de parada, se ele apareceu.

Prints e vídeos da tela são bem-vindos. Não anexe saves nem arquivos do jogo: eles podem conter dados do jogo original.

## Como foi feito

A engenharia reversa foi feita com o **Ghidra**, junto com um emulador x86 que roda as rotinas originais lado a lado com o port. Boa parte do port foi feita com a ajuda do **Claude** (a IA da Anthropic): ler a desmontagem, escrever o código em Rust e montar testes diferenciais que comparam cada rotina portada com o executável original. Os comentários do código citam os nomes e endereços das rotinas originais.

## Compilar a partir do código

Requisitos: Mac com Apple Silicon e macOS 13+, **Xcode Command Line Tools** (`xcode-select --install`) e **Rust** estável (https://rustup.rs).

```bash
./build-macos.sh
```

O aplicativo fica em `build/RisingLands.app`. Para escolher outra pasta de saída: `./build-macos.sh <pasta>`. Por padrão a assinatura é *ad hoc*. Para assinar para distribuição, defina `RISING_SIGN_IDENTITY` com uma identidade Developer ID; `RISING_BUNDLE_ID` troca o identificador do aplicativo.

Testes:

```bash
cargo test --locked --manifest-path engine/Cargo.toml
```
```bash
./macos/tests/run.sh
```

Cliente Windows: a partir de um Mac ou Linux com mingw-w64, ou no Windows com MSYS2/Git Bash. No Windows também compila com o Visual Studio (MSVC), para x64: `windows\build-msvc.ps1 -Test` no PowerShell. Detalhes em [windows/README.md](windows/README.md).

```bash
rustup target add x86_64-pc-windows-gnu
```
```bash
./windows/build.sh test
```

O `.exe` fica em `windows/build/RisingLands.exe`.

Os testes que precisam dos arquivos originais do jogo pulam quando eles não estão presentes. Com `RL_CD_ROOT` apontando para a pasta do CD, `cd_derived_assets` confere que os dados gerados do CD (paleta, tabelas, telas do menu e cache de terreno) saem iguais aos do original, byte a byte. O que entra e o que fica fora deste repositório está em [PUBLICATION_AUDIT.md](PUBLICATION_AUDIT.md).

## Frentes de trabalho

O que está sendo feito, o estado de cada frente e onde alguém de fora pode ajudar: **[docs/ROADMAP.md](docs/ROADMAP.md)**. A beta 1 (teste público, macOS e Windows) saiu em 2026-11-14, a beta 2 no mesmo dia a beta 3, a beta 4 e a beta 5 em 2026-11-16, a beta 6 em 2026-11-17, a beta 7 em 2026-11-24, a beta 8 em 2026-12-07, a beta 9 e a beta 10 em 2026-12-27, a beta 11 em 2026-12-31, a beta 12 e a beta 13 em 2027-01-01 e a beta 14 em 2027-01-02. O cliente Windows ([#1](https://github.com/marciobarbato/rising-lands-public/issues/1)) e o áudio e os filmes no Windows ([#4](https://github.com/marciobarbato/rising-lands-public/issues/4)) estão feitos. Os relatos da beta (Windows num PC de verdade, testes em jogo, outros CDs) ficam todos na [#10](https://github.com/marciobarbato/rising-lands-public/issues/10). Antes de começar algo grande, comente lá.

## Ajuda bem-vinda

Tudo pela chamada de testes, a [#10](https://github.com/marciobarbato/rising-lands-public/issues/10) (ou numa issue nova com o modelo **Problema no jogo**):

- **Testar o Windows num PC de verdade:** só um jogador relatou partidas no Windows até agora (campanha até a missão 12), e o autor não vai testar no Windows. Faltam relatos de outros PCs, em especial sobre som, música, filmes, tela cheia, DPI e mouse. O guia [docs/WINDOWS_CLIENT.md](docs/WINDOWS_CLIENT.md) mostra onde cada parte fica no código.
- **Testes em jogo:** a magia ESPELHO, o druida e o mosteiro de fusão, e a campanha completa.
- **Outros idiomas:** hoje só o CD brasileiro funciona. Se você tem outro CD original (inglês, francês...), diga qual, só com o nome dos arquivos e o tamanho. Nada traduzido do jogo pode ir ao repositório.

## Licença

O código deste repositório é distribuído sob a licença MIT (veja [LICENSE](LICENSE)): qualquer pessoa pode ler, usar, modificar e redistribuir. A licença cobre só o código; não cobre o jogo original.

## Direitos

Rising Lands e todos os seus materiais originais (gráficos, sons, música, textos, fases, filmes e executável) continuam pertencendo aos seus titulares. Este repositório não distribui nenhum desses materiais e não concede licença sobre eles. O jogador usa a sua própria cópia do CD.
