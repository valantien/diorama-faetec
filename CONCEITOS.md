# Conceitos: diorama e artefato de IA

Este arquivo explica os dois conceitos que dão nome ao projeto: o que é um **diorama** e o que é um **artefato de IA**.

---

## 1. O que é um diorama

Um **diorama** é uma cena tridimensional em miniatura. Ela representa um lugar, um momento ou um ambiente, com objetos dispostos em profundidade sobre um fundo que dá a ilusão de continuidade. Quem olha tem a sensação de "espiar" um pedaço do mundo reduzido.

### De onde vem a palavra
- O termo surgiu em **1822, em Paris**, com o *Diorama* de **Louis Daguerre** (o mesmo do daguerreótipo) e **Charles Marie Bouton**. Era um teatro de grandes telas pintadas e translúcidas: a luz mudava por trás delas e simulava a passagem do tempo, do dia para a noite.
- Com o tempo, o nome passou a designar qualquer **cena em miniatura montada em volume**.

### Onde aparecem
- **Museus de história natural:** animais e paisagens montados em vitrines, com fundo pintado.
- **Museus históricos e centros de memória:** maquetes de prédios, bairros e acontecimentos.
- **Educação:** trabalhos escolares em caixa de sapato, maquetes de geografia e de ciências.
- **Modelismo e arquitetura:** maquetes de mesa, ferromodelismo, cenários de jogos.

### O diorama digital
Este projeto é um **diorama digital**: uma maquete em 3D desenhada pelo navegador, sem objeto físico. Ele imita a linguagem do diorama de mesa:
- uma **base** com bordas arredondadas e as camadas de terra aparecendo na lateral, como um recorte do terreno;
- um **pedestal** de madeira com friso, como uma peça de exposição;
- o **efeito tilt-shift**, o desfoque nas bordas da imagem que nos faz ler a cena como miniatura, como em fotografias de maquete;
- **escala estilizada:** prédios, árvores e pessoas maiores ou menores que o real, para que tudo fique legível.

Ao contrário da maquete física, o diorama digital pode **mudar de hora do dia**, **ser girado e aproximado**, **ter pins clicáveis com informação** e **animar pessoas e carros**.

> **Neste projeto:** o *Diorama FAETEC Quintino* reproduz o Campus Quintino da FAETEC: portaria, ETE República com a torre do relógio, pista, CVT, FAETERJ-Rio, ETE de Saúde, DGI, Presidência, CEMEF, lago e a serra ao fundo. A disposição veio de imagens de satélite e de fotos (pasta `_refs/quintino/`, que não está no GitHub).

---

## 2. O que é um artefato de IA

### No sentido amplo
"Artefato" é tudo o que é **produzido** por alguém ou por algo. Um **artefato de IA** é um **produto concreto gerado com ajuda de uma inteligência artificial**: um texto, uma imagem, um código, uma planilha, uma página web.

> A palavra tem outros usos na área técnica. Em aprendizado de máquina, "artefato" também pode significar um arquivo resultante do treino de um modelo. Em imagem e áudio, pode significar uma falha visível, como um borrão ou uma distorção. Neste documento, o sentido é o de **produto gerado**.

### No Claude
No Claude (Anthropic), **Artefato** é o nome de um recurso específico: uma **peça de conteúdo independente** que o Claude cria e que fica separada da conversa. Pode ser uma página interativa, um aplicativo, um jogo, um painel ou um documento. Características:
- **Tem endereço próprio (link)** e pode ser aberto de novo sem precisar achar a conversa.
- **É privado** até o dono compartilhar pelo menu *Compartilhar*.
- **Pode ser atualizado** no mesmo link: cada nova publicação gera uma nova versão.
- **Roda no navegador**, isolado e com regras de segurança. Por exemplo, só carrega bibliotecas de alguns endereços autorizados.

### Artefato × arquivo local

| | Artefato (online) | Arquivo local (esta pasta) |
|---|---|---|
| Onde fica | Na nuvem, em um link do Claude | No seu computador |
| Para que serve | Mostrar e compartilhar | Guardar, editar, versionar |
| Precisa de internet | Sim | Não (bibliotecas em `lib/`) |
| Atualização | Republicar no mesmo link | Editar o `index.html` |

As duas versões **não se sincronizam sozinhas**. Uma alteração feita aqui só chega ao link quando alguém republica.

> **Neste projeto:** o diorama nasceu como artefato do Claude e depois foi salvo aqui como arquivo local. A pasta `_bak/rocinha/`, que não está no GitHub, guarda uma cópia do diorama *Rocinha*, artefato de terceiros que serviu de inspiração.

---

## Resumo
- **Diorama:** cena em miniatura e em volume. Aqui, uma maquete 3D interativa do Campus FAETEC Quintino.
- **Artefato de IA:** produto concreto gerado com IA. No Claude, é uma página ou peça independente, com link próprio, que pode ser atualizada e compartilhada.
