# 📋 Auditoria do Sistema & Proposta Consolidada v1.0 — Os TerraTenentes

> Documento de trabalho no vault reunindo: (0) o **painel de progresso** (o que já foi corrigido vs. o que falta resolver), (1) a auditoria dos problemas identificados na Trilogia e arquivos atuais, (2) a proposta **Documento Consolidado v1.0 + Catálogo de Façanhas**, e (3) os pontos de atenção necessários para integrar a v1.0 aos Livros 1–3 sem novas contradições.

---

# ✅ PAINEL DE PROGRESSO — O QUE JÁ FOI FEITO & O QUE FALTA RESOLVER

## Já Resolvido
- [x] **Mestre de Engenho → Mestre de Obras:** Substituído em [Livro_1_do_Jogador.md](../Livro_1_do_Jogador.md), [Livro_2_do_Mestre.md](../Livro_2_do_Mestre.md), [Ficha_do_TerraTenente.md](../Modelo%20de%20Fichas/Ficha_do_TerraTenente.md) e nos HTMLs de impressão (`Modelos de Impressão/` e `PDFs/OsTerras/`), preservando referências coloniais (*Senhores de Engenho*, *Engenho de Cana*).
- [x] **Astúcia (`AST`) → Engenhosidade (`ENG`):** Substituído em toda a Trilogia, *Fragmentos do Pindorama*, *Ficha do TerraTenente* e nos 9 HTMLs de impressão (14 arquivos ao todo, com ajuste de alinhamento nas caixas ASCII).
- [x] **Padrão `Vigor (VIG)` fechado:** Mantido `Vigor (VIG)` no lugar de `Força (FOR)`, explicitando nos livros e na v1.0 que `Vigor` combina **Força física + Constituição**.
- [x] **Distinção `Fôlego Heroico (4d6)` vs. `Pontos Mágicos (PM)` fechada:** Recursos separados e destacados no [Livro_1_do_Jogador.md](../Livro_1_do_Jogador.md) e na v1.0 (`Fôlego 4d6` = esforço, aparar e façanhas; `PM` = conjuração de magias).
- [x] **Progressão 1–20, Façanhas (30 + 12), Magia & Progressão Épica no Livro 1:** Incorporados no [Livro_1_do_Jogador.md](../Livro_1_do_Jogador.md), incluindo fórmula de **CD de Poderes**, 28 magias de Nível 1, correção de *"Proeza de Herói"* para **Façanha de Fronteira** e a regra de **Progressão Épica Lenta e Infinita** (1 habilidade simples a cada **30 dias** + 1 característica/habilidade/magia a cada **30.000 XP**).
- [x] **Reescalonamento do Bestiário & Starter Kit:** Alinhados `Jagunço` (`PV 16` em ambos), `Bacamarte` (`2d6`), `Espingarda` (`1d10`), `Garrucha` (`1d8`), monstros do [Livro_3_de_Monstros_e_Encontros.md](../Livro_3_de_Monstros_e_Encontros.md) e encontros do `starter_kit_impressao.html`, com **Tabela de Escala NA 1–20+**.
- [x] **Ciclo Principal de 6 Dias & Tabela de Prazos/Preços em `pp`:** Definido nos Livros 1 e 2 que o **Ciclo de 6 Dias** é o ciclo principal econômico (dividendos, tributos/impostos, produção e rotas comerciais), deixando os de **3 e 30 dias** como marcações secundárias de impacto; adicionada a tabela de **Referência de Prazos e Preços de NPCs** (convertida de `PO` para `pp`) como **Capítulo 7** do [Livro_2_do_Mestre.md](../Livro_2_do_Mestre.md).
- [x] **PV Base de Fortificações & Bônus Cívico:** Definidos no Livro 2 (Cap. 5) e na [Ficha_de_Assentamento.md](../Modelo%20de%20Fichas/Ficha_de_Assentamento.md) (`Sem Muralha 30 PV`, `Paliçada 80 PV`, `Muralha de Pedra 180 PV`, `Cidadela 300 PV`, `+50%` para Forte de Fronteira) e explicitada a fórmula `1d20 + Atributo Cívico + Bônus Cívico (+2 a +6)`.
- [x] **Obras Duplicadas Consolidadas:** *Alambique* e *Olaria* ficaram exclusivamente em Empreendimentos (Livro 2, Cap. 17), *Grande Forja* exclusivamente em Instalações Especiais (Livro 1, Cap. 11) e Cap. 13 (Investimentos Mercantis) recebeu o *Armazém Alfandegário & Balança*.
- [x] **Estações Alinhadas (Águas & Seca):** Removidas as menções residuais a *"primavera/verão/inverno"* dos Livros 1 e 2, unificando a *Aldeia Ancestral* e as obras para **Estação das Águas** e **Estação da Seca**.
- [x] **Economia Unificada & Festejar:** Definida a conversão oficial (`10 Cobres = 1 pp` · `100 pp = 1 Unidade de Ouro`) nos Livros 1 e 2, e alinhado *Festejar* (`20 pp` ou `1 Víveres` + teste de Presença CD 12) entre o Livro 1 e a Ficha de Assentamento.
- [x] **Identidade & Mistura Cultural (Decisão Editorial):** Mantidos elementos de mistura étnica e sincrética (*anões de axé*, *Caixa de Música Alemã*, *lobisomens/bruxas*, etc.) como parte da presença cultural brasileira em Pindorama; apenas termos puramente mecânicos seguem em revisão.
- [x] **Termos Residuais de D&D Revisados:** Substituídas as citações residuais de `Carisma`, `Força`, `Percepção` e `furtividade` em testes de herói pelos 4 atributos reais (`Presença`, `Vigor`, `Engenhosidade`, `Agilidade`) nos Livros 1, 2 e *Fragmentos do Pindorama*, e definidas **Ação Bônus** e **Reação** no Cap. 7 do [Livro_1_do_Jogador.md](../Livro_1_do_Jogador.md).
- [x] **Links `QUICKSHOW` & Arquivo Legado:** Links absolutos corrigidos para relativos no Starter Kit (`starter_kit_impressao.html`) e [Manual_de_Assentamentos.md](Manual_de_Assentamentos_LEGADO.md) arquivado em `Construção/` como legado.
- [x] **HTMLs & PDFs Regerados:** Script [export_all_pdfs.py](scripts/export_all_pdfs.py) atualizado para a nova estrutura de pastas e executado com sucesso, atualizando todos os 7 PDFs em `PDFs/` (`00` a `06`) e HTMLs em `Modelos de Impressão/`.

