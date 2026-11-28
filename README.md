# 💆 Agenda de Massagem — Protótipo de UX/UI no Figma

Protótipo navegável de um aplicativo mobile para o **agendamento simplificado de sessões de massagem dos colaboradores de uma empresa**, desenvolvido na disciplina **Design UX/UI** (Tecnologia em Inteligência Artificial e Automação Digital — UniFECAF).

| | |
|---|---|
| **Autor** | Fabio Minami |
| **Ferramenta** | Figma |
| **Plataforma alvo** | Mobile |
| **Protótipo no Figma** | [🔗 Acesse o protótipo](https://www.figma.com/design/lgE4jn71U3jt7HrMHjTqS8/Prototipo?node-id=0-1&t=4TOlho2HTOfVa57q-1) |
| **Vídeo pitch** | [🎥 Assista ao vídeo](https://youtu.be/Oc-gqUqkjz8) |

---

## 📑 Sumário

1. [Objetivo do produto](#1-objetivo-do-produto)
2. [Fluxo principal](#2-fluxo-principal)
3. [Decisões de design](#3-decisões-de-design)
4. [Acessibilidade](#4-acessibilidade)
5. [Como navegar no protótipo](#5-como-navegar-no-protótipo)
6. [Próximos passos](#6-próximos-passos)
7. [Referências](#7-referências)

---

## 1. Objetivo do produto

O **Agenda de Massagem** permite que o colaborador **agende sua sessão de massagem de forma rápida e com mais flexibilidade, sem depender de mensagens**. O usuário entra no app, escolhe um dia, escolhe um horário livre e confirma. Pronto.

### Contexto

A empresa oferece aos funcionários, como **benefício de qualidade de vida no trabalho**, até **duas sessões de massagem por semana**. A profissional atende em **três dias da semana: segundas, quartas e sextas**. Cada sessão dura **até 30 minutos, já incluindo a pausa da profissional** entre os atendimentos, o que dá **36 sessões por semana**.

Até então, o agendamento era feito por **WhatsApp**, o que gerava:

- **pouco controle** sobre quem agendou e quantas sessões cada pessoa já usou;
- **ausência de dados estruturados** para a empresa acompanhar o uso do benefício;
- **menos sessões disponíveis**, pois só era possível agendar com **no máximo 1 dia de antecedência**. Das 36 sessões semanais, **apenas 12 ficavam disponíveis** para agendamento.

| | Antes (WhatsApp) | Depois (Agenda de Massagem) |
|---|---|---|
| Antecedência do agendamento | Máximo de 1 dia | Qualquer dia disponível da semana |
| Sessões disponíveis por semana | 12 de 36 | Até 36 de 36 |
| Controle do limite semanal | Manual | Por colaborador, dentro do app |
| Dados do agendamento | Sem estrutura | Registro estruturado |
| Disponibilidade dos horários | Consultada por mensagem | Visível na hora, na tela |

### Problema que resolve

O agendamento por mensagem reduzia o aproveitamento do benefício e dava à empresa pouca visibilidade. O app reúne tudo em um só lugar, com a disponibilidade visível em tempo real, e **permite escolher além do dia seguinte**, aproveitando melhor as sessões oferecidas.

### Usuários

- **Principal:** o colaborador, que quer reservar um horário com o menor esforço possível, em poucos toques e pelo celular.
- **Secundário:** a empresa (gestão do benefício), que passa a ter controle do limite semanal e dados estruturados sobre o uso.

### Objetivos de UX

- Reduzir o número de passos entre abrir o app e ter o horário garantido.
- Mostrar de forma imediata o que está livre e o que está ocupado.
- Ampliar o acesso às sessões, permitindo agendar além do dia seguinte.
- Evitar agendamentos por engano, com uma confirmação antes de finalizar.
- Comunicar as regras do serviço (como o limite de sessões por semana) antes que o usuário esbarre nelas.

**Contexto do protótipo:** o exemplo usa o colaborador *Pedro Silva*, a profissional *Cláudia Ferraz* na *Sala Bem Estar*, com horários de 30 em 30 minutos, das 09:00 às 15:30 (12 horários por dia, em 3 dias), e limite de **até 2 sessões por semana**.

---

## 2. Fluxo principal

```mermaid
flowchart LR
    A[Login] --> B[Home<br/>escolher data]
    B --> C[Agenda<br/>escolher horário]
    C --> D[Confirmar<br/>agendamento]
    D --> E[Agenda atualizada<br/>registro visível]
    D -. Cancelar .-> C
```

| Etapa | Tela no Figma | O que o usuário faz | O que o sistema responde |
|---|---|---|---|
| 1. Login | `Login` | Informa e-mail e senha e toca em **Entrar** | Leva o usuário à Home |
| 2. Escolher data | `Home` | Vê a saudação, o profissional e o local, e toca em um dos dias disponíveis (segunda 23, quarta 25 ou sexta 27) | Abre a agenda do dia escolhido |
| 3. Escolher horário | `Agenda` | Percorre a lista de horários (09:00 a 15:30) e toca em **Agendar** em um horário livre | Abre o resumo de confirmação |
| 4. Confirmar | `Confirmar` | Confere data, horário, profissional e local e toca em **Confirmar** (ou **Cancelar** para voltar) | Registra o agendamento |
| 5. Visualizar registro | `Agenda2` | Vê a lista atualizada | O horário escolhido aparece **destacado**, com o nome do usuário e o status **Reservado** |

**Regras visíveis no fluxo**

- Horários já ocupados aparecem como **Reservado** e não permitem nova ação.
- A Home informa **"até 2 sessões na semana"**, deixando clara a regra do benefício antes do agendamento.
- O colaborador pode escolher **qualquer um dos dias de atendimento da semana** (segunda, quarta ou sexta), e não só o dia seguinte, o que amplia as sessões disponíveis.
- O ícone de sair fica na Home, e o botão de fechar (✕) permite sair da agenda e do modal.

---

## 3. Decisões de design

O projeto parte de três diretrizes: **simplicidade**, **minimalismo** e **objetividade**. Cada uma foi aplicada com base em princípios consolidados de UX e UI.

### 3.1 Simplicidade

> *Fazer o usuário chegar ao objetivo com o mínimo de passos e de decisões por tela.*

| Decisão | Onde aparece | Fundamento |
|---|---|---|
| **Um objetivo por tela:** login, escolher dia, escolher horário, confirmar | Todas as telas | **Lei de Hick** (Laws of UX): quanto menos opções, mais rápida a decisão. |
| **Fluxo linear e curto**, com apenas 5 telas | Fluxo completo | **Princípio da economia de interações** e *goal-gradient effect*: o usuário percebe que está perto do objetivo e avança. |
| **Apenas três datas** na Home, em cards grandes | `Home` | Redução da carga cognitiva e **Lei de Fitts**: alvos grandes são mais fáceis de tocar. |
| **Padrões já conhecidos**: formulário de login, lista de horários, botão primário verde, janela de confirmação | `Login`, `Agenda`, `Confirmar` | **Lei de Jakob**: usuários esperam que o produto funcione como os que já conhecem. |
| **Ação principal sempre evidente** (botão preenchido), com ação secundária em contorno | `Entrar`, `Agendar`, `Confirmar` / `Cancelar` | **Hierarquia visual** e **Lei da região comum** (Gestalt). |

### 3.2 Minimalismo

> *Mostrar só o necessário, com poucos elementos e muito espaço em branco.*

| Decisão | Onde aparece | Fundamento |
|---|---|---|
| **Paleta enxuta**: verde-sálvia para ações, dourado para destaque, fundo off-white | Todas as telas | **Heurística de Nielsen nº 8** (design estético e minimalista): informação irrelevante compete com a relevante. Cores com função clara e consistente. |
| **Espaço em branco generoso** e poucos elementos por tela | `Login`, `Home` | **Lei da proximidade** (Gestalt) e **Efeito da estética e usabilidade**: interfaces limpas são percebidas como mais fáceis de usar. |
| **Visual calmo e suave**, coerente com o tema de bem-estar | Identidade geral | **Design emocional**: o estilo reforça o propósito do serviço (relaxamento) e gera confiança. |
| **Tipografia sem serifa** e títulos leves | Todas as telas | Legibilidade em telas pequenas e hierarquia tipográfica clara. |
| **Ilustração única** na tela de login, sem decoração extra | `Login` | Identifica o serviço sem desviar a atenção do formulário. |
| **Modal com fundo desfocado** na confirmação | `Confirmar` | Direciona o foco para a decisão atual e reduz distrações. |

### 3.3 Objetividade

> *Comunicar com clareza, sem ambiguidade, e dar retorno a cada ação.*

| Decisão | Onde aparece | Fundamento |
|---|---|---|
| **Textos curtos e diretos**: "Selecione uma data", "Agendar", "Confirmar agendamento?" | Todas as telas | **Heurística nº 2** (correspondência entre o sistema e o mundo real): linguagem do usuário, sem jargões. |
| **Estado de cada horário visível** (Disponível / Reservado), com botão diferente para cada caso | `Agenda` | **Heurística nº 1** (visibilidade do status do sistema) e **reconhecimento em vez de memorização**. |
| **Confirmação antes de finalizar**, com resumo (data, horário, profissional, local) | `Confirmar` | **Heurística nº 5** (prevenção de erros) e **nº 3** (controle e liberdade): o usuário pode conferir e cancelar. |
| **Destaque dourado** no horário recém-reservado | `Agenda2` | **Efeito Von Restorff**: o elemento diferente é lembrado. Funciona como retorno visual da ação concluída. |
| **Regra de negócio explícita**: "até 2 sessões na semana" | `Home` | Gerenciamento de expectativas: informar antes evita frustração depois. |
| **Estrutura repetida nas linhas da agenda** (número, ícone de relógio, horário, status, ação) | `Agenda` | **Consistência e padrões** (Heurística nº 4) e **Lei da similaridade** (Gestalt): itens iguais têm aparência igual. |
| **Data e contexto sempre no topo** da agenda | `Agenda`, `Agenda2` | Orientação do usuário: ele sabe onde está e em que dia está agendando. |

### 3.4 Consistência visual (UI)

- **Cores com função fixa:** verde para ação e disponibilidade, dourado para destaque e seleção, cinza suave para itens indisponíveis.
- **Componentes reutilizados:** botão primário, botão secundário em contorno, campo de texto, card de data, linha de horário e janela de confirmação.
- **Cantos arredondados e sombras leves** em todos os elementos interativos, para um visual uniforme e amigável.
- **Mesma estrutura de cabeçalho** (título + data) nas telas de agenda, o que cria continuidade entre elas.

---

## 4. Acessibilidade

O projeto considera os seguintes pontos, alinhados às diretrizes **WCAG**:

- **Informação além da cor:** o status dos horários é indicado por texto ("Disponível" / "Reservado") e por mudança de botão, não só pela cor.
- **Rótulos visíveis** nos campos de login (E-mail e Senha).
- **Alvos de toque grandes** nos cards de data e nos botões principais.
- **Linguagem simples** e fluxo previsível, útil para pessoas com menor familiaridade digital.

> ⚠️ **Pontos em verificação:** conferir no Figma o contraste dos textos (mínimo de 4,5:1 para texto normal, nível AA) e o tamanho mínimo da fonte nos campos do login e no modal.

---

## 5. Como navegar no protótipo

1. Abra o [protótipo no Figma](https://www.figma.com/design/lgE4jn71U3jt7HrMHjTqS8/Prototipo?node-id=0-1&t=4TOlho2HTOfVa57q-1)
2. Entre no **modo apresentação** (botão ▶ *Present*).
3. Na tela de **Login**, toque em **Entrar**.
4. Na **Home**, escolha uma das datas.
5. Na **Agenda**, toque em **Agendar** em um horário disponível.
6. Em **Confirmar**, toque em **Confirmar** para concluir (ou **Cancelar** para voltar).
7. Em **Agenda2**, veja o horário reservado em destaque.

### Telas do projeto

| # | Frame | Função |
|---|---|---|
| 1 | `Login` | Acesso ao app |
| 2 | `Home` | Saudação, profissional, local e escolha da data |
| 3 | `Agenda` | Lista de horários com status e ação |
| 4 | `Confirmar` | Resumo e confirmação do agendamento |
| 5 | `Agenda2` | Agenda atualizada com o registro do usuário |


---

## 7. Referências

- NIELSEN NORMAN GROUP. *10 Usability Heuristics for User Interface Design*. https://www.nngroup.com/articles/ten-usability-heuristics/
- LAWS OF UX. *Hick's Law, Fitts's Law, Jakob's Law, Von Restorff Effect, Aesthetic-Usability Effect, Law of Proximity, Law of Similarity*. https://lawsofux.com
- GOOGLE. *Material Design*. https://material.io
- W3C. *Web Content Accessibility Guidelines (WCAG)*. https://www.w3.org/WAI/standards-guidelines/wcag/
- FIGMA. *Figma Learn*. https://help.figma.com

---

<sub>Projeto acadêmico desenvolvido por Fabio Minami · UniFECAF · Disciplina Design UX/UI</sub>
