# Dia a Dia — Gerador de QR Code & Conversor PDF

O **Dia a Dia** é um utilitário web pessoal, responsivo e minimalista, projetado para resolver pequenas tarefas do cotidiano de forma rápida e charmosa. Com uma interface limpa e animações fluidas baseadas em um mascote de "Sol", o projeto permite gerar códigos QR e converter imagens ou documentos em arquivos PDF instantaneamente.

## Funcionalidades

* **Gerador de QR Code:** Transforma qualquer link ou texto em um código QR escaneável com opção de download direto em formato `.jpg`.
* **Conversor para PDF:** Transforma arquivos de imagem (`.png`, `.jpg`, `.jpeg`) ou documentos simples em arquivos `.pdf` prontos para salvar.
* **Interface Responsiva:** Design pílula e cards flutuantes otimizados para funcionar perfeitamente em computadores, tablets e celulares.
* **100% Client-Side:** Todo o processamento ocorre direto no navegador do usuário. Sem servidores, sem custos, seguro e ilimitado.

## Tecnologias Utilizadas

O projeto foi construído puramente com tecnologias web nativas e bibliotecas de código aberto:

* **HTML5:** Estruturação semântica e tags de mídia nativas (`<video>`).
* **CSS3:** Estilização moderna, variáveis nativas (`:root`), layouts com Flexbox/Grid e design fluido com `clamp()`. O código de produção foi minificado para máxima performance.
* **JavaScript (Vanilla):** Lógica de manipulação do DOM e controle dos fluxos dos modais.
* **Bibliotecas (CDNs):**
    * [qrcode.js](https://github.com/davidshimjs/qrcodejs) — Para renderização matemática e geração dos códigos QR.
    * [jsPDF](https://github.com/parallax/jsPDF) — Para empacotamento e conversão de arquivos em formato PDF.
    * [Google Fonts](https://fonts.google.com/) — Tipografia elegante utilizando a fonte *Fraunces*.

## Como Executar o Projeto

Como o utilitário é uma aplicação estática (frontend pura), você não precisa instalar nenhuma dependência de servidor!

1. Faça o download ou clone este repositório:
   ```bash
   git clone [https://github.com/seu-usuario/dia-a-dia.git](https://github.com/seu-usuario/dia-a-dia.git)