## Status Geral
Todas as pendências da auditoria inicial foram concluídas e compiladas nos PDFs finais.


---

---

# PARTE I — AUDITORIA DOS PROBLEMAS ATUAIS DO SISTEMA

## 1. Lacunas e Inconsistências Mecânicas

* **Falta regra de progressão de personagens:** A [Ficha_do_TerraTenente.md](fichas/Ficha_do_TerraTenente.md) possui caixas de `Nível: [ 1 ] [ 2 ] [ 3 ] [ 4 ] [ 5 ]` e o [Livro_3_de_Monstros_e_Encontros.md](Livro_3_de_Monstros_e_Encontros.md) escala ameaças até NA 8+, mas o [Livro_1_do_Jogador.md](Livro_1_do_Jogador.md) não explica como o herói sobe de nível nem o que ganha ao evoluir (PV, Façanhas, Fôlego, Atributos).
* **Atributos inexistentes citados nas regras:** O sistema define 4 atributos (`Vigor`, `Agilidade`, `Astúcia`, `Presença`), mas vários trechos pedem testes de `Carisma`, `Força` e `Percepção` (ex.: *Talismã da Raiz de Pau-Brasil* e *Vigília Inabalável* no Livro 1; *Areia Movediça* e *Incursão Noturna* no Livro 2).
* **CD de poderes e sistema de magia ausentes:** A façanha *Reza Forte* do Pajé pede teste *"contra sua CD"*, mas não há fórmula de CD definida no Livro 1. O Cap. 13 menciona *"conjuradores aprenderem novas magias"*, mas não há regras nem lista de magias.
* **"Proeza de Herói" sem lista:** Os *Humanos da Resistência* começam com *"1 Proeza de Herói adicional"*, mas o sistema só define **Façanhas** de Arquétipo.
* **PV de Fortificação indefinidos:** A [Ficha_de_Assentamento.md](fichas/Ficha_de_Assentamento.md) pede `Pontos de Estrutura da Fortificação`, o *Forte de Fronteira* cita *"50% mais dano de cerco"* e o Nível 19 do Domínio concede `+100 PV extras de estrutura`, mas nenhum livro define os PV base de uma Paliçada ou Muralha de Pedra.
* **Letalidade e estatísticas desalinhadas:** Um Pajé Nível 1 atual tem `8 + Vigor` PV, mas um *Bacamarte* causa `2d8` (média 9, máx. 16), podendo derrubar um PJ em um único disparo. Além disso, o *Jagunço* tem `PV 8` no *Starter Kit* ([Aventura_O_Cerco_da_Garganta_do_Boitata.md](aventuras/o_cerco_da_garganta_do_boitata/Aventura_O_Cerco_da_Garganta_do_Boitata.md)) e `PV 18` no Livro 3.

