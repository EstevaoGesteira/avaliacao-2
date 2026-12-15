# Köhler Solutions

Site institucional de uma empresa fictícia de infraestrutura de TI (nuvem, servidores e redes), desenvolvido com HTML5, CSS e Bootstrap.

Projeto da avaliação final (MF) da UC **Desenvolver Aplicações Front-end para Web**, curso de **Programação em Python**, unidade Nova Iguaçu. Instrutor: Victor Luciano Condack Pereira Pinto.

## 1. Planejamento

### 1.1 Cliente

| Item | Descrição |
| --- | --- |
| Segmento | Prestador de serviços de tecnologia da informação: nuvem, servidores e redes |
| Nome (fictício) | Köhler Solutions |
| Público-alvo | Pequenas e médias empresas, como comércios, escritórios, clínicas e médias corporações, que precisam de infraestrutura de TI confiável e não têm equipe técnica própria |
| Objetivo do site | Apresentar os serviços, transmitir confiança e levar o visitante a solicitar um orçamento |

### 1.2 Mapa do site

O site tem 4 páginas. O menu (navbar) e o rodapé aparecem em todas elas e levam às demais.

```
index.html (Início)
├── #servicos          âncora dos três serviços, na própria página
├── sobre.html         empresa, missão, trajetória e portfólio
├── contato.html       canais, horários, mapa, perguntas frequentes
│   └── #orcamento     seção com o botão que abre o formulário de orçamento
└── login.html         área do cliente
    ├── #login         cartão de login
    └── #cadastro      cartão de cadastro
```

| Página | Arquivo | Conteúdo principal |
| --- | --- | --- |
| Início | `index.html` | Capa, três serviços, diferenciais, processo de trabalho, indicadores e chamada para orçamento |
| Sobre | `sobre.html` | Quem somos, missão/visão/valores, linha do tempo, indicadores e portfólio de projetos |
| Contato | `contato.html` | E-mail, telefone e WhatsApp, horário de atendimento, mapa, perguntas frequentes e formulário de orçamento (modal) |
| Login | `login.html` | Formulários de login e de cadastro |

Ligações entre as páginas:

- O logotipo leva sempre ao início.
- O menu tem Início, Serviços (âncora `index.html#servicos`), Sobre e Contato.
- Os botões **Entrar** e **Cadastre-se** do menu levam a `login.html#login` e `login.html#cadastro`.
- Os botões **Solicitar orçamento** levam a `contato.html#orcamento`.
- O rodapé repete a navegação e traz e-mail (`mailto:`), telefone (`tel:`) e WhatsApp (link externo).

### 1.3 Wireframe da página inicial

Esboço da versão para computador. No celular as colunas passam a ficar empilhadas e o menu vira um botão recolhível.

```
+------------------------------------------------------------------------------+
| [Köhler Solutions]  Início  Serviços  Sobre  Contato   [Entrar] [Cadastre-se]|
+------------------------------------------------------------------------------+
|   HERO (foto de data center com camada azul-marinho)                         |
|   Nuvem, servidores e redes para o seu negócio não parar                     |
|   texto de apoio                                                             |
|   [Solicitar orçamento]  [Conheça os serviços]                               |
+------------------------------------------------------------------------------+
|   SERVIÇOS (âncora #servicos)                                                |
|   +--------------+    +--------------+    +--------------+                   |
|   | foto         |    | foto         |    | foto         |                   |
|   | Nuvem        |    | Servidores   |    | Redes        |                   |
|   | texto + lista|    | texto + lista|    | texto + lista|                   |
|   +--------------+    +--------------+    +--------------+                   |
+------------------------------------------------------------------------------+
|   +-------------------+   POR QUE ESCOLHER A KÖHLER                          |
|   | foto (cabos)      |   4 diferenciais em lista                            |
|   +-------------------+                                                      |
+------------------------------------------------------------------------------+
|   COMO TRABALHAMOS:  1 Diagnóstico | 2 Projeto | 3 Implantação | 4 Suporte   |
+------------------------------------------------------------------------------+
|   FAIXA AZUL-MARINHO:   150+ projetos | 98% | 24/7 | 8 anos                  |
+------------------------------------------------------------------------------+
|   CHAMADA FINAL (fundo azul-céu):  [Solicitar orçamento]                     |
+------------------------------------------------------------------------------+
|   RODAPÉ: marca | navegação | contato | atendimento | créditos da equipe     |
+------------------------------------------------------------------------------+
```

### 1.4 Identidade visual

**Cores da marca**

