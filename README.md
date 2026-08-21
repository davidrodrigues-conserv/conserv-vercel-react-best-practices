# CONSERV React Best Practices

Otimização de performance para React e aplicações web do Manus, com foco em waterfalls, bundle, fetching, re-renderização, listeners, renderização e carregamento.

> **Declaração correta de autoria:** o `conserv-design-system`, os guardrails CONSERV e a adaptação específica para uso no Manus foram criados por **David Rodrigues — Engenheiro e Analista de Sistemas — e pela CONSERV**. A base de boas práticas de performance é externa; não reivindicamos a autoria do material upstream nem sugerimos afiliação ou endosso pelos autores originais.

## O que esta skill faz

A skill ajuda a investigar e corrigir lentidão em componentes, páginas, fetching, mutações, bundle e renderização. Ela prioriza evidência antes da alteração e organiza a análise por impacto: waterfalls e bundle, dados, renderização, eventos, JavaScript e padrões avançados.

## Instalação

O arquivo principal é [`SKILL.md`](SKILL.md). Para um agente compatível com o formato Agent Skills, instale este repositório no escopo desejado conforme o mecanismo do agente. Em um ambiente Manus, use o arquivo como skill nativa em `/home/ubuntu/skills/vercel-react-best-practices/SKILL.md` ou adicione-o pelo cartão de skill.

## Compatibilidade

A adaptação respeita React, Vite, Tailwind, Wouter, tRPC e React Query nos templates Manus. Recomendações específicas de Next.js, RSC, `next/dynamic` e `after()` não devem ser transportadas sem equivalência verificada no projeto. No fullstack, a skill utiliza os contratos `trpc.*.useQuery/useMutation` existentes e não introduz Axios ou outra camada de dados sem justificativa.

## Guardrails CONSERV

`conserv-design-system` e o comportamento existente são preservados. A skill não altera tokens, tipografia, navegação, app shell, rotas, copy factual, claims, marca ou arquitetura pública por ganho hipotético de performance. Trade-offs funcionais ou estruturais devem ser medidos, explicados e autorizados.

## Uso recomendado

Identifique o sintoma, leia os consumidores e providers, reúna evidência disponível, aplique primeiro correções locais e reversíveis, verifique loading, erro, vazio, foco e responsividade, e rode typecheck, testes e build. Compare antes e depois quando houver métrica. Evite `useMemo`, `useCallback`, virtualização ou dependências novas sem evidência de necessidade.

## O que é nosso e o que foi adaptado

O `conserv-design-system`, os guardrails de marca e a camada de integração com o Manus são trabalho original da CONSERV, preparado por David Rodrigues. A base de boas práticas de performance e as ideias da fonte externa são de seus autores originais; nós as adaptamos para React/Vite/tRPC e para o fluxo do Manus, acrescentando as regras específicas da CONSERV. Portanto, esta publicação combina conteúdo externo atribuído com uma adaptação e uma camada de governança CONSERV próprias.


## Proveniência

Esta adaptação foi inspirada em [`vercel-labs/agent-skills`](https://github.com/vercel-labs/agent-skills/tree/main/skills/react-best-practices). O conteúdo foi reescrito para o formato nativo do Manus, para React/Vite/tRPC e para os guardrails do ecossistema CONSERV.

O repositório de origem não apresentava uma licença explícita no momento da adaptação. Consulte os termos da fonte original antes de redistribuir conteúdo derivado fora deste projeto.

## Validação

O `SKILL.md` foi validado com o validador nativo de skills e possui menos de 500 linhas. A skill não executa scripts de terceiros.
