# Solaris — Energia Solar

Projeto web feito por mim e meus colegas como projeto final do 3 ano em ADS, um projeto educativo e interativo sobre energia solar, tecnologia e sustentabilidade.

A Solaris reúne conteúdos explicativos e recursos de navegação para apresentar como a energia solar funciona, suas tecnologias, aplicações no Brasil e possibilidades profissionais relacionadas ao setor, uma empresa Fictícia criada pelos terceiros anos tecnicos de ADS E ADM

## Site publicado

[Acesse o site Solaris](https://mateussiva989-design.github.io/projeto-solaris/)

## Visão geral

O projeto foi desenvolvido como uma experiência digital responsiva, com identidade visual própria e organização em páginas e componentes.

### Recursos presentes

- Página principal com apresentação do projeto.
- Navegação por seções temáticas.
- Carrossel de conteúdo.
- Alternância entre tema claro e escuro.
- Conteúdos sobre energia solar, tecnologias, sistemas, sustentabilidade, aplicações e profissões.
- Área administrativa separada, com autenticação via Supabase e operações protegidas por políticas de acesso no banco de dados.

## Tecnologias

- HTML5
- CSS3
- JavaScript
- Supabase (autenticação e integração com dados)

## Estrutura do projeto

```text
projeto-solaris/
├── index.html
├── style.css
├── script.js
├── admin/
│   ├── index.html
│   ├── admin.css
│   └── admin.js
└── imagens/
    └── arquivos visuais do projeto
```

## Como visualizar

1. Acesse o repositório e abra o arquivo `index.html`, ou clone o projeto:
   ```bash
   git clone https://github.com/mateussiva989-design/projeto-solaris.git
   cd projeto-solaris
   ```
2. Abra `index.html` no navegador. Para uma experiência local mais consistente, utilize uma extensão/servidor de desenvolvimento que sirva os arquivos pela web.

## Segurança

A pasta `admin/` contém a interface de administração. O acesso administrativo depende da autenticação e das regras de segurança configuradas no Supabase. A chave publishable usada no cliente não deve ser confundida com uma chave secreta; chaves secretas ou `service_role` nunca devem ser publicadas no navegador. Não compartilhe credenciais de administrador.

## Objetivo do projeto

Explorar o desenvolvimento de uma aplicação web com estruturação de conteúdo, interface responsiva, interações em JavaScript e integração com um serviço de backend.

---

Desenvolvido por **Mateus Nolasco Silva**.

[Ver repositório no GitHub](https://github.com/mateussiva989-design/projeto-solaris)