| Cor | Hex | Uso |
| --- | --- | --- |
| Azul-marinho | `#06152b` | Menu, capas, faixa de indicadores e rodapé |
| Azul principal | `#1e6fdd` | Botões, links e detalhes de destaque |
| Azul-céu | `#d9f3f7` | Fundo da chamada final de cada página |

Cores de apoio: `#f3f8fd` (fundo das páginas), `#0b2447` (títulos), `#1b2a41` (texto) e `#79b8ff` (destaques sobre fundo escuro). As cores ficam centralizadas em variáveis no início do CSS.

**Fontes** (Google Fonts)

- **Sora**: títulos e logotipo.
- **Public Sans**: textos e formulários.

## 2. Tecnologias

- HTML5 semântico (`header`, `nav`, `main`, `section`, `article`, `address`, `footer`)
- CSS3 em uma única folha de estilos
- Bootstrap 5.3.9 pelo CDN jsDelivr, carregado antes do CSS próprio. Dele vêm a navbar responsiva, o modal, o acordeão, a classe `ratio` do mapa e utilitários de espaçamento e tipografia. O CSS próprio cuida do tema e do layout em grade das seções.
- Sem JavaScript próprio. O único script é o do próprio Bootstrap, que faz o menu, o modal e o acordeão funcionarem.

## 3. Estrutura de pastas

```
avaliacao-2/
├── index.html
├── sobre.html
├── contato.html
├── login.html
├── README.md
├── styles/
│   └── main.css
└── media/
    ├── datacenter.webp
    ├── linhas-azuis.jpg
    ├── nuvem.jpg
    ├── servidores.jpg
    ├── redes.jpg
    ├── cabos-fibra.jpg
    ├── projeto-nuvem.jpg
    └── projeto-rede.jpg
```

Nomes de arquivos em minúsculas, sem espaços e sem acentos.

### Imagens e mídia

| Arquivo | Onde aparece |
| --- | --- |
| `datacenter.webp` | Capa da página inicial e projeto Aurora (Sobre) |
| `linhas-azuis.jpg` | Capa das páginas Sobre, Contato e Login |
| `nuvem.jpg`, `servidores.jpg`, `redes.jpg` | Cartões de serviços (Início) |
| `cabos-fibra.jpg` | Seção "Por que escolher a Köhler" (Início) |
| `projeto-nuvem.jpg`, `projeto-rede.jpg` | Portfólio (Sobre) |

Todas as imagens têm texto alternativo (`alt`) descritivo. A página de contato incorpora um mapa do Google Maps (iframe com `title`) que mostra o Senac Nova Iguaçu, sem reprodução automática de mídia.

## 4. Formulários e integração com o back-end

O site tem três formulários:

- **Orçamento** (modal em `contato.html`): dados da empresa, do responsável e descrição do serviço, organizados em `fieldset` e `legend`.
- **Login** e **Cadastro** (`login.html`).

Todos os campos têm `name` e `label` ligado pelo atributo `for`, e usam `required` e tipos adequados (`email`, `tel`, `url`, `password`).

**Método previsto na integração: POST.** Os formulários enviam dados pessoais e de empresa (CNPJ, e-mail, telefone) e senhas, além de um texto livre longo. Com GET, esses dados iriam na URL: ficariam visíveis na barra de endereço, no histórico do navegador e nos logs do servidor, e a URL ainda teria limite de tamanho. Com POST, os dados vão no corpo da requisição, o que é o adequado para informações pessoais, senhas, textos longos e ações que criam registros no servidor. O GET fica reservado para consultas, como uma busca.

**Estado atual:** ainda não há back-end conectado, então os formulários são demonstrativos. Na integração, o atributo `action` de cada formulário deve apontar para a rota do servidor.

## 5. Como abrir e testar

1. Descompacte o `.zip` e abra `index.html` no navegador, ou use a extensão Live Server do VS Code.
2. É preciso ter internet: Bootstrap, fontes e mapa são carregados de servidores externos.
3. Para testar a responsividade, abra as ferramentas do navegador (F12), ative o modo dispositivo e confira cada página em celular (cerca de 375 px), tablet (cerca de 768 px) e computador (1280 px ou mais).

## 6. Créditos e equipe

- Framework: [Bootstrap](https://getbootstrap.com/) 5.3.9
- Fontes: [Google Fonts](https://fonts.google.com/) (Sora e Public Sans)
- Mapa: Google Maps
- A Köhler Solutions, seus telefones, e-mails e projetos são fictícios e foram criados apenas para fins didáticos.

**Equipe de desenvolvimento:** Estevão, Eduardo, Phellipe, Lucas e Graziele.