## 2. Contradições entre Livros e Fichas

* **Estações do ano conflitantes:** O Cap. 23 do [Livro_2_do_Mestre.md](Livro_2_do_Mestre.md) define um calendário tropical de duas estações (**Estação das Águas** e **Estação da Seca**, de 6 meses cada), mas o Cap. 2 do mesmo livro (e a *Aldeia Ancestral*) ainda citam *"primavera e verão"*, enquanto o Livro 1 fala em *"todas as estações"*.
* **Instalações e Empreendimentos duplicados:** *Alambique*, *Olaria* e *Grande Forja/Armeiro* aparecem com custos e benefícios ligeiramente diferentes em três lugares: Instalações Especiais (Livro 1, Cap. 11), Investimentos Públicos (Livro 2, Cap. 13) e Empreendimentos (Livro 2, Cap. 17).
* **Conversão monetária perdida:** Itens pessoais custam **Cobres e Pratas**, enquanto obras do domínio usam **Unidades de Ouro**. A regra de conversão (`100 PO = 1 Unidade de Ouro`) existe apenas no arquivo legado [Manual_de_Assentamentos.md](Manual_de_Assentamentos.md) e sumiu da Trilogia. Na [Ficha_de_Assentamento.md](fichas/Ficha_de_Assentamento.md), *Festejar* custa *"20 moedas e 2 comida"*, enquanto no Livro 1 (Cap. 6) exige apenas um teste de Presença CD 12.
* **Bônus Cívico sem fórmula explícita:** O Livro 2 (Cap. 14) concede Bônus Cívico (`+2` a `+6`), mas não explicita quando somá-lo junto ao modificador de Atributo do Domínio.

## 3. Problemas Editoriais e de Repositório

* **Resquícios de fantasia europeia/D&D:** Termos como *"anões de axé"* ([Fragmentos do Pindorama.md](Cenário%20Principal/Fragmentos%20do%20Pindorama.md)), *"mina dos anões"*, *"trogloditas"*, *"fechaduras anãs"*, *"lobisomens e bruxas"*, *"Caixa de Música Alemã"*, *"Torre Arcana"* e *"Poções de Cura"* (onde o cenário usa *Garrafadas/Unguentos*).
* **Capítulo pulado:** O [Livro_2_do_Mestre.md](Livro_2_do_Mestre.md) pula do **Capítulo 6** direto para o **Capítulo 8** (falta o Capítulo 7).
* **Arquivo legado e links absolutos quebrados:**
  * [Manual_de_Assentamentos.md](Manual_de_Assentamentos.md) na raiz é uma versão antiga genérica para D&D 5.5 / *Forbidden Lands* (cita orcs, goblins, magos, hidra) com links locais quebrados para `file:///c:/Users/Drysrina/Desktop/RPG/QUICKSHOW/loots/...`.
  * [Aventura_O_Cerco_da_Garganta_do_Boitata.md](aventuras/o_cerco_da_garganta_do_boitata/Aventura_O_Cerco_da_Garganta_do_Boitata.md) também contém links absolutos quebrados apontando para `QUICKSHOW`.

---

# PARTE II — DOCUMENTO CONSOLIDADO v1.0 (PROPOSTA DE PLAYTEST)

*Sistema completo de playtest: Atributos · Progressão 1–20 · Magia · Regra de Velocidade · Bastião Inicial · Catálogo de Façanhas*

## Decisões Fechadas

| Ponto | Decisão |
| :--- | :--- |
| **Atributos** | `VIG`, `AGI`, `ENG`, `PRE` (escala `0` a `+5`) |
| **Vocação** | **Marcial** = qualquer par com VIG ou AGI (`÷4`, piso 2) · **Conjurador** = só `ENG+PRE` (`÷2`, cheio) |
| **Aumento de atributo** | `+1` nos níveis `4, 8, 12, 16, 20`. Teto `+5` por atributo. |
| **Façanhas** | 2 iniciais (Arquétipo) + 1 a cada nível par. Máx. 6 de Arquétipo + 6 de Fronteira no nível 20 (total 12). |
| **PV** | `PV₁ = 10 + (atributo principal × multiplicador) + bônus de Arquétipo` · `+4 × multiplicador` por nível (2–20). Multiplicador: `VIG ×3` · `AGI ×2` · `ENG/PRE ×1`. |
| **Compensação** | `20 PV = 1 PM` fixo em todos os níveis. |
| **PM** | `[(ENG+PRE) × nível] ÷ 2` (conjurador) · `[(Atr1+Atr2) × nível] ÷ 4` piso 2 (marcial). |
| **Gates de tier** | Simples `1+` · Média `3+` · Avançada `7+`. |

