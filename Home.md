## Termo de Abertura

### Controle de versões

| Versão | Data | Autor | Nota de revisão |
| :---: | :---: | :---: | :---: |
| 0.1 | 18/11/2025 | João Pedro | Criação e aprovação inicial da TAP |
| 0.1 | 19/11/2025 | André Roberto Tavares | Fazendo versão da TAP no Git, e finalizando a TAP |
### Objetivo
Documento para formalizar o projeto, alinhando ONGs e Equipe quanto ao escopo e ao requisito crucial de segurança e persistência de dados.

### Justificativa
O objetivo do projeto é não só facilitar o cadastro de animais disponíveis para adoção, como também permitir o cadastro de perfis de tutores interessados na adoção, facilitando assim uma comunicação entre ambas as partes

### Prazo
13 dias

### Descrição do projeto
O projeto “Adoção Pet” é uma inovação no mundo animal, permitindo que uma pessoa interessada em adotar um pet acesse o nosso site, e escolha o pet desejado, para este site funcionar perfeitamente, é necessário que haja os seguintes requisitos

---

**Requisitos Funcionais (RF):**

---
Tela para cadastro de PET 
| ID | Requisito Funcional | Descrição |
| :---: | :---: | :---: |
| RF01 | Cadastrar Informações do Pet |Na tela de cadastro deve ter abas para inserção de informações do animal, como o nome, idade, raça, sexo, necessidades especiais, etc. |
| RF02 | Inserção de imagens ou vídeos do Pet | Poder inserir fotos e/ou vídeos do pet para adoção. |
| RF03 | Localização e contato | Deve-se informar a localização do pet (abrigo, casa e etc) e o contato do responsável pelo pet no cadastro. |
| RF04 | Visualização de Histórico | Deve-se informar o status atual do pet, se está disponível, em processo de adoção ou se já foi adotado. |
| RF05 | Status do Pet | O usuário deve conseguir clicar em links (e-mail e celular) no Footer para iniciar contato. |
| RF06 | Situação de saúde do Pet |Deve-se informar se o Pet já está vacinado, castrado e vermifugado. |

---
Tela para cadastro e gerenciamento de tutores interessados 
| ID | Requisito Funcional | Descrição |
| :---: | :---: | :---: |
| RF01 | Cadastrar informações do Interessado | Deve-se poder criar um perfil para o tutor interessado em adoção, tendo informações básicas como: nome, idade, contato, endereço, preferências de animal. |
| RF02 | Histórico | Visualização de histórico de adoções ou tentativas de adoções de pets. |
| RF03 | Lista de favoritos/interesse | Possibilidade de adicionar pets em lista de favoritos ou de interesses. |

---
Tela para pedidos–
| ID | Requisito Funcional | Descrição |
| :---: | :---: | :---: |
| RF01 | Enviar pedido  | Permite os interessados a mandar um pedido de adoção ao tutor. |
| RF02 | Acompanhamento do pedido | Uma função que permite o tutorinteressado a acompanhar o status dopedido de adoção, sendo 3 status: Em Análise, Aprovado, Negado. |
| RF03 | Notificações | Uma aba de notificações para o tutor interessado, recebendo notificações de mudança de status, o andamento de processo de adoção. |

---
Visualizar Animais disponíveis
| ID | Requisito Funcional | Descrição |
| :---: | :---: | :---: |
| RF01 | Consulta de animais disponíveis | Poder consulta a lista de animais cadastrados por região ou por todo o país. |
| RF02 | Filtros | Deve-se poder filtrar os animais por raça, porte, espécie, idade, sexo e status. |
| RF03 | Lista de favoritos/interesse | Poder visualizar detalhes de cada animal, incluindo histórico, fotos/vídeos e informações do responsável pelo animal. |


**Requisitos Não Funcionais (RNF):**

| ID | Requisito Não Funcional | Descrição |
| :---: | :---: | :---: |
| RNF01 | Responsividade | O portfólio deve ser totalmente responsivo, adaptando-se a dispositivos móveis (smartphones e tablets) e desktops. |
| RNF02 | Performance | O tempo de carregamento da página deve ser rápido (preferencialmente abaixo de 3 segundos). |
| RNF03 | Compatibilidade | O portfólio deve ser compatível com os principais navegadores modernos (Chrome, Firefox, Edge, Safari). |
| RNF04 | Usabilidade | A interface deve ser intuitiva e de fácil compreensão para o usuário. |
| RNF05 | Manutenibilidade | O código deve ser bem estruturado e documentado para facilitar futuras atualizações. |

### Equipe do projeto

| Nome | Responsabilidade | Nível de autoridade |
| :---: | :---: | :---: |
| Arthur Angelus | Desenvolvedor Front end | Desenvolver a interface do site e integrar com o BD |
| João Pedro | Desenvolvedor Back End | Desenvolver as funcionalidades do site e integrar com o BD |
| André Roberto Tavares | DBA | Modelar o banco de dados e criar tabelas de relacionamento |

### Gerente do Projeto:
André Roberto Tavares

### Patrocinador:
ONGs de adoção de pets

### StakeHolders:




### Premissas e Restrições

**Premissas:**
*   Será feito em HTML, CSS e JavaScript puro (sem *frameworks* de *frontend* complexos).
*   O *deploy* final será realizado via **GitHub Pages**.

**Restrições:**
*   **Tecnológica:** Uso restrito a .
*   **Orçamento:** R$
*   **Prazo:** O prazo máximo é de 13 dias úteis.

### Marcos
| Marcos | Previsão |
| :---: | :---: |
| Criação da documentação | 19/11/2025 |
| WireFrame |19/11/2025 |
| Mapa conceitual e lógico | 24/11/2025 |
| Montagem do banco de dados pronta | 25/11/2025 |
| Html modelado (Estrutura) | 24/10/2025 |
| CSS pronto (Estilização) | 24/10/2025 |
| Javascript pronto (Script) | 27/10/2025 |
| Ajustes finais (Responsividade, JS) | 27/10/2025 |
| Testes (Funcionais e de Usabilidade) | 27/10/2025 |
| Postagem (Deploy no GitHub Pages) | 28/10/2025 |

### Riscos
| Risco Identificado | Probabilidade | Impacto | Mitigação |
| :---: | :---: | :---: | :---: |
| Atrasos na entrega | Alta | Alta | Organização correta ou aumentar o prazo |

### Entregáveis
| Item | Componentes | Descrição |
| :---: | :---: | :---: |
| Documentação | Protótipo, Descrição, documentação, e etc | Protótipo: Visão inicial de como o projeto deveria ficar, descrição de tudo do projeto,  e etc|
|Codigo | Html, CSS, Javascript |  Estrutura, visual e funções, entrega do código completo |

### Fluxo de caixa do projeto 

**Entradas:**
**Orçamento: R$00,00**

**Saídas:**

| Cargo | Preço/hr |  Horas por dia | Dias de trabalho | Total |
| :---:  | :---:  | :---: | :---: | :---: |
| Desenvolvedor Fullstack JR | R$18.75 | 6 horas | 4 dias | R$ 450,00 |
| Designer | R$ 15,58 | 2 horas | 2 dias | R$ 62,32 |
| Reserva de Contingência | | | | R$70,00 | 
