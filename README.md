# Solaris — Energia Solar

Projeto web educativo e interativo sobre energia solar, tecnologias fotovoltaicas, sustentabilidade e aplicações no Brasil.

**Site publicado:** [Acesse o Solaris](https://mateussiva989-design.github.io/projeto-solaris/)

## Capturas

![Página inicial do Solaris em viewport compacto](docs/screenshots/home.png)

![Simulador interativo de geração solar](docs/screenshots/simulador.png)

## O projeto

A Solaris reúne conteúdo explicativo e interações para apresentar energia solar. A página inclui navegação por temas, carrossel, comparação de sistemas, simulador didático de geração, dados de referência do Brasil e formulário de contato.

## Recursos

- Layout responsivo com modo claro e escuro.
- Carrossel com navegação e pausa.
- Simulador com controles de irradiação, temperatura, sombreamento, orientação, sujeira e eficiência.
- Gráfico histórico de energia solar no Brasil, com dados de referência locais quando a API não responde.
- Área administrativa separada para conteúdo e mensagens; depende da integração Supabase.

## Tecnologias

- HTML5 semântico
- CSS3
- JavaScript
- Supabase para autenticação e acesso a dados
- GitHub Actions e GitHub Pages para publicação

## Executar localmente

Não há etapa de build. Com Python 3 instalado, execute na raiz do repositório:

```powershell
py -m http.server 8000
```

Em macOS ou Linux, use `python3 -m http.server 8000`. Depois abra <http://localhost:8000>.

## Estrutura

```text
projeto-solaris/
├── .github/
│   └── workflows/
│       ├── quality.yml
│       └── static.yml
├── .gitignore
├── admin/
│   ├── admin.css
│   ├── admin.js
│   └── index.html
├── docs/
│   └── screenshots/
│       ├── home.png
│       └── simulador.png
├── imagens/             Imagens e identidade visual
├── index.html
├── README.md
├── script.js
└── style.css
```

## Conceitos demonstrados

- Estruturação semântica e recursos de acessibilidade em HTML.
- Layout responsivo, temas claro/escuro e componentes em CSS.
- Interações e estado no navegador com JavaScript.
- Consultas e autenticação Supabase previstas na aplicação; a conexão atual ainda precisa ser validada.

## Status da integração

O site está publicado no GitHub Pages e o conteúdo estático permanece acessível. Durante a configuração, o endpoint Supabase apresentou erro de resolução DNS (`ERR_NAME_NOT_RESOLVED`). Os dados de referência têm fallback local; formulário, analytics e painel administrativo dependem do Supabase e podem não responder até a conexão normalizar. A saúde do backend ainda não foi confirmada.

## Sobre o autor

Ingressarei na graduação em Engenharia de Software em 2027. Este repositório faz parte do meu portfólio para estágios em TI.

## Segurança

A chave `publishable` usada no navegador é pública por definição e deve estar protegida por políticas RLS no Supabase. Chaves secretas e `service_role` não devem ser publicadas no cliente.

---

Desenvolvido por **Mateus Nolasco Silva**.