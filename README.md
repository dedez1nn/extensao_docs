<p align="center"><img src="extensao/icons/icone-128.png" width="96" height="96" alt="Ícone do Gerador de Documentos"></p>

<h1 align="center">Gerador de Documentos</h1>

<p align="center">Extensão que gera <b>CPF, RG, CNPJ e Inscrição Estadual</b> válidos e fictícios para testes de software,<br>com sugestão de preenchimento nos campos do site.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Manifest-V3-4285F4?logo=googlechrome&logoColor=white">
  <img src="https://img.shields.io/badge/Firefox-compat%C3%ADvel-FF7139?logo=firefoxbrowser&logoColor=white">
  <img src="https://img.shields.io/badge/IE-27%20UFs%20validadas-2EA44F">
  <img src="https://img.shields.io/badge/sem%20rede-100%25%20local-555555">
  <img src="https://img.shields.io/badge/licen%C3%A7a-MIT-blue">
</p>

<table><tr>
<td width="40%"><img src="docs/img/popup.png" alt="Popup com os documentos gerados"></td>
<td width="60%"><img src="docs/img/autofill.png" alt="Sugestão de preenchimento num campo de CPF"></td>
</tr></table>

## Por que existe

Muito cadastro simples pede CPF ou CNPJ sem necessidade. Esta extensão gera números com formato e dígitos verificadores
válidos, mas aleatórios, sem vínculo com pessoas ou empresas reais, para:

- testar formulários e sistemas sem expor dados reais;
- não entregar dado sensível a cadastros de origem duvidosa;
- povoar bancos de teste e homologação com dados plausíveis.

## Funcionalidades

- CPF, RG, CNPJ e IE dos 27 estados, com os algoritmos de IE validados contra a biblioteca [`inscricao-estadual`](https://github.com/Printi/inscricao-estadual).
- Sugestão de preenchimento no estilo de gerenciador de senhas ao focar um campo de documento.
- Tema claro, escuro ou automático.
- Opções: liga e desliga a sugestão por tipo de documento, escolhe o estado da IE e esconde itens do menu.

## Instalação

**Chrome e Edge:** `chrome://extensions` › Modo do desenvolvedor › Carregar sem compactação › pasta `extensao/`.

**Firefox:** `about:debugging#/runtime/this-firefox` › Carregar extensão temporária › `extensao/manifest.json`.

Nenhuma configuração, chave ou chamada de rede: tudo roda dentro da extensão.
