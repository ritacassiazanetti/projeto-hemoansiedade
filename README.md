> [!NOTE]
> **Nota sobre Crédito Institucional e Fomento:** A presença do logotipo do **CNPq** neste projeto atende a uma solicitação da idealizadora da pesquisa clínica, refletindo o vínculo acadêmico do instrumento de avaliação.
>
> **Esclarece-se, para fins de transparência acadêmica, que o desenvolvimento técnico e  a arquitetura de dados foram realizados de forma independente pela aluna responsável, a qual não possui bolsa de pesquisa, auxílio financeiro ou fomento direto por parte da referida agência ou de outras instituições.**


# projeto-hemoansiedade\
**Projeto HemoAnsiedade — Protótipo de Software**\
**Software desenvolvido para fins acadêmicos e institucionais, sem registro formal de patente ou licença comercial vinculada.**\
**Objetivo:** Digitalizar e automatizar a aplicação do Inventário de Autoavaliação de Ansiedade para pacientes em tratamento de hemodiálise. 
A solução busca promover a inclusão digital de forma acessível e clinicamente relevante, 
com arquitetura preparada para futura integração aos sistemas institucionais do Ministério da Saúde.

**Idealização / Concepção:** Profa. Dra. Fabiana de Souza Orlandi\
**Desenvolvimento Low-Code (End-to-End) e UI/UX Design:** Rita de Cassia Zanetti Marchi\
**Instituição:** Universidade Federal de São Carlos (UFSCar)\
**Front-end / Interface:** Microsoft Power Apps\
**Linguagem de Fórmulas:** Power Fx\
**Microsoft Power Platform (Web, Android e iOS via Power Apps Mobile)**\
**Banco de Dados: Microsoft SharePoint (Listas Relacionais)**

**Status atual:** Pausado. No aguardo de etapas futuras (MVP funcional concluído)\
**Nível de validação:** 0 - O protótipo encontra-se totalmente funcional, realizando o fluxo completo de preenchimento, cálculo/processamento e gravação estruturada dos dados no banco de dados.\
**Testes realizados:** O protótipo funcional do aplicativo em andamento foi apresentado à idealizadora, obtendo avaliação positiva quanto à interface, usabilidade e aderência aos objetivos propostos.\
**Aviso de Uso Clínico:** Esta versão destina-se apenas à demonstração técnica e simulação de ambiente. O protótipo ainda não está liberado para aplicação direta com pacientes/usuários finais.\
**O código-fonte e os arquivos da aplicação encontram-se disponibilizados neste repositório no estágio atual de desenvolvimento para fins de registro, transparência e continuidade futura.**\
**Mês / Ano de desenvolvimento:** 05/2026 à 09/2026

**Notificação e Relatório Automatizado:** Ao acionar o comando de gravação, o sistema envia automaticamente uma cópia estruturada das respostas ao profissional de saúde responsável pela avaliação psicológica do paciente. O relatório transcreve cada questão, sua respectiva pontuação individual e o escore total obtido, permitindo identificar rapidamente os itens de maior impacto e fundamentar a definição de estratégias terapêuticas personalizadas.

**Abaixo, exemplo do e-mail gerado ao profissional de saúde:**
<details>
<summary><strong>📋 Clique aqui para visualizar a estrutura completa do e-mail </strong></summary>

**Título do e-mail:**  Autoavaliação de Ansiedade em Hemodiálise\
(Abaixo, corpo do e-mail)

Olá, segue Avaliação Final do Paciente: Nome do Paciente

1. Você sente dificuldade para se concentrar? = 3
2. Você se sente nervoso(a), ansioso(a) ou agitado(a) com facilidade? = 3
3. Você fica nervoso(a), com medo ou pavor de agulhas? = 2
4. Você fica nervoso(a), assustado(a) ou com medo da hemodiálise? = 3
5. Você se preocupa que a hemodiálise sobrecarregue a situação financeira da sua família? = 2
6. Você se preocupa que a hemodiálise afete suas atividades sociais? = 3
7. Você se sente preocupado(a) que a sua doença possa piorar a qualquer momento? = 2
8. Você sente sua mente inquieta (muitos pensamentos)? = 3
9. Você sente medo sem motivo? = 2
10. Você sente medo de perder o controle ou entrar em crise? = 3
11. Você sente muita dificuldade para relaxar? = 2
12. Você se sente impaciente e se estressa com os(as) outros(as) ao seu redor? = 3

Pontuação Total: 31

</details>

**Abaixo, estrutura do banco de dados sharepoints denominado: HemoAvaliacaoAnsiedade**
<details>
<summary><strong>📋 Clique aqui para visualizar a estrutura completa de campos do SharePoint (47 colunas)</strong></summary>


 

