# 🎁 Amigo Oculto da Família • Sorteio Circular PWA



Um Progressive Web App (PWA) 100% gratuito, online e responsivo desenvolvido em arquivo único (`index.html`) para organizar o Amigo Oculto da família sem burocracia, com envio direto pelo WhatsApp e privacidade garantida.



🌐 **Acesse online:** [https://victorcploureiro.github.io/sorteioamigooculto/](https://victorcploureiro.github.io/sorteioamigooculto/)



---



## 🌟 Principais Funcionalidades



* **Regra de Ouro (Ciclo Único Garantido):** Utiliza um algoritmo de **Ciclo Hamiltoniano Aleatório** (embaralhamento Fisher-Yates com entropia criptográfica `crypto.getRandomValues` + encadeamento sequencial $A \rightarrow B \rightarrow C \rightarrow D \rightarrow A$). É matematicamente impossível formar dois núcleos isolados ou alguém tirar a si mesmo.

* **Separação de Perfis (Admin vs. Participante):**

  * **Admin (Organizador):** Acesso ao painel completo de cadastro, geração do sorteio, envio de links e um **Painel de Auditoria Mestre** (protegido por PIN opcional) caso algum familiar perca o link.

  * **Participante (Familiares):** Ao abrir o link recebido no WhatsApp (`#s=...`), o sistema entra em **Modo Participante Restrito**, exibindo apenas o cartão interativo com o resultado individual, a lista geral em ordem alfabética e o campo de sugestão de presente.

* **Lista Geral & Dicas de Presente ao Vivo:** Cada participante pode escrever o que gostaria de ganhar no campo *"Minha Sugestão de Presente"*. A dica aparece em tempo real na lista geral (em ordem alfabética) para todos os familiares, sem revelar quem tirou quem.

* **PWA Instalável:** Pode ser adicionado à tela inicial do celular (Android e iOS) como um aplicativo nativo.



---



## 📋 Como Usar no Dia do Sorteio



1. Acesse o painel principal em **[victorcploureiro.github.io/sorteioamigooculto](https://victorcploureiro.github.io/sorteioamigooculto/)** (você entrará automaticamente como **Admin**).

2. Preencha o **Nome do Evento**, o **Valor Sugerido** e, se desejar, um **PIN de Auditoria** para não estragar sua própria surpresa.

3. Adicione todos os participantes (mínimo de 3 pessoas) e clique em **Sortear Amigo Oculto**.

4. Clique no botão **WhatsApp** ao lado de cada nome para enviar o link secreto individual para cada familiar.



---



## 🛠️ Tecnologias Utilizadas



* **HTML5 & JavaScript (ES6+):** Arquitetura *Single-File* (`index.html`) com codificação Base64 URL-Safe para transporte seguro dos pares na âncora da URL (`#s=`).

* **Tailwind CSS:** Estilização responsiva e moderna.

* **Phosphor Icons & Canvas Confetti:** Ícones e animação interativa na revelação do cartão.

* **Firebase Firestore:** Sincronização em tempo real das sugestões de presentes entre os participantes.

* **GitHub Pages:** Hospedagem estática gratuita e com HTTPS nativo.