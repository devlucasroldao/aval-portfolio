# ✓ Aval: aprovação de conteúdo para agências

> A agência manda um link, o cliente vê o feed do jeito que vai ficar e aprova cada post no celular. Com a marca da agência, não a do Aval.

[![Site ao vivo](https://img.shields.io/badge/Site%20ao%20vivo-meuaval.com.br-5B5CF0?style=for-the-badge&logo=vercel&logoColor=white)](https://meuaval.com.br)
[![Next.js](https://img.shields.io/badge/Next.js%2016-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com)
[![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://vercel.com)

![Aval](aval-portfolio/imagens/capa.png)

> ⚠️ **Repositório de estudo de caso.** O Aval é um produto meu, em operação, e o código-fonte é privado. Aqui ficam o que ele faz, as decisões por trás e como ele foi construído. Todas as telas são do produto real, com marcas fictícias.

🎬 **[Veja o Aval em 40 segundos](aval-portfolio/video/aval-cara-nova.mp4)**: painel no computador e o cliente aprovando no celular, gravados do produto de verdade.

---

## 📖 Sobre o projeto

O Aval nasceu dentro da Rabisco, a agência que toco com a Júlia. Toda semana era a mesma cena: oito artes mandadas no WhatsApp, o cliente respondendo "ficou ótimo" num áudio, pedindo pra mudar "aquela do fundo azul", e ninguém sabendo ao certo o que tinha sido aprovado.

Em vez de mais uma planilha, construí uma ferramenta. O cliente recebe um link, abre no celular sem instalar nada e sem criar conta, vê os posts da semana no formato do Instagram e aprova ou pede ajuste em cada um. A resposta chega na hora no painel da agência, com o histórico de quem aprovou e quando.

Fiz o produto de ponta a ponta, sozinho: interface, banco, segurança, landing, e-mails, coleta de métricas e lançamento. Hoje tem agência usando no dia a dia, com clientes reais respondendo pelo link.

## 🆕 O que mudou em dezembro de 2026

A primeira versão (novembro, no fim desta página) provou a ideia. Em dezembro o painel foi redesenhado do zero e ganhou as funções que as agências pediram no uso:

- **Painel novo:** Início com o dia da agência numa tela só, menu mais enxuto e telas pensadas pra quem passa o dia nelas.
- **Agenda refeita:** o mês de todos os clientes na cor de cada um, em calendário ou quadro, com comentários, checklist e roteiro no item. A arte da prévia fica ligada ao item da agenda e vai junto se ele mudar de dia.
- **Métricas com coleta automática:** Instagram, Facebook e Google pelas APIs oficiais, comparativo com o mês anterior e relatório com a marca da agência, em link ou slides.
- **Captações:** os dias de gravação com o roteiro de cada conteúdo, pra usar no celular durante a gravação.
- **Stories em vídeo**, visualização estilo Instagram também no computador e "marcar como aprovado" quando o cliente responde por fora.
- **Áreas de trabalho:** uma conta pode ter mais de uma agência, cada uma isolada.

## 📈 Em números

| | |
|---|---|
| Do primeiro commit às agências usando | 1 mês (13/10 → 12/11/2026) |
| Commits / pull requests | 525 commits, 180 PRs |
| Migrations do banco | 64, todas idempotentes |
| Teste de isolamento entre agências | Mais de 100 checagens, rodando no CI a cada mudança |
| Testes unitários | 385 |

---

## 📱 O lado do cliente

![O cliente aprova no celular](aval-portfolio/imagens/cliente.png)

- **Prévia da semana:** o feed do jeito que vai ficar, com stories, carrossel e Reels. Aprovar ou pedir ajuste post por post, com a nota do que mudar. O link abre direto no que ainda falta responder.
- **Calendário do mês:** o planejamento num link só, pra aprovar antes da produção.
- **Peças impressas:** outdoor, fachada, cardápio e folder no tamanho real, com versões.
- **Relatório do mês:** os números e os destaques do mês, com a marca da agência.
- **Pix:** cobrança com QR Code na mesma marca da agência.

Tudo abre num link com o logo, a cor e a fonte da agência, inclusive a capa do link no WhatsApp. O cliente não vê o nome Aval.

## 🗓️ O lado da agência

![Agenda da agência](aval-portfolio/imagens/agenda.png)

- **Agenda com todos os clientes:** etapa do briefing ao postado, responsável, comentários, checklist e roteiro. O que já foi ao ar aparece riscado.
- **O mês inteiro de uma vez:** planejou no Claude ou no ChatGPT? Cola a resposta (JSON, tabela ou linhas de planilha) e confere linha por linha antes de entrar.

![Prévia da semana](aval-portfolio/imagens/previa.png)

- **Prévia da semana:** os posts na ordem do feed, o retorno do cliente ao lado e o link copiado já com a mensagem pro WhatsApp.

![Métricas e relatório](aval-portfolio/imagens/metricas.png)

- **Métricas:** coleta pelas APIs oficiais, métricas manuais pro que a coleta não traz e até 3 posts em destaque no relatório.

![Peças, financeiro e Pix](aval-portfolio/imagens/pecas-financeiro.png)

- **Financeiro:** lançamentos, mensalidades de cada cliente e cobrança por Pix.
- **Equipe:** convite por e-mail, papéis e permissão separada pro financeiro.
- **Ferramentas do dia a dia:** dividir imagem pra carrossel, conversão de HEIC do iPhone e o mês inteiro num ZIP, com artes, legendas e calendário.
- **Onboarding sem atrito:** tour guiado com um cliente de exemplo e o painel instalável como app (PWA).

---

## 🛠️ Stack e decisões

![Por dentro](aval-portfolio/imagens/por-dentro.png)

| Camada | Tecnologia | Por quê |
|---|---|---|
| **Frontend** | Next.js 16 (App Router, Cache Components) e React 19 | Server Components e Server Actions deixam o painel rápido e o código de dados do lado do servidor |
| **Linguagem** | TypeScript | Um produto multi-agência não pode confundir de quem é cada dado |
| **Estilo** | Tailwind CSS 4 | Dois temas (painel claro e escuro) e a marca de cada agência aplicada por variáveis |
| **Banco** | Supabase (PostgreSQL, Auth, Storage) | Row Level Security nativa: o isolamento entre agências mora no banco, não só no código |
| **Métricas** | APIs oficiais do Meta e do Google | Número que vem da fonte, sem digitar no fechamento do mês |
| **E-mail** | Resend, com domínio próprio | Convites e redefinição de senha com endereço da marca |
| **Deploy** | Vercel | Preview por pull request, com os checks rodando antes do merge |

## 🔒 Multi-agência e segurança

Cada agência só enxerga os próprios dados, e isso é garantido pelo banco:

- **RLS em todas as tabelas,** com a agência ativa da sessão resolvida por uma função no próprio banco. A tela mostra exatamente o que o banco libera.
- **Chaves compostas** (agência + cliente) impedem que um item ou lembrete aponte pro cliente de outra agência, mesmo com um id válido.
- **Políticas restritivas de bloqueio:** agência bloqueada continua lendo e exportando, mas não grava, sem derrubar o link dos clientes dela.
- **Teste de isolamento no CI:** mais de 100 checagens tentam ler e gravar dados de outra agência a cada pull request. Também reprova tabela nova sem permissão explícita.
- **Limite de tentativas no banco** pra login, convite e redefinição de senha; arquivos em bucket privado com links temporários.

*Uma auditoria de lançamento (23 achados: 3 altos, 10 médios, 10 baixos) foi feita antes de abrir pra agências de fora, e os pontos de segurança foram corrigidos. Detalhes de falhas não são publicados aqui, por princípio de divulgação responsável.*

## 🧭 Decisões de produto que valeram

- **Link em vez de app.** O cliente da agência não quer aprender ferramenta nova. Quer um link que abre no celular e um botão pra apertar.
- **White-label de verdade.** A marca da agência vai até a capa do link no WhatsApp. O Aval fica invisível pro cliente final.
- **A agenda reaproveita o calendário que já existia.** O que a agência planeja vira, sem retrabalho, o calendário que o cliente aprova.
- **API oficial antes de IA.** As métricas vêm da fonte; a IA entra só onde não existe API.
- **Redesenhar sem mexer no que o cliente conhece.** O painel mudou inteiro, mas a simulação do Instagram nas telas do cliente ficou igual: é o que ele já sabe usar.

## 🗄️ Modelo de dados (resumo)

```sql
agencies / agency_members / agency_invites        -- agências, equipe e convites
clients                                           -- clientes de cada agência
presentations / posts / stories                   -- prévias da semana e respostas
calendars / calendar_items / agenda_reminders     -- calendário do mês, agenda e lembretes
item_comments / item_checklist / item_scripts     -- comentários, checklist e roteiro do item
shoots / shoot_items                              -- captações (dias de gravação)
materials / material_pieces / material_versions   -- peças impressas e versões
approval_events                                   -- histórico de quem aprovou o quê e quando
client_sources / collection_runs / metric_values  -- coleta de métricas e números do mês
reports                                           -- relatório do mês
finance_entries / recurring_charges / pix_keys / pix_charges -- financeiro e Pix
rate_limit_events                                 -- limite de tentativas
```

---

## 🤖 IA como ferramenta de desenvolvimento

O Aval foi construído com Claude (Anthropic) como par de trabalho, com as decisões de produto e técnicas sob minha condução.

- **Testar antes de afirmar.** Toda migration roda num banco de teste antes da produção, e roda duas vezes pra provar que é idempotente.
- **Causa raiz.** Um exemplo: a tela "esticada" que vazava pra outras páginas não era CSS errado. O cache de rotas do Next 16 guardava a página anterior escondida no DOM, e um seletor `:has()` continuava enxergando o marcador dela.

---

## 🕰️ A primeira versão (novembro de 2026)

Do primeiro commit às agências usando levou um mês. A primeira versão já tinha o essencial: prévia da semana no formato do Instagram, calendário do mês, peças impressas, relatório, financeiro com Pix e a marca de cada agência no link. O painel era mais simples, e foi o uso dele no dia a dia que mostrou o que precisava mudar.

![Capa da primeira versão](aval-portfolio/imagens/v1/capa.png)

<details>
<summary>Mais telas da primeira versão</summary>

![Cliente na primeira versão](aval-portfolio/imagens/v1/cliente.png)
![Agenda na primeira versão](aval-portfolio/imagens/v1/agenda.png)
![Painel na primeira versão](aval-portfolio/imagens/v1/painel.png)
![Calendário na primeira versão](aval-portfolio/imagens/v1/calendario-desktop.png)
![Relatório na primeira versão](aval-portfolio/imagens/v1/relatorio-desktop.png)
![Por dentro na primeira versão](aval-portfolio/imagens/v1/por-dentro.png)

</details>

---

## 👨‍💻 Contato

**Lucas Roldão** · [LinkedIn](https://www.linkedin.com/in/devlucasroldao/) · [Portfólio](https://devlucasroldao.vercel.app) · lucasroldao2802@gmail.com
