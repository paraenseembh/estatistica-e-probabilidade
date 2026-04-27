# SIGER — Sistema Inteligente de Gestão de Reembolsos

**Desafio baseado em caso real — EloGroup**

---

## Enunciado Formal

### Contexto

A EloGroup é uma consultoria de gestão e tecnologia com operações em diversas cidades do Brasil. Mensalmente, centenas de colaboradores submetem solicitações de reembolso por despesas incorridas em viagens, alimentação, transporte e outros itens relacionados ao trabalho.

O processo atual é manual e descentralizado: os colaboradores enviam e-mails com comprovantes anexados para seus gestores, que encaminham para a área administrativa, que por sua vez repassa ao financeiro. Esse fluxo gera retrabalho, perda de documentos, atrasos nos pagamentos e dificuldade de auditar as solicitações.

A liderança da EloGroup decidiu desenvolver o **SIGER** — um sistema web para digitalizar e automatizar o fluxo de reembolsos, garantindo rastreabilidade, conformidade com as políticas internas e integração com o setor financeiro.

---

### Escopo do Sistema

O SIGER deve suportar três perfis de usuário:

| Perfil | Responsabilidade |
|--------|-----------------|
| **Colaborador** | Submeter solicitações de reembolso com comprovantes |
| **Gestor** | Aprovar, aprovar parcialmente ou rejeitar solicitações da sua equipe |
| **Técnico Administrativo** | Validar conformidade das solicitações antes do pagamento |

O sistema deve implementar um fluxo de aprovação em duas etapas (Gestor → Técnico Adm.) antes de encaminhar ao financeiro.

---

### Entregas Esperadas

1. **Modelo de dados** — diagrama Entidade-Relacionamento (ER) ou modelo de classes com as principais entidades, atributos e relacionamentos
2. **Diagrama de fluxo** — representação do ciclo de vida de uma solicitação (estados e transições)
3. **Protótipo ou especificação de telas** — ao menos as telas de submissão de solicitação e painel do gestor
4. **Documento de requisitos** — descrição dos Requisitos Funcionais (RF) e Não Funcionais (RNF)

---

### Dica de Modelagem

Considere que uma solicitação de reembolso pode conter **múltiplos itens de despesa**, cada um com seu próprio comprovante, categoria e valor. O valor total da solicitação é a soma dos itens aprovados. Pense em como representar os diferentes **estados** da solicitação ao longo do fluxo de aprovação.

---

## Requisitos Funcionais

### Módulo Colaborador

| ID | Requisito |
|----|-----------|
| **RF01** | O sistema deve permitir que o colaborador crie uma nova solicitação de reembolso, informando data da despesa, descrição e valor. |
| **RF02** | O sistema deve permitir o upload de comprovante (imagem ou PDF) para cada item de despesa dentro de uma solicitação. |
| **RF03** | O sistema deve permitir que o colaborador categorize cada item de despesa por tipo: Transporte, Alimentação, Hospedagem, Material ou Outros. |
| **RF04** | O sistema deve permitir que o colaborador consulte o status atual de qualquer solicitação que tenha submetido. |
| **RF05** | O sistema deve exibir ao colaborador um histórico completo de suas solicitações, com filtros por período e status. |

---

### Módulo Aprovação — Gestor

| ID | Requisito |
|----|-----------|
| **RF06** | O sistema deve notificar o gestor (via e-mail e painel interno) sempre que uma solicitação de sua equipe for submetida para aprovação. |
| **RF07** | O sistema deve permitir que o gestor aprove integralmente uma solicitação, aprovando todos os seus itens de despesa. |
| **RF08** | O sistema deve permitir que o gestor aprove parcialmente uma solicitação, selecionando quais itens são aprovados e quais são rejeitados, com justificativa por item rejeitado. |
| **RF09** | O sistema deve permitir que o gestor vincule a solicitação a um centro de custo durante a etapa de aprovação. |
| **RF10** | O sistema deve exibir ao gestor um painel de pendências com todas as solicitações aguardando sua decisão, ordenadas por data de submissão. |

---

### Módulo Conformidade — Técnico Administrativo

| ID | Requisito |
|----|-----------|
| **RF11** | O sistema deve validar automaticamente se a data da despesa respeita a regra dos 90 dias (despesas com mais de 90 dias da data atual devem ser sinalizadas como fora do prazo). |
| **RF12** | O sistema deve verificar automaticamente se todos os itens aprovados pelo gestor possuem comprovante anexado, bloqueando o avanço caso algum comprovante esteja ausente. |
| **RF13** | O sistema deve permitir que o Técnico Administrativo devolva uma solicitação para correção pelo colaborador, com obrigatoriedade de informar o motivo da devolução. |
| **RF14** | O sistema deve permitir que o Técnico Administrativo aprove a conformidade de uma solicitação, liberando-a para processamento financeiro. |
| **RF15** | O sistema deve permitir que o Técnico Administrativo gere relatórios consolidados de solicitações por período, centro de custo, categoria de despesa e status. |

---

### Integração Financeira

| ID | Requisito |
|----|-----------|
| **RF16** | Após aprovação de conformidade pelo Técnico Administrativo, o sistema deve notificar automaticamente o setor financeiro com os dados da solicitação aprovada. |
| **RF17** | O sistema deve exportar os dados das solicitações aprovadas em formato estruturado (CSV ou JSON) para importação no sistema de pagamentos. |
| **RF18** | O sistema deve registrar a confirmação de pagamento emitida pelo financeiro, atualizando o status da solicitação para "Pago" e notificando o colaborador. |

---

## Requisitos Não Funcionais

| ID | Categoria | Descrição |
|----|-----------|-----------|
| **RNF01** | Segurança | O sistema deve autenticar usuários com login e senha, aplicando controle de acesso baseado em perfil (RBAC). Comprovantes devem ser armazenados com restrição de acesso por perfil. |
| **RNF02** | Rastreabilidade | Toda alteração de status de uma solicitação deve ser registrada em log com identificação do usuário responsável, data e hora da ação. |
| **RNF03** | Usabilidade | As principais operações (submeter solicitação, aprovar, validar conformidade) devem ser concluídas em no máximo 5 interações com o sistema. |
| **RNF04** | Disponibilidade | O sistema deve estar disponível 99% do tempo em horário comercial (07h–19h, dias úteis). |
| **RNF05** | Performance | A listagem de solicitações (painel do gestor e histórico do colaborador) deve ser carregada em até 3 segundos para volumes de até 1.000 registros por usuário. |

---

## Ciclo de Vida de uma Solicitação

```
[Rascunho] → [Submetida] → [Em Análise — Gestor]
                                    ↓
                    ┌───────────────┼───────────────┐
                    ↓               ↓               ↓
             [Aprovada]    [Aprovada Parcial]  [Rejeitada]
                    ↓               ↓
             [Em Conformidade — Téc. Adm.]
                    ↓               ↓
             [Aprovada Conf.]  [Devolvida]
                    ↓
             [Enviada ao Financeiro]
                    ↓
                 [Paga]
```

---

*Material didático complementar — baseado em desafio real da EloGroup.*
