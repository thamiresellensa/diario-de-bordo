---
title: "Pré-release 2 — 18/11/2026"
authors: [como-o-rio]
tags: [pre-release-2]
date: 2026-11-18
---

## Compare como você está se sentindo na preparação desta segunda entrega com a forma como se sentiu na primeira.

Na preparação para a primeira release, o clima geral era de bastante apreensão e sobrecarga, pois estávamos nos adaptando à dinâmica do time, à configuração dos ambientes e à estruturação inicial das primeiras telas. Agora, na reta final para a Release 2, o sentimento predominante é de estabilidade e confiança técnica. Já temos uma esteira de integração contínua rodando de forma confiável e os padrões do projeto bem consolidados, o que nos permitiu focar em refinar detalhes de qualidade, acessibilidade (WCAG) e validações com SonarQube sem o desespero de entregas emergenciais. Essa evolução me mostrou que estabelecer processos claros logo no início reduz drasticamente o retrabalho no fechamento das entregas. Pretendo manter essa abordagem preventiva e metódica em projetos futuros.

## Descreva como as decisões técnicas estão sendo tomadas na sua equipe nesta fase — quem decide, como se chega a um consenso.

Nesta reta final, as decisões técnicas deixaram de depender de discussões genéricas e passaram a ser orientadas por critérios objetivos e validações diretas no fluxo de Pull Requests. Recentemente, durante a integração dos módulos de dados abertos e acessibilidade, precisamos decidir como lidar com cenários em que determinadas métricas acadêmicas não estavam disponíveis na API. Em vez de suposições individuais, alinhamos a solução em dupla no frontend, criamos um fallback visual consistente informando a indisponibilidade e validamos o impacto diretamente com a equipe via revisão de PR antes do merge. Isso evidenciou que a autonomia delegada para as duplas, somada a critérios claros de aceitação, acelera as decisões sem gerar divergências no repositório. Queremos manter essa prática de validação contínua e revisões rigorosas entre pares.

## Que lacunas técnicas ainda te incomodam, e o que você tem feito, ou pretende fazer, a respeito?

Embora eu tenha adquirido bastante segurança na construção de componentes e na navegação de rotas com Next.js, ainda sinto alguma insegurança na automação avançada de pipelines de CI/CD e na configuração de regras mais estritas de análise estática de código. Durante a preparação das métricas de cobertura para a release, observei como pequenos ajustes em workflows de Actions podem impactar todo o fluxo de entrega da equipe. Para sanar essa lacuna, tenho acompanhado de perto os arquivos de configuração do GitHub Actions e os relatórios do SonarQube gerados nos PRs, buscando entender as causas-raiz de eventuais falhas em vez de apenas aplicar correções pontuais. Pretendo aprofundar esses estudos de automação e qualidade de software após o fechamento da entrega.
