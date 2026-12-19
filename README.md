# Pegada Fit — estudo de caso

PWA de treino, dieta e evolução para o celular. Sem servidor e sem conta: os dados ficam no aparelho, e a cópia de segurança (opcional) vai para o Google Drive **da própria pessoa**.

- **App no ar:** [pegadafit.pages.dev](https://pegadafit.pages.dev)
- **Página do projeto:** [pegadafit.pages.dev/sobre](https://pegadafit.pages.dev/sobre/)

> Este repositório é a vitrine do projeto. O código-fonte fica em repositório privado, porque o app vai para a Play Store. Acesso de leitura sob pedido.

![Passeio pelo app: Hoje, Treino, Dieta, Exercícios, Evolução e Calendário](imagens/demo.gif)

## Telas

| Hoje | Treino | Dieta |
|---|---|---|
| ![Hoje](imagens/hoje-escuro.png) | ![Treino](imagens/treino-escuro.png) | ![Dieta](imagens/dieta-escuro.png) |

| Exercícios | Evolução | Calendário |
|---|---|---|
| ![Exercícios](imagens/exercicios-escuro.png) | ![Evolução](imagens/evolucao-escuro.png) | ![Calendário](imagens/calendario-escuro.png) |

**Tema claro** (os dois temas passam no contraste de 4,5:1):

| Hoje | Treino | Evolução |
|---|---|---|
| ![Hoje](imagens/hoje-claro.png) | ![Treino](imagens/treino-claro.png) | ![Evolução](imagens/evolucao-claro.png) |

*Capturas com uma pessoa fictícia.*

## O problema

Apps de treino pedem cadastro, cobram mensalidade e montam o treino pelos dias que você marcou, não pelo que o seu corpo precisa. Aqui o nível, o objetivo, a idade e a rotina entram na conta, e cada resposta explica o motivo, com a fonte.

## O que ele faz

- **Treino calculado pela pessoa:** nível, objetivo, idade e dias livres entram na conta. Biblioteca de 250 exercícios com mapa dos músculos, troca por exercício compatível e técnicas (drop-set, rest-pause etc.).
- **Modo profissional:** o personal monta treino e dieta para cada aluno e manda tudo num link ou QR code.
- **Dieta por objetivo**, simples e barata, com trocas que igualam pelo macro principal, horário de pré e pós-treino e lista de compras. Valores conferidos na TACO e no USDA.
- **Evolução:** cargas, recordes, peso, calendário do mês e meta da semana.
- **"Por quê?":** cada troca e cada regra explica o motivo, com a fonte.

## Decisões que valem contar

| Decisão | Por quê |
|---|---|
| Tudo no `localStorage`, sem banco | Custo R$ 0, privacidade por construção, funciona offline |
| Login Google só para backup no Drive | O dado nunca passa por servidor nosso |
| Treino do profissional no fragmento do link (`#`) | O navegador não manda essa parte ao servidor; o pacote é validado e limpo antes de entrar |
| Next.js com export estático no Cloudflare Pages | O plano grátis permite uso comercial |
| Regras de treino e dieta viram teste | Uma matriz de perfis de usuário não pode gerar plano absurdo |
| Contraste medido (4,5:1) nos dois temas | Cor só muda depois de recalcular |

## Como é por dentro

![Arquitetura: o profissional, no modo profissional, monta treino e dieta em Alunos e editor, guarda a lista no celular dele e manda um link ou QR com os dados depois do #; no celular do aluno, Receber pacote valida e limpa antes de gravar. O aluno abre o app pelo Cloudflare Pages na primeira visita e pelo service worker sem internet; treino, dieta e horário, evolução e backup gravam no celular, e o backup manda uma cópia opcional para o Google Drive](imagens/arquitetura.png)

As regras ficam em TypeScript puro, separadas das telas e cobertas por teste: metas e triagem, treino e técnicas, dieta e trocas, horário, evolução e "por quê?", alunos e pacote do profissional.

## Qualidade (19/12/2026)

- **Lighthouse** no site publicado, celular simulado: acessibilidade 100, boas práticas 100, SEO 100, desempenho 67.
- 286 testes automatizados, TypeScript sem erro, revisões de lógica, segurança e acessibilidade, e Playwright nos fluxos.

## Stack

Next.js 16 · React 19 · TypeScript · Tailwind 4 · Service worker próprio · Cloudflare Pages · Google Drive API (escopo `drive.appdata`)

---

© 2026 virjunior. Imagens e textos deste repositório: todos os direitos reservados.
