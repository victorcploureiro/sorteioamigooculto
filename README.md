# 🎁 Amigo Oculto da Família • Sorteio Circular PWA



Um Progressive Web App (PWA) 100% gratuito, online e responsivo desenvolvido em arquivo único (`index.html`) para organizar o Amigo Oculto da família sem burocracia, com envio direto pelo WhatsApp, privacidade garantida e dicas de presentes sincronizadas com uma Planilha do Google.



🌐 **Acesse online:** [https://victorcploureiro.github.io/sorteioamigooculto/](https://victorcploureiro.github.io/sorteioamigooculto/)



---



## 🌟 Principais Funcionalidades



* **Regra de Ouro (Ciclo Único Garantido):** Utiliza um algoritmo de **Ciclo Hamiltoniano Aleatório** (embaralhamento Fisher-Yates com entropia criptográfica `crypto.getRandomValues` + encadeamento sequencial $A \rightarrow B \rightarrow C \rightarrow D \rightarrow A$). É matematicamente impossível formar dois núcleos isolados ou alguém tirar a si mesmo.

* **Separação de Perfis (Admin vs. Participante):**

  * **Admin (Organizador):** Acesso ao painel completo de cadastro, geração do sorteio, envio de links, limpeza total (local e na planilha) e um **Painel de Auditoria Mestre** (protegido por PIN opcional) caso algum familiar perca o link.

  * **Participante (Familiares):** Ao abrir o link recebido no WhatsApp (`#s=...`), o sistema entra em **Modo Participante Restrito**, exibindo apenas o cartão interativo com o resultado individual, a lista geral em ordem alfabética e o campo de sugestão de presente.

* **Envio Otimizado via WhatsApp + Controle de Status:** Permite cadastrar o número de WhatsApp (com DDD) de cada familiar para abrir a conversa direta (`wa.me`) com uma mensagem curta e o link secreto em evidência, além de marcar visualmente quem já recebeu (**Enviado**).

* **Brincadeira do Mascote / Caçula (`e Dante`):** Campo opcional no painel do Admin que adiciona um selo especial (por padrão, *"e Dante"*) ao cartão de revelação de todos os participantes, garantindo que o caçula da família seja lembrado por todos sem interferir no ciclo principal.

* **Lista Geral & Dicas de Presente via Google Sheets:** Cada participante pode escrever o que gostaria de ganhar no campo *"Minha Sugestão de Presente"*. A dica é salva automaticamente em uma Planilha do Google (criada e gerenciada pelo `Code.gs`) e exibida na lista geral (em ordem alfabética) para todos os familiares, sem revelar quem tirou quem.

* **Limpeza Sincronizada:** Ao clicar em **Limpar tudo** no painel Admin, o sistema zera tanto a lista local do navegador quanto os registros da aba `Banco_Dados` na Planilha Google (mantendo o cabeçalho intacto).

* **PWA Instalável:** Pode ser adicionado à tela inicial do celular (Android e iOS) como um aplicativo nativo através do menu do navegador.



---



## 📋 Como Usar no Dia do Sorteio



1. Acesse o painel principal em **[victorcploureiro.github.io/sorteioamigooculto](https://victorcploureiro.github.io/sorteioamigooculto/)** (você entrará automaticamente como **Admin**).

2. Preencha o **Nome do Evento**, o **Valor Sugerido**, um **PIN de Auditoria** opcional (para não estragar sua própria surpresa), o campo **Mascote / Caçula** e confira a **URL da Planilha Google**.

3. Adicione **todos os participantes** (com o WhatsApp opcional com DDD) — **lembre-se de incluir o seu próprio nome na lista** caso você também vá participar do sorteio (mínimo de 3 pessoas).

4. Clique em **Sortear Amigo Oculto**.

5. Clique no botão **Enviar / WhatsApp** ao lado de cada nome para disparar o link secreto individual para cada familiar (inclusive o seu!).



---



## 🛠️ Tecnologias Utilizadas



* **HTML5 & JavaScript (ES6+):** Arquitetura *Single-File* (`index.html`) com codificação Base64 URL-Safe para transporte seguro dos pares na âncora da URL (`#s=`).

* **Tailwind CSS:** Estilização responsiva e moderna.

* **Phosphor Icons & Canvas Confetti:** Ícones e animação interativa na revelação do cartão.

* **Google Sheets + Google Apps Script (`Code.gs`):** Backend gratuito em planilha com auto-setup (`configurarPlanilhaAutomatica`) para armazenamento, leitura e limpeza das sugestões de presentes.

* **GitHub Pages:** Hospedagem estática gratuita e com HTTPS nativo.