---

## 1. Atributos, Vocação e Progressão (1–20)

### 1.1 Os Quatro Atributos
Escala `0` a `+5`. Distribuição inicial: `+3, +2, +1, +0` (soma 6).

| Atributo | Cobre |
| :--- | :--- |
| **Vigor (VIG)** | Combina Força física e Constituição: dano físico, carga, empurrar, resistência a impacto, pragas e exaustão |
| **Agilidade (AGI)** | Esquiva, iniciativa, furtividade, precisão |
| **Engenhosidade (ENG)** | Análise, lore, criar/consertar, conjuração |
| **Presença (PRE)** | Liderança, persuasão, moral do Bastião, conjuração |

### 1.2 Vocação Mágica

| Par de atributos | Vocação | Magias / PM |
| :--- | :--- | :--- |
| `VIG + AGI` | Marcial | `÷4` (piso 2) |
| `VIG + ENG` | Marcial | `÷4` (piso 2) |
| `VIG + PRE` | Marcial | `÷4` (piso 2) |
| `AGI + ENG` | Marcial | `÷4` (piso 2) |
| `AGI + PRE` | Marcial | `÷4` (piso 2) |
| `ENG + PRE` | Conjurador | `÷2` (cheio) |

### 1.3 Aumento de Atributo e Façanhas
* **Aumento de atributo:** `+1` ponto nos níveis `4, 8, 12, 16, 20` (teto `+5` por atributo).
* **Façanhas:** 2 iniciais do Arquétipo no nível 1 + 1 nova a cada nível par (`2, 4, 6, 8, 10, 12, 14, 16, 18, 20`). Máximo de **6 de Arquétipo** e **6 de Fronteira** no nível 20.
* **Aprender fora do nível:** `50 pp` + 1 ciclo de Bastião (3 dias) de treino; exige tutor, grimório ou prática narrativa; máx. 1 extra por nível.

### 1.4 Pontos de Vida (PV)
* `PV₁ = 10 + (atributo principal × multiplicador) + bônus de Arquétipo`
* `PV por nível (2–20) = +4 × multiplicador`
* **Atributo principal:** o maior dos dois atributos do Arquétipo (empate: jogador escolhe). Fixo na criação.

| Atributo principal | Multiplicador | Ganho/nível |
| :--- | :---: | :---: |
| **Vigor (VIG)** | `×3` | `+12 PV` |
| **Agilidade (AGI)** | `×2` | `+8 PV` |
| **Engenhosidade (ENG) / Presença (PRE)** | `×1` | `+4 PV` |

| Perfil | Arquétipos | Bônus no Nível 1 |
| :--- | :--- | :---: |
| **Combatente** | Capitão, Mestre de Obras | `+4` |
| **Híbrido** | Mateiro, Emissário | `+2` |
| **Conjurador** | Pajé | `+0` |

### 1.5 Tabela Consolidada de Progressão (1–20)

| Nível | Atributo | Façanha | Tier de Magia | PV (VIG/Cap) | PV (AGI/Mat) | PV (ENG/Pajé) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | Distribuição (`+3/+2/+1/+0`) | 2 (Arquétipo) | Simples | 23 | 18 | 13 |
| **2** | — | +1 | — | 35 | 26 | 17 |
| **3** | — | — | Média | 47 | 34 | 21 |
| **4** | +1 | +1 | — | 59 | 42 | 25 |
| **5** | — | — | — | 71 | 50 | 29 |
| **6** | — | +1 | — | 83 | 58 | 33 |
| **7** | — | — | Avançada | 95 | 66 | 37 |
| **8** | +1 | +1 | — | 107 | 74 | 41 |
| **9** | — | — | — | 119 | 82 | 45 |
| **10** | — | +1 | — | 131 | 90 | 49 |
| **11** | — | — | — | 143 | 98 | 53 |
| **12** | +1 | +1 | — | 155 | 106 | 57 |
| **13** | — | — | — | 167 | 114 | 61 |
| **14** | — | +1 | — | 179 | 122 | 65 |
| **15** | — | — | — | 191 | 130 | 69 |
| **16** | +1 | +1 | — | 203 | 138 | 73 |
| **17** | — | — | — | 215 | 146 | 77 |
| **18** | — | +1 | — | 227 | 154 | 81 |
| **19** | — | — | — | 239 | 162 | 85 |
| **20** | +1 (ou Façanha extra) | +1 | — | 251 | 170 | 89 |

