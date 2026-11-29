# Mundo News

Portal de notícias do Brasil e do mundo para quem acompanha os fatos, o contexto e a opinião no mesmo lugar.

🌐 **Site:** [https://mundo-news-live.vercel.app/](https://mundo-news-live.vercel.app/)  
📂 **Repositório:** [github.com/JorgeRamalho/MundoNews](https://github.com/JorgeRamalho/MundoNews)

## Sobre

O Mundo News é um portal jornalístico com o lema “A verdade em primeiro lugar”. Reúne reportagens do Brasil e do mundo, seções de opinião, esporte e artigos, e traz na mesma página o que uma redação digital costuma separar: urgentes, busca, cotações e dados úteis para o leitor.

## Funcionalidades

- Página inicial com matéria em destaque, últimas notícias e blocos do editorial
- Seções Brasil, Mundo, Opinião, Esporte e Artigos, com página própria para cada matéria
- Faixa de notícias urgentes
- Busca por título, resumo, autor e tags
- Cotações do Ibovespa, do dólar comercial e do dólar turismo
- Previsão do tempo, esporte e horóscopo na coluna lateral
- Tema claro ou escuro, conforme a preferência salva no navegador
- Interface em português, inglês e espanhol
- Inscrição na newsletter guardada no navegador
- Comentários com Giscus quando as variáveis de ambiente estão definidas
- Feed RSS, sitemap e metadados para buscadores gerados no build
- Matérias estáticas, com sincronização opcional a partir do Sanity ou do Contentful

## Tecnologias

- HTML, CSS e JavaScript
- React e TypeScript
- Vite
- React Router
- i18next
- react-helmet-async
- Node.js, nos scripts de desenvolvimento e de build
- Playwright, nos testes de ponta a ponta
- Sanity e Contentful, como CMS opcional

## Como executar

É preciso ter Node.js e npm instalados.

```bash
git clone https://github.com/JorgeRamalho/MundoNews.git
cd MundoNews
npm install
npm run dev
```

O aplicativo abre em `http://localhost:5173`.

`npm run build` gera a versão de produção na pasta `dist`. `npm run preview` publica essa versão em `http://localhost:4173`. `npm test` executa os testes com Playwright.

## Estrutura do projeto

A pasta `docs/` traz auditoria, mapa da estrutura e notas de organização.

| Pasta ou arquivo | Função |
| --- | --- |
| `html5/index.html` | Entrada do site no Vite |
| `src/` | Código-fonte da aplicação |
| `public/` | Arquivos estáticos, feed RSS e sitemap |
| `docs/` | Documentação extra |
| `tests/` | Testes de ponta a ponta |

## Autor

**Jorge R. Barbosa**  
💼 LinkedIn: [jorge-ramalho-barbosa-aabb0417b](https://www.linkedin.com/in/jorge-ramalho-barbosa-aabb0417b/)  
👾 GitHub: [JorgeRamalho](https://github.com/JorgeRamalho)  
☎️ Contato: (41) 99143-4153

## Licença

Este projeto está sob a licença MIT.
