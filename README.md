# Bruce Veiga

**Desenvolvedor de sistemas para operações: das regras do negócio ao sistema no ar, com IA no processo.**

Construo sistemas web para problemas reais de operação. Levanto as regras com quem vai usar, escrevo os critérios de aceite antes do código, modelo o banco com as permissões no servidor, faço as telas para celular e computador, testo e coloco no ar. Tenho mais de 15 anos em risco no transporte de cargas, e é de lá que vêm muitos dos problemas que resolvo.

## Projetos

| Projeto | O que é | Estado |
|---|---|---|
| [Registro e fechamento de acionamentos](https://github.com/BruceVeiga/registro-e-fechamento-de-acionamentos) | Registro numerado de todo acionamento de pronta resposta, do pedido ao fechamento do mês por cliente | Pronto, em teste com dados fictícios |
| [Registro de estudos e portfólio para famílias](https://github.com/BruceVeiga/registro-de-estudos-e-portfolio) | App de registro e portfólio de homeschool, com permissões finas entre família e tutor | Em uso pela minha família |
| [Gerador de sites para pequenos negócios](https://github.com/BruceVeiga/gerador-de-sites-em-massa) | Uma planilha de negócios vira um site publicado para cada um | 98 sites no ar como prévia |
| [Controle de vendas e briefing para uma agência de sites](https://github.com/BruceVeiga/controle-de-vendas-e-briefing) | Funil de vendas pelo WhatsApp, proposta, briefing por link e cobrança | Pronto para o primeiro contato |
| [Jogo de tarefas da casa](https://github.com/BruceVeiga/jogo-de-tarefas-da-casa) | Corrida de barco em que as tarefas de casa são o vento | Protótipo jogável |

## Com o que eu construo

React e TypeScript, Supabase com PostgreSQL (regras de acesso no banco, perfis por função), Cloudflare Workers, Pages e R2, Vitest e Playwright, e verificação automática em todo envio de código.

## O que eu cuido num sistema

- **Dinheiro calculado em decimal exato**, arredondado ao centavo, nunca em ponto flutuante.
- **Permissão no servidor, provada por teste.** Se a tela esconde mas o banco entrega, não está protegido.
- **Histórico que não se reescreve calado.** O que foi registrado não some, nem direto no banco.
- **Critério de aceite escrito antes do código.** E teste que precisa falhar quando a regra é quebrada de propósito.
- **Estado honesto.** Prefiro listar o que falta a esconder.
