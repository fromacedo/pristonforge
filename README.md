<div align="center">
  <img src="./logo.jpg" alt="PristonForge Logo" width="140" height="140" style="border-radius: 50%; border: 3px solid #FF4500;">

  # 🛡️ PristonForge
  ### O Assistente de Elite para Clãs de Priston Tale (BPT)

  [![Status](https://img.shields.io/badge/Status-Online_24%2F7-2ea44f?style=for-the-badge&logo=discord&logoColor=white)](#)
  [![Guildas Ativas](https://img.shields.io/badge/Clãs_Ativos-+10_Servidores-5865F2?style=for-the-badge&logo=discord&logoColor=white)](#)
  [![Wiki Oficial](https://img.shields.io/badge/Base_de_Dados-Sincronizada_Wiki_BPT-FF4500?style=for-the-badge&logo=shield&logoColor=white)](#️-base-de-bosses-oficial)

  <p align="center">
    O assistente definitivo de gestão e inteligência para clãs e jogadores de <strong>Priston Tale Brasil</strong>.<br>
    Automatize cargos de Membro, Classe e Tier com fluxo em duas etapas (separadores visuais #0f0e0e e dispensa de Staff), consulte Sheltoms de Aging (+1 ao +25), explore espólios épicos, convoque o clã para a Chaos Arena e domine o tempo exato de todos os Bosses.
  </p>

  [![Adicionar ao Discord](https://img.shields.io/badge/➕_Adicionar_ao_Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.com/oauth2/authorize?client_id=1493293459514331326&permissions=8&integration_type=0&scope=bot+applications.commands)
  [![Acessar Página Web](https://img.shields.io/badge/🌐_Acessar_Manual_Web-FF4500?style=for-the-badge&logo=googlechrome&logoColor=white)](https://fromacedo.github.io/pristonforge/)
</div>

---

## 🔥 Forjado para a Elite

O **PristonForge** opera em nuvem com cache em memória RAM, barreira administrativa backend e proteção anti-ban para entregar agilidade e gestão completa no servidor do seu clã:

* 🎭 **Gestão de Clã com Auto-Role Inteligente:** Entrega automaticamente o cargo de **Membro** do seu servidor (com dispensa automática para membros que já possuem cargos de Liderança, Staff ou permissões ativas), detecta e aplica os cargos das **11 Classes** e **5 Tiers de Nível**, formata apelidos limpos como `[SIGLA] Nick` (ex: `[PS] Nick`) e conta com fluxo seguro em **duas etapas** (`criar_cargos: Sim`) com prévia detalhada e botão de confirmação para criar os cargos e **separadores visuais (#0f0e0e)** ausentes.
* 🎯 **Radar de Bosses:** Monitoramento dos minutos dinâmicos (`Alfa` a `Zeta`) combinados com a tabela oficial de Bosses Especiais da Zenit.
* 💎 **Guia de Aging & Sheltoms:** Consulte instantaneamente os Sheltoms necessários (Fadeo a Veritas), chance de falha, nível requerido e custo adicional de qualquer Aging do **+1 ao +25** com botões de navegação.
* ⚔️ **Alerta Semanal da Chaos Arena:** Convocação automática toda sexta-feira com menção `@everyone` (antecedência configurável antes das 21h00), trazendo as regras oficiais dos 9 rounds e a recompensa da Caixa da Glória.
* 📖 **Enciclopédia de Drops:** Consulte espólios, localizações e atributos de monstros e itens raros (Endgame revisado por Tiers: Abissal, Verthex e acessórios de Boss) direto no chat com autocompletar instantâneo em RAM.
* 🪪 **Carteira de Aventureiro:** Vincule seu personagem uma única vez e exiba seu Nível, Classe, Rank Geral, Tier e barra de progresso rumo ao Level Cap.
* 🏆 **Hall da Fama:** Ranking interno automático com o **Top 10** dos jogadores mais fortes do clã. Consulta ultrarrápida e 100% segura.
* 🔔 **Despertador Privado:** Ative um alarme para o seu Boss favorito e receba uma Mensagem Direta (DM) exatamente **10 minutos antes** dele nascer.

---

## 🚀 Como Instalar no seu Servidor (Em 1 Minuto)

Qualquer líder ou administrador de Discord pode adicionar e ativar o **PristonForge** gratuitamente:

1. **Convide o Bot:** Clique no botão **[Adicionar ao Discord](https://discord.com/oauth2/authorize?client_id=1493293459514331326&permissions=8&integration_type=0&scope=bot+applications.commands)** e selecione o servidor do seu clã.
2. **Configure o Radar:** No seu Discord, digite `/config`, escolha o **canal de texto** onde o bot enviará os avisos diários e selecione o seu **servidor** (`Awell`, `Migal`, `Midranda`, `Cronus` ou `Idhas`).
3. **Popule a Base de Drops:** Digite `/configdrops` para injetar a enciclopédia oficial de itens e monstros do BPT.
4. **Ative o Auto-Role (Opcional):** Use `/configautorole` para ligar a entrega automática de cargos, selecionar o cargo de **Membro** do clã, escolher se formata apelidos como `[SIGLA] Nick` e usar `criar_cargos: Sim` para auditar e criar cargos e separadores faltantes (#0f0e0e) em duas etapas com botão de confirmação.
5. **Agende a Chaos Arena (Opcional):** Use `/configchaos` para definir o canal e quantos minutos antes das 21h00 o bot fará a convocação com `@everyone` toda sexta-feira.
6. **Comece a Usar:** Peça para os membros usarem `/registrar` para entrarem no Hall da Fama do clã, `/sheltons` antes de dar Aging e `/timeboss` para lançar o painel interativo!

---

## 📚 Manual Oficial de Comandos

Basta digitar `/` no chat do seu Discord e escolher o comando desejado.

### 🪪 1. O Seu Personagem e Ranking
* **`/registrar`** `nick` `servidor`: Vincula permanentemente o seu personagem da Zenit à sua conta do Discord (e entrega automaticamente seus cargos de Membro, Classe e Tier se o Auto-Role estiver ativo — com dispensa automática de Membro para quem já possui cargos de Staff).
* **`/perfil`**: Exibe instantaneamente a sua Carteira de Aventureiro (Level, Classe, Barra de Progresso e Tier) e sincroniza seus cargos ao subir de nível.
* **`/topclan`**: Exibe o cobiçado **Top 10** dos jogadores de maior nível registrados no Discord do clã.
* **`/consultar`** `nick` `servidor`: O Radar Olheiro Global. Serve para pesquisar a posição de qualquer personagem na Zenit.

---

### ⚔️ 2. Caçada, Bosses & Forja
* **`/bossatual`**: Lista todos os Bosses Especiais previstos para nascer na **hora atual** exata.
* **`/timeboss`**: Envia no canal oficial o painel com os minutos dinâmicos (Alfa a Zeta) do dia, equipado com botão interativo.
* **`/avisar`** `boss`: Ativa um despertador pessoal para o Boss escolhido (via DM 10 min antes).
* **`/drop`** `item` ou `monstro`: Abre a enciclopédia interativa (autocompletar em RAM) para descobrir espólios raros, itens Abissais, Verthex, etc.
* **`/sheltons`** `nivel`: Retorna a lista oficial de Sheltoms (Fadeo a Veritas), chance de falha, nível requerido e custo adicional para o nível de Aging escolhido (`1` a `25`).

---

### ⚙️ 3. Comandos da Administração (Apenas Líderes)
* **`/config`** `canal` `servidor` `level_cap`: Estabelece a configuração do bot no servidor e sincroniza a base de Bosses.
* **`/configautorole`** `ativo` `cargo_membro` `alterar_apelido` `criar_cargos`: Ativa ou desativa o Auto-Role, vincula o cargo oficial de Membro do clã (dispensado para quem já tem permissões de Staff), audita os cargos de 11 Classes, 5 Tiers e Separadores (#0f0e0e), configura apelidos `[SIGLA] Nick` e, com `criar_cargos: Sim`, abre uma prévia detalhada com botão para criar itens ausentes com permissões limpas.
* **`/configchaos`** `canal` `antecedencia` `ativo`: Configura o canal e a antecedência (1 a 180 min antes das 21h00) do chamado semanal da **Chaos Arena** às sextas-feiras com `@everyone`.
* **`/levelcap`** `cap`: Atualiza rapidamente o Nível Máximo do servidor para recalibrar as barras de progresso do clã.
* **`/configdrops`**: Injeta e popula a base de dados interna do bot com o bestiário e itens originais do Priston Tale (Módulo Enciclopédia).
* **`/status`** e **`/ajuda`**: Exibe diagnóstico do servidor, status do Auto-Role e Chaos Arena, cache em RAM, uptime, Ping da API e manual de comandos rápidos.

---

## 💡 Dica de Ouro: Botões Interativos!

Você não precisa digitar comandos repetidamente! Os painéis gerados pelo **PristonForge** possuem botões inteligentes logo abaixo das mensagens para facilitar a sua *gameplay*:

* **`🔄 Atualizar Dados`** *(no `/perfil`)*: Recalcula seu nível, posição no ranking oficial e atualiza seu cargo de Tier automaticamente.
* **`🔄 Atualizar Painel (Local)`** *(no `/topclan`)*: Atualiza a tabela do Top 10 instantaneamente com os últimos níveis registrados pelos membros.
* **`⏰ Ver Boss da Hora`** *(no `/timeboss` e no post automático diário)*: Exibe de forma privada para você quais Bosses nascem naquela hora exata, sem poluir o chat do clã!
* **`◀️ / ▶️ Aging Anterior e Próximo`** *(no `/sheltons`)*: Navega diretamente pelos níveis de Aging do +1 ao +25 na mesma mensagem.
* **`🔨 Confirmar e Criar Cargos`** *(no `/configautorole`)*: Cria em lote todos os separadores (#0f0e0e), cargos de Classe e Tier ausentes no servidor sem exigir comandos extras.

---

## 🛡️ Base de Bosses Oficial

Lista de Bosses Especiais integrada no núcleo do bot de acordo com a **Wiki Oficial do Priston Tale Brasil**:

| 👑 Boss Especial | ⭐ Nível | 🗺️ Mapa Oficial | ⏰ Janelas de Horário (Time Boss) |
| :--- | :---: | :--- | :--- |
| **Babel (I1 e I2)** | `105` | EFC / Coração de Perum | `Múltiplos Diários` |
| **Fúria** | `105` | Templo Maldito - 3º Andar | `02:xx, 05:xx, 08:xx, 11:xx, 14:xx, 17:xx, 20:xx, 23:xx` |
| **Valento** | `110` | Vale Gallubia | `01:xx, 05:xx, 09:xx, 13:xx, 17:xx, 21:xx` |
| **Kelvezu** | `115` | Covil do Kelvezu | `01:xx, 07:xx, 13:xx, 19:xx` |
| **Mokova** | `120` | Templo Perdido | `02:xx, 08:xx, 14:xx, 20:xx` |
| **Shy** | `125` | Torre Sem Fim - 3º Andar | `07:xx, 15:xx, 23:xx` |
| **Tulla** | `130` | Mina de Gelo - 1º Andar | `04:xx, 12:xx, 20:xx` |
| **Draxos** | `135` | Laboratório Secreto | `09:xx, 19:xx` |
| **Greedy** | `140` | Arma Antiga | `10:xx, 21:xx` |
| **Espectro do Midranda** | `150` | Estrada Sombria | `11:xx, 19:xx` |
| **Dragão de Snowstorm** | `160` | Abismo do Mar Congelado | `11:xx, 22:xx` |
| **Midranda Ressurgido** | `180` | Santuário do Abismo | `19:xx` |
| **Dama Flamejante** | `190` | Coração de Fogo | `22:xx, 23:xx` |

---

<div align="center">
  <h3>Pronto para elevar o nível do seu clã?</h3>
  <p>Instale o <strong>PristonForge</strong> agora mesmo e domine os mapas do BPT!</p>

  [![Convidar PristonForge](https://img.shields.io/badge/🔥_Convidar_PristonForge_para_o_Servidor-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.com/oauth2/authorize?client_id=1493293459514331326&permissions=8&integration_type=0&scope=bot+applications.commands)

  <br><br>
  Desenvolvido por <strong>fromacedo</strong><br>
  <sub>&copy; 2026 PristonForge. Todos os direitos reservados.</sub>
</div>