| Nome do Campo | Tipo do Campo | Obrigatória | Descrição Funcional |
| :--- | :--- | :--- | :--- |
| `ID` | Número (Auto-incremental) | Sim | Chave primária (PK) gerada automaticamente pelo SharePoint para identificar cada avaliação. |
| `Titulo` | Texto com uma linha | Sim | Armazena o nome do instrumento de avaliação (*Inventário de Autoavaliação de Ansiedade para Pacientes em Hemodiálise*). |
| `ChavePaciente` | Texto com uma linha | Não | Identificador único (FK) utilizado para vincular múltiplas avaliações ao mesmo paciente. |
| `NomePaciente` | Texto com uma linha | Sim | Nome completo do paciente avaliado. |
| `DataNascimento` | Data e Hora | Sim | Data de nascimento do paciente. |
| `Sexo` | Texto com uma linha / Opção | Não | Sexo biológico ou gênero informado pelo paciente. |
| `DataAvaliacao` | Data e Hora | Sim | Data em que a autoavaliação de ansiedade foi aplicada. |
| `Pergunta1` | Texto com uma linha | Sim | Enunciado do item 1 (*"Você sente dificuldade para se concentrar?"*). |
| `Resposta1` | Número | Sim | Pontuação atribuída à Pergunta 1 (nome interno: `ValorP1`). |
| `Pergunta2` | Texto com uma linha | Sim | Enunciado do item 2 da escala de ansiedade. |
| `Resposta2` | Número | Sim | Pontuação atribuída à Pergunta 2 (nome interno: `ValorP2`). |
| `Pergunta3` | Texto com uma linha | Sim | Enunciado do item 3 da escala de ansiedade. |
| `Resposta3` | Número | Sim | Pontuação atribuída à Pergunta 3 (nome interno: `ValorP3`). |
| `Pergunta4` | Texto com uma linha | Sim | Enunciado do item 4 da escala de ansiedade. |
| `Resposta4` | Número | Sim | Pontuação atribuída à Pergunta 4 (nome interno: `ValorP4`). |
| `Pergunta5` | Texto com uma linha | Sim | Enunciado do item 5 da escala de ansiedade. |
| `Resposta5` | Número | Sim | Pontuação atribuída à Pergunta 5 (nome interno: `ValorP5`). |
| `Pergunta6` | Texto com uma linha | Sim | Enunciado do item 6 da escala de ansiedade. |
| `Resposta6` | Número | Sim | Pontuação atribuída à Pergunta 6. |
| `Pergunta7` | Texto com uma linha | Sim | Enunciado do item 7 (*"Você se sente preocupado(a) que a sua doença possa piorar a qualquer momento?"*). |
| `Resposta7` | Texto com uma linha | Sim | Valor/pontuação atribuída à Pergunta 7 (armazenada como texto no SharePoint). |
| `Pergunta8` | Texto com uma linha | Sim | Enunciado do item 8 (*"Você sente sua mente inquieta (muitos pensamentos)?"*). |
| `Resposta8` | Número | Sim | Pontuação atribuída à Pergunta 8. |
| `Pergunta9` | Texto com uma linha | Sim | Enunciado do item 9 (*"Você sente medo sem motivo?"*). |
| `Resposta9` | Número | Sim | Pontuação atribuída à Pergunta 9. |
| `Pergunta10` | Texto com uma linha | Sim | Enunciado do item 10 (*"Você sente medo de perder o controle ou entrar em crise?"*). |
| `Resposta10` | Número | Sim | Pontuação atribuída à Pergunta 10. |
| `Pergunta11` | Texto com uma linha | Sim | Enunciado do item 11 (*"Você sente muita dificuldade para relaxar?"*). |
| `Resposta11` | Número | Sim | Pontuação atribuída à Pergunta 11. |
| `Pergunta12` | Texto com várias linhas | Sim | Enunciado do item 12 (*"Você se sente impaciente e se estressa com os(as) outros(as) ao seu redor?"*). |
| `Resposta12` | Texto com uma linha | Sim | Valor/pontuação atribuída à Pergunta 12 (armazenada como texto no SharePoint). |
| `HoraAvaliacaoI` | Data e Hora | Não | Data e hora de início do preenchimento da autoavaliação. |
| `HoraAvaliacaoF` | Data e Hora | Não | Data e hora de término do preenchimento da autoavaliação. |
| `PontuacaoTotal` | Texto com uma linha | Não | Escore final somado das respostas da autoavaliação de ansiedade. |
| `Modificado` | Data e Hora | Não | Metadado nativo do SharePoint com a data/hora da última alteração do registro. |
| `Criado` | Data e Hora | Não | Metadado nativo do SharePoint com a data/hora de criação do registro. |
| `Criado por` | Pessoa ou Grupo | Não | Metadado nativo do SharePoint com o usuário que criou o registro. |
| `Modificado por` | Pessoa ou Grupo | Não | Metadado nativo do SharePoint com o usuário que realizou a última edição. |


**Nota**: As colunas Modificado, Criado, Criado por e Modificado por são campos padrão gerados automaticamente pelo sistema do SharePoint.
</details>


