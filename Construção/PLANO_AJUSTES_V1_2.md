# 🧭 Plano de Sugestões de Ajuste (v1.2) — Os TerraTenentes

> Este plano organiza (A) as correções objetivas **já aplicadas** na revisão atual e (B) as **decisões de design e equilíbrio** que dependem da sua escolha antes de fechar a versão v1.2.

---

## BLOCO A — Ajustes Objetivos Já Aplicados

* [x] **`README.md` atualizado:** Árvore de diretórios alinhada com `Modelo de Fichas/`, `Modelos de Impressão/`, `PDFs/` e `Construção/`, incluindo o **Livro IV** na apresentação da coleção.
* [x] **`Ficha_do_TerraTenente.md` atualizada:**
  * Níveis expandidos para `1–20+` com campo para **Bônus de Maestria** e **Vocação** (`Marcial` / `Conjurador`).
  * Adicionados campos dedicados para **Pontos Mágicos (`PM`)**, **Exaustão (`-1/ponto`)**, **Magias Conhecidas** e **CD de Poderes**.
  * **Guia Rápido** corrigido para bater 100% com o Livro I (pares de atributos corretos dos 5 Arquétipos, distribuição `+3/+2/+1/+0`, fórmula de PV com multiplicadores, armaduras corretas e `10 pp` iniciais).
* [x] **`Ficha_de_Assentamento.md` corrigida:** Quilombo Soberano atualizado para `Moral inicial 85` (em vez de `+2 Moral`).
* [x] **Descanso Curto & Arredondamento de PM alinhados:**
  * Cap. 7 do Livro I alinhado ao Cap. 4B e Livro IV (**até 2 descansos curtos** entre longos).
  * Arredondamento de `PM` / Magias Conhecidas explicitado **para cima** (ex.: `2,5 → 3 PM` no Nível 1 para Conjurador `+3/+2`).
* [x] **Resquícios pontuais removidos:** *"O ladino do grupo"* → *"O batedor ou emissário"* e *"Dinamitar"* → *"Explodir com barril de pólvora negra"* ([Livro_2_do_Mestre.md](../Livro_2_do_Mestre.md)); *"Poções de Cura"* → *"Garrafadas de Cura"* no Downtime do Livro I.

---

## BLOCO B — Decisões de Design Pendentes (Para Escolher)

### 1. Matemática de Combate em Níveis Médios e Altos (5–20) — ✅ APLICADO (Opção 1)
* Somado o **Bônus de Maestria (`+0` a `+4`)** nas rolagens de **Ataque** (`1d20 + VIG ou AGI + Maestria`) e adicionado **`+1` na Defesa** nos níveis **5, 11 e 17** (`+3` total no nível 20) no [Livro_1_do_Jogador.md](../Livro_1_do_Jogador.md).

### 2. Disparidade de PV (`89`), Fôlego Escalonado & Compensação Mágica — ✅ APLICADO
* Mantido `89 PV` para Conjuradores no nível 20 e adicionadas **3 magias defensivas de Reação (`1–2 PM`)** no [Livro_4](../Livro_4_Compendio_de_Magias_Habilidades_e_Equipamentos.md): *Desvio da Bruma* (`1 PM`), *Barreira de Seiva* (`2 PM`) e *Passo de Fumaça* (`2 PM`).
* Adicionado **`+1d6` de Fôlego Heroico** nos níveis **5, 11 e 17** (chegando a `7d6` no nível 20; `8d6` para Humanos).
* Compensação Mágica atualizada de `20 PV = 1 PM` fixo para **`(5 + Nível) PV = 1 PM`** nos Livros 1 e 4.

### 3. Unificação do Relógio Econômico — ✅ APLICADO
* Padronizado no [Livro_1_do_Jogador.md](../Livro_1_do_Jogador.md), [Livro_2_do_Mestre.md](../Livro_2_do_Mestre.md) e [Ficha_de_Assentamento.md](../Modelo%20de%20Fichas/Ficha_de_Assentamento.md) que **toda receita e consumo regular** (oficinas, rotas comerciais, empreendimentos, tributos) roda no **Ciclo Principal de 6 Dias**; `3 dias` fica para ações rápidas; `30 dias` para grandes obras + 1 habilidade simples; e `6 meses` apenas para virada climática (*Águas ↔ Seca*).

### 4. Faixas de Custo dos Tiers de Magia (`Simples` vs. `Média`) — ✅ APLICADO
* Ajustados os Tiers nos Livros 1 e 4 para faixas sem sobreposição: **Tier Simples (`1–5 PM`, Nv. 1+)**, **Tier Média (`6–10 PM`, Nv. 3+)** e **Tier Avançada (`11–20 PM`, Nv. 7+)** (*Muralha de Cipós & Espinhos* ajustada para `6 PM`).

### 5. Ponte de Cenário & Atributos Cívicos — ✅ APLICADO
* **Raças antigas convertidas em [Fragmentos do Pindorama.md](../Cenário%20Principal/Fragmentos%20do%20Pindorama.md):** *Aldric Voss* convertido para **Boitá**, *Mestre Bento* para **Humano da Resistência**, e *draconatos/pequeninos/elfos/gnomos/anões/golias* da Parte II adaptados para as 6 linhagens oficiais (*Boitás, Iariênses, Caiporianos, Virrégios, Capelobos e Humanos*).
* **Atributos Unificados (`VIG, AGI, ENG, PRE`):** Substituídos os 6 atributos cívicos clássicos (`FOR, DES, CON, INT, SAB, CAR`) pelos mesmos **4 atributos dos heróis** na [Ficha_de_Assentamento.md](../Modelo%20de%20Fichas/Ficha_de_Assentamento.md), no [Livro_1_do_Jogador.md](../Livro_1_do_Jogador.md) e no [Livro_2_do_Mestre.md](../Livro_2_do_Mestre.md).