> **Progressão Épica, Lenta & Infinita:** A cada **30 dias** (1 Ciclo Longo), todos os jogadores podem aprender **1 habilidade simples nova**. A cada **30.000 XP**, podem escolher **1 característica, habilidade/façanha ou magia nova**.

---

## 2. Os 5 Arquétipos & Catálogo de Façanhas (30 + 12)

| Arquétipo | Atributos | Vocação | Fantasia |
| :--- | :--- | :--- | :--- |
| **Capitão** | `VIG + PRE` | Marcial | Líder de fronteira; comanda e inspira |
| **Mestre de Obras** | `VIG + ENG` | Marcial | Artesão-construtor; ergue e reforça |
| **Mateiro** | `AGI + ENG` | Marcial | Batedor-explorador; rastreia e guia |
| **Emissário** | `PRE + ENG` | Conjurador | Negociador-diplomata; convence e conecta |
| **Pajé** | `ENG + PRE` | Conjurador | Sábio-conjurador; cura e fala com espíritos |

### 2.1 Façanhas de Arquétipo (30)

**Capitão (`VIG + PRE`):**
1. **C1 Voz de Comando** (—): 1×/cena, um aliado que você vê rerola um teste falho.
2. **C2 Formação de Combate** (—): Aliados adjacentes a você ganham `+1 Defesa`.
3. **C3 Grito de Guerra** (Nível 4): 1×/combate, aliados em 9m ganham `+1d4` de dano por 1 cena.
4. **C4 Presença Inspiradora** (Nível 4): Moral do Bastião `+1d4 pp` por ciclo (cumulativo com alimentação).
5. **C5 Última Linha** (Nível 8): Quando seus PV estão abaixo da metade, você causa `+2` de dano com ataques.
6. **C6 Chamado à Ação** (Nível 12): 1×/cena, como ação bônus, um aliado que você vê se move (sem gastar reação).

**Mestre de Obras (`VIG + ENG`):**
1. **M1 Mão do Artesão** (—): Repara 1 item sem custo de `pp`, 1×/ciclo.
2. **M2 Construção Rápida** (—): Reduz o tempo de 1 marco de Bastião em 10% (mín. 1 dia).
3. **M3 Improvisar** (Nível 4): Teste de `ENG` (CD 12) para criar item simples com sucata em 10 min.
4. **M4 Reforço** (Nível 4): 1 estrutura do Bastião ganha `+2 Defesa` por 1 dia (requer 1 dia de trabalho).
5. **M5 Forja de Campo** (Nível 8): Cria arma simples em 1 hora (custo: `10 pp` em materiais).
6. **M6 Avaliação** (Nível 12): Identifica valor e propriedades de item automaticamente (sem teste).

**Mateiro (`AGI + ENG`):**
1. **T1 Olho do Mateiro** (—): Vantagem em testes para rastrear e evitar emboscadas.
2. **T2 Passo Silencioso** (—): Vantagem em Furtividade em terreno natural.
3. **T3 Rastreador Nato** (Nível 4): Segue rastros sem teste por 1 dia (condições normais).
4. **T4 Conhecedor da Mata** (Nível 4): Encontra comida e água para o grupo automaticamente em 1 dia de viagem.
5. **T5 Emboscada** (Nível 8): `+2d6` de dano contra alvo surpreso (1×/combate).
6. **T6 Batedor Ágil** (Nível 12): `+3m` de deslocamento; ignora terreno difícil natural.

**Emissário (`PRE + ENG`):**
1. **E1 Língua de Prata** (—): Vantagem em Persuasão e Enganação.
2. **E2 Bolsa do Mercador** (—): `+10%` no valor de venda em comércio (arredondado para cima).
3. **E3 Leitura Fria** (Nível 4): Teste de `ENG` oposto para detectar mentira (1×/cena).
4. **E4 Rede de Contatos** (Nível 4): Encontra 1 contato útil em qualquer vila em `1d4` dias.
5. **E5 Barganha** (Nível 8): `−20%` no preço de 1 compra, 1×/ciclo.
6. **E6 Promessa Vinculante** (Nível 12): 1×/ciclo, um acordo feito por você tem peso mágico (quebrar = `−2` em testes por 1 ciclo).

