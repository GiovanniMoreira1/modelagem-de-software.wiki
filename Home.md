| **Identificação** | UC-01 - Cadastrar|
|-------------------|-------|
| **Função** | Permitir que o cliente crie uma conta no sistema informando seus dados pessoais |
| **Atores** | Cliente |
| **Pré-condição** | O sistema deve estar disponível para cadastro |
| **Pós-condição** | O cliente passa a possuir uma conta registrada no sistema |
| **Fluxo principal** | 1. O cliente acessa a funcionalidade de cadastro.<br>2. O sistema apresenta o formulário de cadastro.<br>3. O cliente preenche os dados solicitados.<br>4. O cliente confirma o envio das informações.<br>5. O sistema valida os dados informados.<br>6. O sistema confirma a criação da conta. |
| **Fluxo Alternativo** | — |
| **Fluxo Exceção** | 5a. Caso campos obrigatórios não sejam preenchidos, o sistema informa os campos faltantes e solicita correção.<br>6a. Caso o cliente já possua cadastro, o sistema informa que já existe uma conta com os dados informados. |

---

| **Identificação** | UC-02 - Realizar Login|
|-------------------|-------|
| **Função** | Permitir que o usuário acesse o sistema mediante autenticação |
| **Atores** | Usuário |
| **Pré-condição** | O usuário deve possuir cadastro no sistema |
| **Pós-condição** | Usuário autenticado no sistema |
| **Fluxo principal** | 1. O usuário acessa a funcionalidade de login.<br>2. O sistema solicita e-mail e senha.<br>3. O usuário informa suas credenciais.<br>4. O usuário confirma o acesso.<br>5. O sistema valida as informações.<br>6. O sistema permite acesso às funcionalidades do sistema. |
| **Fluxo Alternativo** | — |
| **Fluxo Exceção** | 3a. Caso campos obrigatórios não sejam preenchidos, o sistema solicita o preenchimento das informações.<br>5a. Caso as credenciais sejam inválidas, o sistema informa erro de autenticação. |

---

| **Identificação** | UC-03 - Consultar filme e sessões|
|-------------------|-------|
| **Função** | Permitir que o cliente visualize os filmes disponíveis e suas sessões |
| **Atores** | Cliente |
| **Pré-condição** | Filmes e sessões devem estar cadastrados no sistema |
| **Pós-condição** | Lista de filmes e sessões exibida ao cliente |
| **Fluxo principal** | 1. O cliente acessa a funcionalidade de consulta de filmes.<br>2. O sistema apresenta os filmes disponíveis.<br>3. O cliente seleciona um filme.<br>4. O sistema exibe as sessões disponíveis para o filme selecionado. |
| **Fluxo Alternativo** | — |
| **Fluxo Exceção** | 2a. Caso não existam filmes disponíveis, o sistema informa que não há filmes em cartaz.<br>4a. Caso não existam sessões disponíveis para o filme selecionado, o sistema informa a indisponibilidade. |

---

| **Identificação** | UC-04 - Reservar Assento |
|-------------------|-------|
| **Função** | Permitir que o cliente selecione uma sessão e reserve um assento disponível |
| **Atores** | Cliente |
| **Pré-condição** | Cliente deve estar logado no sistema, sessão existente e assentos disponíveis |
| **Pós-condição** | Assento reservado para o cliente |
| **Fluxo principal** | 1. O cliente seleciona um filme.<br>2. O cliente escolhe uma sessão.<br>3. O sistema apresenta os assentos disponíveis.<br>4. O cliente seleciona um assento.<br>5. O sistema confirma a reserva do assento. |
| **Fluxo Alternativo** | — |
| **Fluxo Exceção** | 4a. Caso o assento já esteja reservado, o sistema solicita que o cliente selecione outro assento.<br>5a. Caso não existam assentos disponíveis na sessão, o sistema informa a indisponibilidade. |

---

| **Identificação** | UC-05 - Comprar ingresso |
|-------------------|-------|
| **Função** | Permitir que o cliente realize a compra de um ingresso |
| **Atores** | Cliente / API de Pagamentos |
| **Pré-condição** | Sessão disponível e assento selecionado |
| **Pós-condição** | Ingresso confirmado para o cliente |
| **Fluxo principal** | 1. O cliente seleciona a opção de comprar ingresso.<br>2. O sistema apresenta os detalhes da compra.<br>3. O cliente confirma a compra.<br>4. O sistema solicita o processamento do pagamento à API de pagamentos.<br>5. O pagamento é aprovado.<br>6. O sistema confirma a compra do ingresso. |
| **Fluxo Alternativo** | 4a. Caso o pagamento esteja em processamento, o sistema aguarda confirmação. |
| **Fluxo Exceção** | 5a. Caso o pagamento seja recusado, o sistema informa a falha e cancela a compra. |

