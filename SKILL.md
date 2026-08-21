---
name: vercel-react-best-practices
description: Otimização de performance para React e aplicações web Manus. Use ao criar, revisar ou refatorar componentes, páginas, fetching, mutações, bundle, renderização ou carregamento; adapte as recomendações ao template Vite/Tailwind/tRPC e não aplique mudanças de arquitetura, navegação ou marca sem autorização.
---

# React Best Practices

> **Natureza desta skill:** o `conserv-design-system`, os guardrails CONSERV e a adaptação específica para uso no Manus foram criados por **David Rodrigues — Engenheiro e Analista de Sistemas — e pela CONSERV**. A base upstream de performance desta skill é externa e permanece atribuída aos seus autores originais; esta skill não reivindica autoria sobre o material upstream.

Use esta skill para prevenir waterfalls, bundle excessivo, re-renderizações desnecessárias, listeners duplicados e renderização lenta em aplicações React. O objetivo é melhorar performance sem mudar comportamento funcional, tokens CONSERV, navegação ou decisões de marca.

## Ordem de autoridade

Leia `/home/ubuntu/skills/conserv-design-system/SKILL.md` e o README nativo do projeto antes de otimizar. Em `web-static`, respeite React + Vite + Wouter + Tailwind + shadcn/ui. Em `web-db-user`, respeite React + Vite + tRPC + React Query + Express + Drizzle. Não transporte instruções Next.js, RSC, `next/dynamic`, `after()` ou APIs inexistentes sem verificar equivalência real no projeto.

Não introduza uma nova biblioteca de dados, estado, roteamento ou cache apenas para aplicar uma regra. Não altere app shell, rotas, navegação, tokens, tipografia, copy factual ou marca CONSERV para obter um ganho de performance. Quando o ganho exigir trade-off funcional ou alteração estrutural, medir, explicar e pedir autorização.

## Prioridade de análise

| Prioridade | Área | Pergunta principal |
|---|---|---|
| P0 | Waterfalls | Operações independentes estão aguardando em série sem necessidade? |
| P0 | Bundle | O navegador baixa código ou dependências que não precisa para a primeira tela? |
| P1 | Dados | Fetching, cache, invalidação e mutações evitam duplicação e estados inconsistentes? |
| P1 | Renderização | Componentes caros ou listas grandes renderizam mais vezes do que precisam? |
| P2 | Eventos | Há listeners globais duplicados, não-passivos ou não removidos? |
| P2 | JavaScript | Há loops, buscas, cálculos ou leituras de storage repetidos sem necessidade? |
| P3 | Padrões avançados | A complexidade adicional tem evidência suficiente para justificar manutenção? |

## Fluxo de otimização

1. Identificar o alvo e o sintoma: carregamento inicial, interação lenta, lista, navegação, fetching, bundle ou consumo de memória.
2. Ler o componente, seus consumidores, o layout, o provider de dados e os tokens relevantes. Entender o comportamento antes de refatorar.
3. Medir ou reunir evidência disponível: tamanho de bundle, waterfall, tempo de render, número de chamadas, re-renders, logs e screenshots. Não otimizar por estética de código apenas.
4. Aplicar primeiro correções locais e reversíveis: paralelizar operações independentes, mover trabalho para o evento correto, reduzir props, evitar imports amplos, estabilizar referências e remover listeners duplicados.
5. Verificar loading, erro, vazio, optimistic update, foco e responsividade. Performance não pode remover feedback nem tornar a interface inacessível.
6. Rodar typecheck, testes e build do projeto. Verificar console e fluxo principal no navegador quando disponível.
7. Comparar antes/depois quando houver métrica. Relatar ganho, trade-off, arquivos alterados e qualquer recomendação que aguarde autorização.

## Regras essenciais

### Waterfalls e dados

- Executar com `Promise.all` operações independentes quando a semântica permitir.
- Iniciar trabalho assíncrono cedo e aguardar somente no ramo em que o resultado é usado.
- Evitar chamadas idênticas disparadas por componentes irmãos; reutilizar o cache já disponível.
- No fullstack Manus, usar `trpc.*.useQuery/useMutation` e React Query; configurar invalidação, `staleTime` ou atualização otimista somente com entendimento do comportamento atual.
- Estabilizar objetos, arrays e datas usados como parâmetros de query; referências novas a cada render podem causar refetch ou loops.
- Não paralelizar operações com dependência real nem esconder falhas de autenticação, autorização ou validação.

### Bundle e carregamento

- Importar diretamente módulos usados; evitar barrel imports quando eles ampliarem o bundle.
- Carregar componentes realmente pesados sob demanda somente quando o projeto já tiver uma estratégia compatível com Vite/React.
- Adiar analytics, logging e integrações não críticas até depois da primeira interação, respeitando a configuração do template.
- Evitar adicionar dependências para ganhos marginais. Verificar o impacto no bundle antes de adotar uma biblioteca.
- Manter imagens e mídia no fluxo de storage do WebDev; não colocar assets grandes em `public` ou `src/assets`.

### Re-renderização e estado

- Derivar valores simples durante render em vez de criar efeitos para estado derivado.
- Usar dependências primitivas e corretas em efeitos; limpar timers, listeners e subscriptions no unmount.
- Extrair trabalho caro para componentes memoizados somente quando houver evidência de custo.
- Usar `useMemo` e `useCallback` com propósito, não como decoração; referências estáveis não compensam uma árvore mal particionada.
- Não declarar componentes dentro de outros componentes quando isso provocar recriação ou perda de estado.
- Preferir estado local e composição; não introduzir store global para contornar prop drilling superficial.

### Renderização e interação

- Para listas longas, considerar virtualização ou `content-visibility` somente quando a necessidade for observada.
- Animar `transform` e `opacity` por padrão e respeitar `prefers-reduced-motion`; não remover animações que comunicam estado sem substituto acessível.
- Usar listeners passivos para scroll quando apropriado e nunca duplicar listeners globais.
- Preservar skeletons, mensagens de erro, estados vazios, foco e feedback de mutações.
- Evitar alterações de layout durante carregamento: reservar espaço para imagens e conteúdo variável.

## Verificação final

Confirmar que o comportamento não mudou, que o design system CONSERV permanece intacto, que rotas e navegação continuam funcionando, que a tela segue responsiva e acessível, e que build, typecheck e testes passam. Descrever a evidência antes/depois. Se a otimização pedir mudança de token, navegação, arquitetura pública ou marca, não aplicar sem autorização explícita.