**Pajé (`ENG + PRE`):**
1. **P1 Canalizar** (—): Recupera `+2 PM` em descanso curto.
2. **P2 Cura Ancestral** (—): `+2 PV` por dado de cura em magias de cura.
3. **P3 Visão Espiritual** (Nível 4): Detecta magia e espíritos em 18m (1×/cena, 1 min).
4. **P4 Fala com Bichos** (Nível 4): Comunica-se com animais por 1 cena (informação simples).
5. **P5 Ritual do Fogo** (Nível 8): 1×/ciclo, `+1 PM` por morador que participa do ritual (máx. `+5 PM`).
6. **P6 Maldição** (Nível 12): 1×/cena, 1 alvo tem desvantagem no próximo teste (`PRE CD 13` nega).

### 2.2 Façanhas de Fronteira (12 — Gerais)

| # | Façanha | Pré-req. | Efeito |
| :---: | :--- | :---: | :--- |
| **F1** | **Sobrevivente** | — | Vantagem em testes contra fome, sede e doença. |
| **F2** | **Vigor Extra** | — | `+2 PV` por nível (retroativo ao nível 1). |
| **F3** | **Reflexos Rápidos** | — | `+2` iniciativa. |
| **F4** | **Duro de Matar** | Nível 4 | 1×/ciclo, ao chegar a 0 PV, fica com 1 PV em vez de cair. |
| **F5** | **Fôlego Extra** | Nível 4 | `+2 PM` (conjurador) ou `+1` uso de Façanha por cena (marcial). |
| **F6** | **Curandeiro de Campo** | Nível 4 | Estabiliza criatura morrendo sem teste (1×/cena). |
| **F7** | **Lobo Solitário** | Nível 8 | `+1` em todos os testes quando sem aliados em 9m. |
| **F8** | **Trabalho em Equipe** | Nível 8 | `+1` em testes quando aliado adjacente (não acumula com F7). |
| **F9** | **Pé na Estrada** | Nível 8 | `+1` dia de viagem sem custo logístico (`20 pp`), 1×/expedição. |
| **F10** | **Sortudo** | Nível 12 | 1×/sessão, rerola qualquer teste (aceita o segundo resultado). |
| **F11** | **Persistente** | Nível 12 | 1×/ciclo, rerola um teste falho (fora de combate). |
| **F12** | **Construtor de Bastião** | Nível 12 | `+1` produção passiva do Bastião por ciclo (cumulativo). |

---

## 3. Sistema de Magia

> **Regra de Ouro (PM vs. Fôlego Heroico):** **Pontos Mágicos (PM)** são usados exclusivamente para conjurar magias e rituais. **Fôlego Heroico (4d6)** é um recurso separado de garra e sobrevivência física (Esforço Heroico +1d6, Aparar Golpe e ativação de Façanhas).

* **Fórmulas:**
  * **Conjurador (`ENG+PRE`):** `Magias conhecidas = [(ENG + PRE) × nível] ÷ 2` · `PM = mesmo valor`
  * **Marcial (par com `VIG` ou `AGI`):** `Magias conhecidas = [(Atr1 + Atr2) × nível] ÷ 4` (piso 2) · `PM = mesmo valor`
* **Regeneração:**
  * **Curto (1h / 1 cena):** recupera `1d4 + nível` PM (máx. 2 entre longos).
  * **Longo (8h / 1 ciclo de Bastião):** recupera todo o PM (exige comida e sono).
  * **Regra de Velocidade:** `10 pp` no Bastião = `1 PM` extra (máx. 1×/ciclo).
* **Tiers & Testes:**
  * **Simples (`1–5 PM`, Nível 1+):** segundos a minutos, curto, sem teste nem concentração.
  * **Média (`5–10 PM`, Nível 3+):** horas, metros, concentração; 1 teste (`CD = 10 + custo PM`, usa maior dos dois atributos; falha = metade do PM, sem efeito; falha por 5+ = efeito colateral `1d6`).
  * **Avançada (`10–20 PM`, Nível 7+):** dias/permanente, km, rituais (1h + concentração); 1 teste combinado (`CD = 15 + custo PM`, usa soma dos dois atributos; falha = metade do PM; falha por 5+ = evento grave).
