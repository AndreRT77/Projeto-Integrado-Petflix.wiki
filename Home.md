## Termo de Abertura

### Controle de versões

| Versão | Data | Autor | Nota de revisão |
| :---: | :---: | :---: | :---: |
| 0.1 | 18/11/2025 | João Pedro | Criação e aprovação inicial da TAP |
| 0.2 | 19/11/2025 | André Roberto Tavares | Fazendo versão da TAP no Git, e finalizando a TAP |
| 0.3 | 26/11/2025 | André Roberto Tavares | Atualizando TAP |

### Objetivo
Documento para formalizar o projeto, alinhando ONGs e Equipe quanto ao escopo e ao requisito crucial de segurança e persistência de dados.

### Justificativa
O objetivo do projeto é não só facilitar o cadastro de animais disponíveis para adoção, como também permitir o cadastro de perfis de tutores interessados na adoção, facilitando assim uma comunicação entre ambas as partes

### Prazo
20 dias úteis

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


Tela para cadastro e gerenciamento de tutores interessados 
| ID | Requisito Funcional | Descrição |
| :---: | :---: | :---: |
| RF01 | Cadastrar informações do Interessado | Deve-se poder criar um perfil para o tutor interessado em adoção, tendo informações básicas como: nome, idade, contato, endereço, preferências de animal. |
| RF02 | Histórico | Visualização de histórico de adoções ou tentativas de adoções de pets. |
| RF03 | Lista de favoritos/interesse | Possibilidade de adicionar pets em lista de favoritos ou de interesses. |


Tela para pedidos–
| ID | Requisito Funcional | Descrição |
| :---: | :---: | :---: |
| RF01 | Enviar pedido  | Permite os interessados a mandar um pedido de adoção ao tutor. |
| RF02 | Acompanhamento do pedido | Uma função que permite o tutorinteressado a acompanhar o status dopedido de adoção, sendo 3 status: Em Análise, Aprovado, Negado. |
| RF03 | Notificações | Uma aba de notificações para o tutor interessado, recebendo notificações de mudança de status, o andamento de processo de adoção. |


Visualizar Animais disponíveis
| ID | Requisito Funcional | Descrição |
| :---: | :---: | :---: |
| RF01 | Consulta de animais disponíveis | Poder consulta a lista de animais cadastrados por região ou por todo o país. |
| RF02 | Filtros | Deve-se poder filtrar os animais por raça, porte, espécie, idade, sexo e status. |
| RF03 | Lista de favoritos/interesse | Poder visualizar detalhes de cada animal, incluindo histórico, fotos/vídeos e informações do responsável pelo animal. |

---
**Requisitos Não Funcionais (RNF):**

| ID | Requisito Não Funcional | Descrição |
| :---: | :---: | :---: |
| RNF01 | Responsividade | O site deve ser responsivo para multiplataformas. |
| RNF02 | Performance | O tempo de carregamento da página deve ser rápido (preferencialmente abaixo de 3 segundos). |
| RNF03 | Compatibilidade | O site deve ser compatível com os principais navegadores modernos (Chrome, Firefox, Edge, Safari). |
| RNF04 | Usabilidade | A interface deve ser intuitiva e de fácil compreensão para o usuário. |
| RNF05 | Manutenibilidade | O código deve ser bem estruturado e documentado para facilitar futuras atualizações. |
| RNF06 | Segurança  |O site deve ter segurança confiável, principalmente com os dados dos usuários, se baseando na LGPD.|
| RNF07 | Portabilidade |O Site deve ser acessível em multiplataformas, como: Computadores, tablets e celulares.|


| Nome | Responsabilidade | Nível de autoridade |
| :---: | :---: | :---: |
| Arthur Angelus | Desenvolvedor Front end | Desenvolver a interface do site e integrar com o BD |
| João Pedro | Desenvolvedor Back End | Desenvolver as funcionalidades do site e integrar com o BD |
| André Roberto Tavares | DBA | Modelar o banco de dados e criar tabelas de relacionamento |

### Gerente do Projeto:
André Roberto Tavares

### Patrocinador:
ONGs de adoção de pets
Senai

### StakeHolders:
André Roberto Tavares
Arthur Angelus
João Pedro
Leonid
Marcel
Yuri
Celso



### Premissas e Restrições

**Premissas:**
*   Será feito em HTML, CSS, Javascript e Mysql --

**Restrições:**
*   **Tecnológica:** Nenhuma.
*   **Orçamento:** R$ 4950,
*   **Prazo:** O prazo máximo é de 20 dias úteis.

### Marcos
| Marcos | Previsão |
| :---: | :---: |
| Criação da documentação (TAP, Requisitos) | 19/11/2025 |
| Wireframe | 25/11/2025 |
| Mapa Conceitual e Modelo Lógico do BD | 25/11/2025 |
| Criação do Banco de Dados | 26/11/2025 |
| Protótipo de alta fidelidade | 26/11/2025 |
| Desenvolvimento do Front-end (Telas Principais) | 01/12/2025 |
| Desenvolvimento do Back-end (CRUD, Autenticação) | 05/12/2025 |
| Integração Front-end + Back-end + BD | 09/12/2025 |
| Testes Funcionais e Correções | 12/12/2025 |
| Revisão Final, Documentação e Apresentação | 15/12/2025 |


### Riscos
| Risco Identificado | Probabilidade | Impacto | Mitigação |
| :---: | :---: | :---: | :---: |
| Atrasos na entrega | Alta | Alta | Organização correta, reuniões e etc |
| Erros na integração BD | Média | Alta | Testes unitários e revisão de modelo |
| Problemas de responsividade | Média | Média | Revisão de código, alteração e talvez recorrer a frameworks se for necessário|
| Falhas de segurança | Baixa | Alta | Revisão de código e testes |

### Entregáveis
| Item | Componentes | Descrição |
| :---: | :---: | :---: |
| Documentação | TAP, Project, Milestones, Issues, Daily, Documentação Readme.md| Documentos completos, versionados no Git |
| Código | HTML, CSS, JavaScript, SQL | Sistema funcional, modular e comentado |
| Banco de Dados | Scripts SQL, modelo conceitual e lógico, banco modelado | MySQL com todas as tabelas, índices e relacionamentos |
| Protótipo | Figma, protótipo de baixa e alta fidelidade | Interface visual aprovada e responsiva |

### Fluxo de caixa do projeto 

**Entradas:**
**Orçamento: R$4950,00**

**Saídas:**
- **Desenvolvimento Front-end (Arthur Angelus):** R$ 1.500,00  
- **Desenvolvimento Back-end (João Pedro):** R$ 1.500,00  
- **Modelagem e Banco de Dados (André Roberto Tavares):** R$ 1.500,00  
- **Reserva para contingência e imprevistos:** R$ 450,00  
**Total Saídas: R$ 4.950,00**