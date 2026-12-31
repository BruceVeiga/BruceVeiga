# Oi, eu sou o Bruce 👋

**Desenvolvedor de sistemas para operações · IA aplicada ao desenvolvimento**

Antes do código, foram 15 anos em operação de risco, monitoramento de frota e sinistros de carga, e é de lá que vêm os problemas que resolvo. Construo sistemas web para problemas reais de operação. Levanto as regras com quem vai usar, escrevo os critérios de aceite antes do código, modelo o banco com as permissões no servidor, faço as telas para celular e computador, testo e coloco no ar. Os projetos daqui nasceram de problemas que eu conheço por dentro: cobrança que se perdia em grupos de WhatsApp, o registro do ensino em casa, a venda de sites para pequenos negócios.

Desenvolvo com agentes de IA, seguindo um guia próprio de boas práticas: regra escrita antes do código, teste que precisa falhar quando a regra é quebrada e verificação automática em todo envio.

- 🔭 Construindo um **sistema de registro e fechamento de acionamentos** para pronta resposta
- 🌱 Aprofundando em **agentes de IA no desenvolvimento**, **PostgreSQL com permissões no banco** e **Cloudflare**
- 💬 Pode falar comigo sobre sistemas para operações, transporte de cargas e IA no desenvolvimento
- 📫 [LinkedIn](https://www.linkedin.com/in/bruceveiga/) · w.v.bruce@gmail.com · Itajaí, SC

---

## Projetos

### [Registro e fechamento de acionamentos](https://github.com/BruceVeiga/registro-e-fechamento-de-acionamentos)

Sistema para uma empresa de pronta resposta registrar todo acionamento na hora em que chega e levá-lo até o fechamento do mês, sem perder cobrança.

- **Numeração sem buraco:** número sequencial na mesma transação da abertura; 50 aberturas ao mesmo tempo dão 50 números seguidos.
- **Permissão no banco:** três perfis, tabelas fechadas e 102 funções que conferem quem chama. Um teste percorre todas como cada perfil com um preço marcado que nunca pode aparecer.
- **Fechamento por cliente:** guarda uma cópia das linhas, dos preços e do total, e sai em PDF e Excel da mesma fonte.
- **Equipe de pronta resposta em campo sem login:** link de 3 dias, só daquele acionamento, para mandar notas e fotos pelo celular.
- **Nada se apaga:** gatilhos no banco recusam excluir as tabelas principais, e o histórico não aceita nem alteração.
- **Qualidade:** 683 testes automáticos e análise de segurança em todo envio.

`React` `TypeScript` `Supabase` `PostgreSQL` `Cloudflare Workers` `Vitest` `Playwright` `Semgrep`

### [Registro de estudos e portfólio para famílias](https://github.com/BruceVeiga/registro-de-estudos-e-portfolio)

App instalável para a família registrar o ensino em casa em menos de um minuto e gerar o portfólio em PDF, com uma regra no centro: o tutor vê só o que um tutor deve ver.

- **Acesso por família e por matéria no banco:** responsável vê tudo; tutor, só as matérias e os alunos dele, sem data de nascimento nem gastos.
- **Funciona sem internet:** o id do registro nasce no aparelho, e reenviar a fila nunca duplica.
- **BNCC:** 1.397 habilidades carregadas do PDF oficial do MEC, com sugestões por regra, sem IA.
- **Arquivos guardados por conteúdo**, uma vez só, com limite de espaço por família.
- **Cópia diária** do banco e dos arquivos para outro provedor, com restauração testada a cada envio.
- **Qualidade:** 609 testes do app e 473 conferências de acesso no banco.

`React` `TypeScript` `PWA` `Supabase` `PostgreSQL` `Cloudflare Pages` `Cloudflare R2` `jsPDF`

### [Agência de sites: prospecção, criação e cliente mensal](https://github.com/BruceVeiga/agencia-para-pequenos-negocios)

Uma agência de uma pessoa só, montada como produto: a IA monta a lista de negócios a procurar, cada um ganha um site pronto, e um quadro de vendas leva cada negócio do primeiro contato ao cliente mensal.

- **Lista de prospecção com IA:** a partir de ramos e bairros escolhidos, 100 negócios sem site funcional na lista, 98 com prévia no ar, com contatos, nota no Google e mensagem de abordagem própria.
- **Gerador de sites:** um arquivo de dados e um comando por site; 98 prévias no ar, cada uma com tema, cores e texto próprios.
- **Publicação por pasta:** cada site publica sozinho quando a pasta dele muda.
- **Imagem do site inteiro** em colunas, para mostrar a prévia pelo celular.
- **Funil de 8 etapas** com a tela do dia, mensagens prontas que abrem o WhatsApp e proposta calculada.
- **Briefing por link** com consulta de domínio .br, e cobrança mensal com aviso de atraso.

`Python` `HTML` `CSS` `JavaScript` `Cloudflare Workers` `Cloudflare Pages` `Cloudflare D1`

### [Jogo de tarefas da casa](https://github.com/BruceVeiga/jogo-de-tarefas-da-casa)

Jogo de corrida no celular contra a procrastinação nas tarefas de casa: a ronda do dia é o vento do barco, e um rival avança toda noite, um pouco mais quando a ronda não foi feita.

- **Peso das tarefas:** metade do vento vem das tarefas que mais ficam para depois, e o bônus da tarefa adiada do dia só entra quando há vento. Fazer só as fáceis não leva o barco longe.
- **Sem castigo:** um dia ruim não tira nada do que foi conquistado, e a vantagem do rival tem teto, para a corrida nunca parecer perdida.
- **Regras numa função pura:** 12 constantes num arquivo só, e a corrida é refeita do zero a partir dos dias marcados, o que permite corrigir o dia de ontem.
- **Calibrado por simulação:** 60 temporadas sorteadas por perfil de uso. Com 80% da ronda e três tarefas adiadas por semana, a mediana até o porto é de 31 dias; quem pula as tarefas mais pesadas não chega nem em 120.
- **Progresso guardado** no banco da página, com cópia no aparelho se a conexão cair, e arte em SVG desenhada no próprio código.

`JavaScript` `SVG` `Playwright`

---

## O que eu cuido num sistema

- **Dinheiro calculado em decimal exato**, arredondado ao centavo, nunca em ponto flutuante.
- **Permissão no servidor, provada por teste.** Se a tela esconde mas o banco entrega, não está protegido.
- **Histórico que não se reescreve calado.** O que foi registrado não some, nem direto no banco.
- **Critério de aceite escrito antes do código.** E teste que precisa falhar quando a regra é quebrada de propósito.
- **Estado honesto.** Prefiro listar o que falta a esconder.

Os códigos são privados, porque guardam regras e dados de quem usa. Cada projeto tem uma página de apresentação, e mostro o sistema funcionando em conversa.