* **Compensação Mágica (conjurar sem PM):**
  * `20 PV = 1 PM` (fixo, não pode reduzir PV a 0).
  * `1 Exaustão = 2 PM` (`−1` em todos os testes por ponto, máx. `−5`; remove 1 por descanso longo ou `10 pp` em cuidados).
  * `1 Ponto Heroico = 3 PM` (recurso narrativo limitado).
* **Truques (opcional):** efeitos mínimos (luz, faísca, som), `0 PM`, 1×/cena.

### Lista de Magias — Nível 1 (Tier Simples)

| # | Magia | PM | Tipo | Efeito |
| :---: | :--- | :---: | :--- | :--- |
| 1 | **Faísca de Boitatá** | 1 | Ataque | `1d6` fogo, 9m |
| 2 | **Luz de Vaga-lume** | 1 | Utilidade | Luz 6m, 1 min |
| 3 | **Mão de Curumim** | 1 | Utilidade | Move 5 kg a 9m |
| 4 | **Sussurro da Mata** | 1 | Utilidade | Mensagem a 30m |
| 5 | **Purificar Água** | 1 | Utilidade | Limpa 1 litro |
| 6 | **Cheiro de Chuva** | 1 | Utilidade | Detecta água/tempo a 1 km |
| 7 | **Chama-fria** | 1 | Utilidade | Afugenta animais em 3m |
| 8 | **Flecha de Mandacaru** | 2 | Ataque | `1d8` perfurante, 18m |
| 9 | **Passo de Sucuri** | 2 | Utilidade | Furtividade silenciosa, 1 min |
| 10 | **Olho de Coruja** | 2 | Utilidade | Visão no escuro 18m, 10 min |
| 11 | **Costura Rápida** | 2 | Utilidade | Repara objeto pequeno |
| 12 | **Bênção da Benzedeira** | 2 | Cura | `1d4` PV (toque) |
| 13 | **Pele de Cascavel** | 2 | Defesa | Vantagem vs veneno, 1 min |
| 14 | **Cipó Vivo** | 3 | Controle | Imobiliza 1 alvo (`VIG CD 12`) |
| 15 | **Bafo do Mapinguari** | 3 | Controle | Medo (`PRE CD 12`) |
| 16 | **Escudo de Carapaça** | 3 | Defesa | `+5` PV temp., 1 min |
| 17 | **Rastro Fantasma** | 3 | Utilidade | Apaga rastros, 1 hora |
| 18 | **Cura de Erva** | 3 | Cura | `1d8` PV (toque) |
| 19 | **Chamado do Bicho** | 3 | Utilidade | Atrai/afasta animal pequeno |
| 20 | **Lança de Tupã** | 4 | Ataque | `2d6` elétrico, linha 9m |
| 21 | **Névoa do Sertão** | 4 | Controle | Névoa 6m, 1 min |
| 22 | **Puxão do Boitatá** | 4 | Controle | Puxa 1 alvo 6m (`VIG CD 13`) |
| 23 | **Sonho de Curandeiro** | 4 | Controle | Sono (`PRE CD 13`) |
| 24 | **Fúria do Boitatá** | 5 | Ataque | `3d6` fogo, cone 6m |
| 25 | **Pele de Pedra** | 5 | Defesa | Resistência física, 1 min |
| 26 | **Círculo de Proteção** | 5 | Defesa | `+2` Defesa, área 3m, 1 min |
| 27 | **Cura Completa** | 5 | Cura | `2d8` PV (toque) |
| 28 | **Invocação Menor** | 5 | Utilidade | Espírito animal ajuda 1 cena |

---

## 4. Regra Opcional de Velocidade (Tudo é PP)

* **Premissa:** O Cofre do Bastião tem um único número em **pp** (peças de prata). Arredondamento para baixo, mínimo `1 pp`. Escassez na ficção aplica ágio de `×2` ou `×3`.
* **Equivalências:** 1 dia víveres/morador = `2 pp` · 1 tora madeira = `5 pp` · 1 bloco pedra = `8 pp` · 1 kit ferramenta = `25 pp` · 1 dose erva/garrafada = `10 pp` · 1 ponto de Fôlego (moral) = `15 pp` · 1 morador trabalhando/dia = `3 pp` · 1 dia de expedição = `20 pp`.
* **Consumo:** `2 pp` por morador por dia (ex.: 20 moradores = `40 pp/dia`).
* **Marcos:** Paliçada reforçada (`140 pp`), Poço comunitário (`120 pp`), Oficina de artesão (`215 pp`), Torre de vigia (`245 pp`), Celeiro (`270 pp`), Mercado permanente (`480 pp`), Muralha de pedra (`730 pp`).
* **Relógio de Escassez (6 segmentos):** Marca 1 quando Cofre < 1 dia de consumo, expedição falha criticamente ou o mestre aperta o cerco. Ao completar 6: fome, desmoronamento ou motim.

