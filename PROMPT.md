# Prompt: Diorama 3D do Campus FAETEC Quintino

> Este diorama não saiu de um prompt único: foi construído em várias rodadas de conversa.
> Abaixo está a consolidação dos pedidos e decisões dessas rodadas num prompt único e reutilizável.
> As imagens citadas estão na pasta `_refs/quintino/`, que fica só no computador do autor e não está no GitHub.

---

## Prompt

Crie um diorama 3D interativo do **Campus FAETEC Quintino** (Rua Clarimundo de Melo, 847, Quintino Bocaiuva, Rio de Janeiro), no mesmo estilo do diorama "Rocinha":

- Use **um único arquivo HTML** com **Three.js 0.128**, OrbitControls e RoundedBoxGeometry.
- A cena é uma **maquete de mesa**: base com bordas arredondadas, camadas de terra visíveis na lateral, pedestal de madeira e friso dourado.
- O visual é **low-poly arredondado**, inspirado em Tiny Glade, com tilt-shift (desfoque nas bordas superior e inferior) e vinheta.
- **Interface em português (PT-BR).**

### Referências visuais (pasta `_refs/quintino/`)

- `Captura de Tela 2026-10-31 às 21.09.01.png`: **vista de satélite com rótulos**. É a planta-base do layout. Converta as posições de pixel da imagem em coordenadas do mundo.
- `Captura de Tela … 21.09.46.png` e `… 21.11.08.png`: vistas 3D oblíquas, com o relevo e a serra ao fundo.
- `Captura de Tela … 21.05.22.png`: foto aérea do prédio principal com a torre do relógio.
- `ete-republica.webp`: torre do relógio da ETE República, vista de frente.
- `fachada-faetec-1.jpeg.webp`: portaria do campus com azulejos azuis e o letreiro "FAETEC".
- `CEMEF.png`: localização do CEMEF, contornado em vermelho.

### Hierarquia importante

- A **portaria azulejada na rua** (azulejos azuis, letreiro FAETEC, portão central) é a **fachada principal do campus inteiro** (FAETEC Quintino).
- **Mais adentro**, no eixo da portaria, fica a **ETE República**: alas longas de 3 andares, brancas, com janelas de caixilho azul, aparelhos de ar-condicionado e telhado de fibrocimento cinza. No centro fica a **torre do relógio**, revestida de pedra bege, com janelas em faixas verticais, cubo branco do relógio no topo e placa azul "ETE REPÚBLICA" sobre a entrada.

### Elementos do campus (posições pela vista de satélite)

- **Rua Clarimundo de Melo** na frente:
  - asfalto com faixa amarela, calçada, postes;
  - carros e um ônibus circulando;
  - muro de azulejo azul com gradil azul ao lado da portaria;
  - palmeiras-imperiais.
- **Pátio de entrada** entre a portaria e a torre: dois canteiros redondos e três mastros.
- **ETE República**:
  - duas alas paralelas, alas laterais e o bloco de ligação;
  - no pátio interno, dois galpões de telhado branco e duas quadras (uma azul e laranja, outra verde).
- **Pista de atletismo** oval, com campo de futebol no centro e arquibancada no lado norte.
- **Piscina** a oeste da pista, com deck, e uma **rotatória** gramada.
- **CVT Quintino**: pavilhões térreos em forma de pente. Ao lado ficam **galpões com telhado em dente de serra**.
- **FAETERJ-Rio**: bloco branco de 3 andares com laje.
- **ETE de Saúde Herbert José de Souza**: prédio **em forma de cruz** no alto de uma **colina de capim seco**.
- **DGI** (Diretoria da Gestão de Informação): pavilhão longo em diagonal, no lado leste.
- **Presidência da FAETEC**: na ponta leste, junto à rua.
- **CEMEF** (Centro de Memória da FAETEC): na **ponta oeste**, junto à rua, **no extremo oposto à Presidência**.
- **Lago** no pé da encosta, atrás dos galpões. Ao lado, uma **clareira de terra alaranjada** e **duas torres de transmissão** com cabos subindo o morro.
- **Serra ao fundo**:
  - mata na parte baixa, capim e afloramentos de rocha no alto;
  - casas da comunidade subindo o morro a noroeste.
- **Bairro em volta**: casas com telha laranja ou laje com caixa d'água azul, do outro lado da rua e nas laterais.
- **Bosques densos** nas áreas verdes indicadas pelo satélite e árvores esparsas pelo gramado.

### Vida na cena

Mais de 150 alunos com camisetas majoritariamente brancas e azuis, muitos com mochila:

- grupos conversando no pátio e na calçada da portaria;
- jogos nas quadras e futebol no campo, com torcida sentada na arquibancada;
- 12 corredores dando voltas na pista;
- uma roda de 5 alunos trocando passes com uma bola no campo;
- 2 alunos nadando na piscina, cada um na sua raia;
- alunos andando pelas vias internas e pela calçada, sem atravessar a piscina;
- pequenos grupos em frente ao CVT, à FAETERJ, à ETE de Saúde, ao CEMEF, à DGI e à Presidência.

### Interatividade

- **Hora do dia**: Manhã, Fim de tarde (padrão) e Noite.
  - Cada horário muda o céu em gradiente e a posição e a cor do sol.
  - À noite: estrelas, janelas acesas, postes e relógio iluminados.
- **Relógio da torre** com a **hora de Brasília em tempo real**.
- **Pins clicáveis**: Portaria, ETE República, Pista, Piscina, CVT, FAETERJ-Rio, ETE de Saúde, DGI, Presidência e CEMEF. O lago não tem pin.
  - O clique aproxima a câmera suavemente e abre um cartão com texto curto.
- **Cartão "Sobre"** com a linha do tempo:
  - 1903: Escola XV de Novembro
  - até 1941: Escola Sete de Setembro
  - anos 1940: SAM; depois Funabem
  - 1987: FAEP
  - anos 1990: FAETEC
  - 2026: anunciada a transferência da sede para o antigo prédio do Cenimar, no Centro

  O cartão traz uma nota com as fontes.
- **Botões**: Centralizar (volta à vista inicial), Locais (mostra ou oculta os pins), Girar (rotação automática) e Sobre.
- **Rodapé**: "Arraste para girar • role ou pince para dar zoom • toque em um local".
- **Câmera inicial** vista da rua, com a portaria em primeiro plano e a serra ao fundo.
- **Responsivo**: no celular a câmera fica mais afastada e o cartão começa fechado.

### Identidade visual

- **Azul-azulejo** (#2F4FB3) como cor de destaque, com textura de azulejo na faixa do cartão e no título "FAETEC".
- **Fontes**: Archivo (títulos) e Figtree (texto).
- O título "FAETEC Quintino" leva a palavra FAETEC num bloco azul azulejado, como o letreiro da portaria.

### Honestidade dos dados

- Os textos dos pins dizem só o que é verificável.
- O cartão "Sobre" informa que escala e alturas são estilizadas e que a disposição veio de satélite e fotos.
