# Caixa & Comanda

Sistema de gestão de pedidos para restaurante (caixa e comanda), feito como projeto acadêmico em 2024.

**Stack:** C#, ASP.NET Core (.NET 6) MVC, Razor, MySQL, SASS.

Desenvolvido por mim, do banco à interface. Colegas do grupo contribuíram com dados de teste e imagens.

## Demonstração

- Versão estática no Vercel: a pasta `web/` converte as telas Razor em HTML, com os dados simulados no navegador, porque o projeto original depende de um MySQL local.
- Vídeo e mais detalhes no meu portfólio: https://frezdev.com.br/estante/

## Problemas conhecidos

Foi meu primeiro sistema completo em ASP.NET e hoje eu não repetiria algumas decisões:

- consultas SQL montadas por concatenação de texto (vulnerável a SQL injection);
- senhas gravadas sem hash;
- autenticação por cookie não assinado;
- ausência de injeção de dependência.

Uma reescrita com Entity Framework Core e ASP.NET Core Identity está em andamento.

## Como rodar

Requer .NET 6 e MySQL. Importe os scripts de `DadosBanco/` e ajuste a connection string em `CaixaComanda/appsettings.json`.