---

## 5. Bastião Inicial: "Garganta do Boitatá"

* **Resumo:** `12 moradores` · Cofre `60 pp` (~2,5 dias) · Consumo `24 pp/dia` · Renda passiva `1d6×2 pp / ciclo de 3 dias` (~4 pp/dia) · Relógio `0/6` · Fôlego `8/20` · Estoque total conversível `194 pp`.
* **Estruturas iniciais:** Casa Grande (abatida), 2 barracões, poço comunitário, cozinha de fogueira, oficina improvisada, paliçada parcial (2 lados; 2 abertos), torre rudimentar, celeiro pequeno (vazio).
* **NPCs-chave (máx. 3 por sessão):** Dona Sinhá (cozinheira/líder), Tio Bento (ferreiro), Curumim (batedor), Irmã Clara (curandeira), Velho Tupã (eremita), Capitão Rui (milícia), Mercador Zeca (comércio).

---

# PARTE III — ANÁLISE CRÍTICA DA PROPOSTA v1.0 (INTEGRAÇÃO COM A TRILOGIA)

A proposta v1.0 resolve diretamente os três maiores buracos da trilogia atual: **progressão 1–20**, **catálogo fechado de Façanhas** e **sistema de Magia com Tiers**. Antes de incorporar aos livros oficiais (v1.1), há **5 pontos de choque** que precisam de decisão editorial:

1. **Nomenclatura dos Atributos (`VIG / AGI / ENG / PRE`) — DECISÃO FECHADA:**
   * Padrão oficial fechado: **Vigor (`VIG`)**, **Agilidade (`AGI`)**, **Engenhosidade (`ENG`)** e **Presença (`PRE`)**. `Vigor` combina Força física e Constituição; `Engenhosidade` substituiu `Astúcia`.
2. **Convivência entre `Fôlego Heroico (4d6)` e `PM` — DECISÃO FECHADA:**
   * **São recursos distintos:** `Fôlego Heroico (4d6)` alimenta *Esforço Heroico (+1d6)*, *Aparar Golpe* e *Façanhas*; `Pontos Mágicos (PM)` alimentam exclusivamente magias e rituais. (Na v1.0, *F5 Fôlego Extra* pode conceder `+1d6` de Fôlego em vez de mexer com PM de marcial, mantendo os dois trilhos limpos).
3. **Resquícios de D&D ainda presentes na v1.0:**
   * Já ajustados acima na transcrição (`SAB CD` → `PRE CD`, `CA` → `Defesa`), mas ainda restam termos sem definição de regra no sistema: **Percepção** (Torre rudimentar), **Furtividade / Persuasão / Enganação** (não há lista de perícias no Livro 1, só os 4 atributos) e **ação bônus / reação** (usadas em *Chamado à Ação* e nas *Preces* do Livro 1, mas não explicadas no Cap. 7 de Combate).
4. **Reescalonamento do Bestiário (Livro 3):**
   * Na v1.0, um Capitão Nível 1 tem `23 PV` (e `251 PV` no nível 20), enquanto o Pajé tem `13 PV` (`89 PV` no nível 20). O [Livro_3_de_Monstros_e_Encontros.md](Livro_3_de_Monstros_e_Encontros.md) foi escrito para heróis com `8–14 PV` no nível 1 e sem escala até nível 20 — os monstros (especialmente NA 4 a 8+) precisarão de reajuste de PV e dano para continuarem desafiadores do nível 5 ao 20.
5. **Unificação da Economia (`pp` vs. `Pratas/Ouro` e `6 moradores vs. 100 hab.`):**
   * A Regra de Velocidade (`pp`) trabalha com comunidades pequenas (12–20 moradores, consumo em `pp/dia`), enquanto o Livro 1/2 trabalha com Escalas de 100 a 10.000+ habitantes (`Unidades de Víveres/Ouro/Madeira`). Se `pp` for o padrão do *Starter Kit* e início de campanha (Escala I) e o modelo de **Unidades** assumir na Escala II+, vale explicitar essa transição no Livro 2.