---

| **Identificação** | UC-06 - Gerenciar sessões |
|-------------------|-------|
| **Função** | Permitir que o administrador crie, altere ou remova sessões de filmes |
| **Atores** | Administrador |
| **Pré-condição** | Administrador autenticado no sistema |
| **Pós-condição** | Sessões atualizadas no sistema |
| **Fluxo principal** | 1. O administrador acessa a funcionalidade Gerenciar sessões.<br>2. O sistema apresenta as sessões cadastradas.<br>3. O administrador escolhe criar, editar ou remover uma sessão.<br>4. O administrador informa os dados necessários.<br>5. O sistema valida as informações.<br>6. O sistema confirma a atualização das sessões. |
| **Fluxo Alternativo** | — |
| **Fluxo Exceção** | 4a. Caso dados estejam incompletos, o sistema solicita correção.<br>5a. Caso as informações sejam inválidas, o sistema informa erro na operação. |

---

| **Identificação** | UC-07 - Gerenciar salas |
|-------------------|-------|
| **Função** | Permitir que o administrador cadastre, altere ou remova salas de cinema |
| **Atores** | Administrador |
| **Pré-condição** | Administrador autenticado no sistema |
| **Pós-condição** | Salas atualizadas no sistema |
| **Fluxo principal** | 1. O administrador acessa a funcionalidade Gerenciar salas.<br>2. O sistema apresenta as salas cadastradas.<br>3. O administrador escolhe cadastrar, editar ou remover uma sala.<br>4. O administrador informa os dados necessários.<br>5. O sistema valida as informações.<br>6. O sistema confirma a atualização das salas. |
| **Fluxo Alternativo** | — |
| **Fluxo Exceção** | 4a. Caso dados estejam incompletos, o sistema solicita correção.<br>5a. Caso as informações sejam inválidas, o sistema informa erro. |

---

| **Identificação** | UC-08 - Gerenciar relatórios |
|-------------------|-------|
| **Função** | Permitir que o administrador gere relatórios administrativos |
| **Atores** | Administrador |
| **Pré-condição** | Administrador autenticado no sistema |
| **Pós-condição** | Relatórios gerados e disponíveis para consulta |
| **Fluxo principal** | 1. O administrador acessa a funcionalidade Gerenciar relatórios.<br>2. O sistema apresenta as opções de relatórios.<br>3. O administrador seleciona o relatório desejado.<br>4. O sistema gera o relatório.<br>5. O sistema apresenta o relatório gerado. |
| **Fluxo Alternativo** | 3a. O administrador pode aplicar filtros para gerar o relatório desejado. |
| **Fluxo Exceção** | 4a. Caso ocorra falha na geração do relatório, o sistema informa erro. |

---

| **Identificação** | UC-09 - Exportar lista oficial |
|-------------------|-------|
| **Função** | Permitir exportar os dados oficiais de exibição e vendas |
| **Atores** | Administrador |
| **Pré-condição** | Dados de sessões e vendas disponíveis no sistema |
| **Pós-condição** | Lista oficial exportada com sucesso |
| **Fluxo principal** | 1. O administrador acessa a funcionalidade Exportar lista oficial.<br>2. O sistema prepara os dados necessários.<br>3. O sistema gera o arquivo de exportação.<br>4. O sistema confirma a exportação dos dados. |
| **Fluxo Alternativo** | 3a. O administrador pode selecionar o formato de exportação do arquivo. |
| **Fluxo Exceção** | 4a. Caso ocorra falha na exportação, o sistema informa erro. |

---

| **Identificação** | UC-10 - Visualizar relatórios |
|-------------------|-------|
| **Função** | Permitir visualizar relatórios gerados pelo sistema |
| **Atores** | Administrador |
| **Pré-condição** | Relatórios disponíveis no sistema |
| **Pós-condição** | Relatórios exibidos para análise |
| **Fluxo principal** | 1. O administrador acessa a funcionalidade Visualizar relatórios.<br>2. O sistema apresenta os relatórios disponíveis.<br>3. O administrador seleciona um relatório.<br>4. O sistema exibe o relatório selecionado. |
| **Fluxo Alternativo** | 3a. O administrador pode aplicar filtros para visualizar o relatório. |
| **Fluxo Exceção** | 4a. Caso o relatório esteja indisponível, o sistema informa erro. |



<img width="759" height="677" alt="Screenshot 2026-03-11 at 19 36 04" src="https://github.com/user-attachments/assets/1a029231-d1cf-4afd-a5ba-aa7d2103a778" />

