# CEFIS·AI — Tutor de Aprendizado com IA

> Protótipo do **Hackathon de Inovação em Aprendizado da CEFIS** · 26 de maio de 2026

Um tutor pessoal que cruza o perfil do aluno com os **476 cursos reais** do catálogo CEFIS, monta uma trilha personalizada em 2 minutos, e te empurra até a conclusão — não só até o início.

**Headline:** *Concluir seu curso nunca foi tão rápido e fácil.*

---

## Como rodar

Arquivo único de ~430KB, sem servidor, sem build, sem dependências de runtime. Abre direto no navegador:

```
open index.html
```

Ou serve com qualquer HTTP estático:

```
python3 -m http.server 8000
# → http://localhost:8000
```

---

## O que o protótipo entrega

### Obrigatórios do briefing

- **Onboarding conversacional** — 7 perguntas em formato chat (Cefi 🦉) capturando função, experiência, área, objetivo, **estilo de aprendizagem** (visual/auditivo/cinestésico), tempo disponível e prazo. Com streaming de texto, XP ao vivo e desbloqueio de badges.
- **Diagnóstico de lacunas** — mapa "você está aqui" + roadmap de carreira com 3 próximos cargos e faixa salarial, lacunas em 5 tópicos, temas-chave do objetivo, plano de 3 hábitos adaptados ao estilo do aluno.
- **Plano de estudos** — cursos reais da CEFIS scoreados por tópico × objetivo × rating × tempo disponível, divididos em semanas com wins por semana. Para cada curso: PDF resumo, podcast IA com áudio real, quiz adaptativo e Modo Deitado.

### Diferenciais valorizados

- **Adaptação ao estilo de aprendizagem** — visual ganha mind-maps e PDFs, auditivo ganha podcasts no trajeto, cinestésico ganha quiz e mão na massa. O material recomendado por curso aparece com ⭐.
- **Geração de conteúdo multi-formato** — para cada curso: resumo PDF, podcast (com áudio real do trailer CEFIS), quiz adaptativo, flashcards.
- **Acompanhamento contínuo** — tela **Hoje** com frase do dia, foco de hoje, progresso semanal, pílula do dia, e check-in de humor (Bombou / Foco / Apertado / Pulei) com XP por consistência.
- **Q&A livre** — aba **Cefi** onde o aluno pergunta sobre qualquer tema (ICMS, Reforma, eSocial, IFRS...) e o tutor responde com referências a cursos reais do catálogo.
- **Conteúdo CEFIS real embutido** — 13 cursos selecionados (Tributário, Trabalhista, Contabilidade, Gestão, Financeiro, Empreendedorismo, Soft Skills, Tech, Marketing) com metadados, aulas reais e URLs de vídeo do CDN da CEFIS.

### Inovações

- **CEFIS Shorts** — formato vertical 9:16 estilo TikTok em 2 modos:
  - **Trailers** — hooks dramáticos por categoria, swipe entre cursos.
  - **Modo Deitado** — curso inteiro em formato vertical, tocando os vídeos reais das aulas (CDN CEFIS), com auto-play e barras de progresso estilo Stories.
- **Gamificação completa** — XP por ação, 8 badges desbloqueáveis, sistema de níveis com nomes, level-up animado, streak diário.
- **Roadmap de carreira com salário estimado** — não só "o que estudar", mas "pra onde isso te leva e quanto vale".

---

## Stack

- **Frontend:** HTML único + Tailwind via CDN + vanilla JS (sem build)
- **Dados:** 476 cursos da CEFIS embutidos como JSON estático no HTML
- **Conteúdo enriquecido:** 13 cursos com aulas + vídeos reais do CDN (`cdn2.cefis.com.br`)
- **Sem backend, sem API key:** roda em qualquer hospedagem estática

---

## Arquitetura das telas

1. **Welcome** — landing com mascote Cefi, stats, CTA
2. **Onboarding** — chat de 7 perguntas
3. **Diagnóstico** — mapa de carreira + lacunas + hábitos + badges
4. **Plano** — trilha semanal com cursos reais + materiais
5. **Hoje** — frase do dia, foco, progresso, check-in
6. **Cefi (chat)** — Q&A livre sobre conteúdo
7. **Shorts** — feed vertical de trailers / Modo Deitado

Navegação via **bottom nav** com 4 abas (Hoje / Plano / Cefi / Shorts), ícones SVG modernos com indicador ativo.

---

## Critérios de avaliação atendidos

| Critério | Peso | Cobertura |
|---|---|---|
| Funcionalidade — fluxo principal funciona | 30 pts | ✅ Fluxo completo do onboarding ao Shorts |
| Integração com CEFIS — conteúdo real | 25 pts | ✅ 476 cursos no catálogo, 13 com vídeo + áudio real |
| Qualidade da IA — respostas relevantes | 20 pts | ✅ Adaptação por estilo + Q&A com keyword matching |
| Inovação | 15 pts | ✅ Modo Deitado, gamificação, roadmap salarial |
| Experiência do usuário | 10 pts | ✅ Glassmorphism, microinterações, mascote |

---

CEFIS — Hackathon de Inovação em Aprendizado · 26/05/2026
