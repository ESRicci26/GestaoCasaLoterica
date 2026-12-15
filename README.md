# Gestão de Casa Lotérica

Aplicação web para gestão financeira e operacional de **casas lotéricas**: caixas e operadores, sangrias com detalhamento de cédulas,
vendas (PDV) com **pagamento simulado** (PIX, débito, crédito, dinheiro, transferência e fiado), bolões, estoque, contas a receber/pagar,
saldos, painel gerencial, métricas por operador e auditoria.

## Tecnologias

| Item | Escolha |
|---|---|
| Linguagem / build | Java 21, Maven |
| Framework | Spring Boot 3.3.5 (Web, Thymeleaf, JDBC) |
| Acesso a dados | **JdbcTemplate** (sem JPA) |
| Banco | PostgreSQL 14+ |
| Senhas | BCrypt (`spring-security-crypto`) |
| Frontend | Thymeleaf, HTML/CSS/JS próprios, layout responsivo (menu recolhível no celular) |
| Lombok | **Não utilizado** (getters/setters escritos) |
| Pacote base | `br.com.javaricci` |

## Como executar

1. **Pré-requisitos:** JDK 21, Maven 3.9+, PostgreSQL 14+.
2. **Banco de dados** (3 scripts na pasta `banco/`):
   ```bash
   ./banco/executar_tudo.sh postgres localhost
   # ou manualmente:
   psql -U postgres -f banco/01_criar_banco.sql                              # cria o database gestaocasaloterica
   psql -U postgres -d gestaocasaloterica -f banco/02_criar_tabelas.sql      # cria as tabelas
   psql -U postgres -d gestaocasaloterica -f banco/03_dados_iniciais.sql     # popula as tabelas de domínio
   ```
**Se utilizar o DUMP que está na pasta banco "gestaocasaloterica.sql" não precisa executar os script acima, exceto a criação do database.**
   
3. **Configuração:** `src/main/resources/application.properties` (ou variáveis `BANCO_URL`, `BANCO_USUARIO`, `BANCO_SENHA`).
4. **Subir a aplicação:**
   ```bash
   mvn spring-boot:run
   ```
5. Acesse <http://localhost:8080>. Primeiro acesso: `admin@gestaocasaloterica.com.br` / `$#@ricci` (criado automaticamente; **troque a senha**).
6. Testes unitários do pagamento simulado: `mvn test` (não exigem banco).

Usuário: esricci26@gmail.com
Senha: '$#@ricci'
Perfil: Administrador

Usuário: carlos@jogocerto.com.br
Senha: 'CarlosAdmin@123'
Perfil: Administrador

Usuário: ana@jogocerto.com.br
Senha: 'Fin@12345'
Perfil: Financeiro

Usuário: joana@jogocerto.com.br
Senha: 'Caixa@456'
Perfil: Operador de Caixa

Usuário: maria@jogocerto.com.br
Senha: 'Gerente@123'
Perfil: Gerente

Usuário: pedro@jogocerto.com.br
Senha: 'Caixa@123'
Perfil: Operador de Caixa


## Arquitetura (Clean / Hexagonal)

```
br.com.javaricci
├── dominio                      <- núcleo: não depende de Spring Web nem de JDBC
│   ├── modelo                   entidades (POJOs sem Lombok)
│   ├── repositorio              PORTAS de saída (interfaces): RepositorioCrud, CatalogoDominio, ConsultasGerenciais...
│   ├── visao                    read models (records) para telas e relatórios
│   ├── evento / excecao / constante
├── aplicacao                    <- casos de uso (regras de negócio)
│   ├── servico                  ServicoCrud (Template Method), CaixaServico, VendaServico, LiquidacaoServico, EstoqueServico...
│   ├── pagamento                Strategy + Factory + Template Method + Builder do pagamento simulado
│   ├── caixa                    State do caixa (aberto/fechado) e comando de lançamento
│   └── comando                  Commands (ComandoVenda, ComandoLiquidacao)
├── infraestrutura               <- ADAPTADORES
│   ├── persistencia             RepositorioJdbcBase + um *RepositorioJdbc por tabela (JdbcTemplate)
│   ├── configuracao             Web, BCrypt, inicializador do administrador
│   └── evento                   OuvinteAuditoria (Observer)
└── apresentacao                 <- adaptadores de entrada (web)
    ├── controlador              ControladorCrudBase + controladores específicos
    ├── visao / seguranca        metadados de formulário, sessão e interceptador de login
```
A regra de dependência aponta sempre para dentro: `apresentacao → aplicacao → dominio ← infraestrutura`.

### Padrões de projeto utilizados

| Padrão | Onde |
|---|---|
| **Strategy** | `ProcessadorPagamento` e suas implementações (Dinheiro, PIX, Débito, Crédito, Transferência, Fiado) |
| **Factory / Registry** | `FabricaProcessadorPagamento` (escolhe a estratégia pelo código da forma de pagamento); `FabricaEstadoCaixa` |
| **Template Method** | `ServicoCrud`, `RepositorioJdbcBase`, `ControladorCrudBase`, `ProcessadorPagamentoBase`, `ProcessadorCartaoBase` |
| **State** | `EstadoCaixa` (`CaixaAberto` / `CaixaFechado`) |
| **Builder** | `SolicitacaoPagamento.construtor()` |
| **Repository / Ports & Adapters** | interfaces em `dominio.repositorio`, implementações JDBC em `infraestrutura.persistencia` |
| **Observer** | `EventoAuditoria` publicado pelos serviços e consumido por `OuvinteAuditoria` |
| **Command** | `ComandoVenda`, `ComandoLancamento`, `ComandoLiquidacao` |
| **Adapter** | `LeitorResultado` (ResultSet → tipos de domínio), repositórios JDBC |
| **Read Model (CQRS leve)** | `ConsultasGerenciais` separada dos repositórios de escrita |
| **Interceptor / Front Controller** | `AutenticacaoInterceptador`; `ManipuladorExcecoes` (ControllerAdvice) |

### SOLID em poucas linhas
* **S** – cada serviço tem uma responsabilidade (caixa, venda, liquidação, estoque, painel).
* **O** – nova forma de pagamento = uma linha na tabela `forma_pagamento` + uma classe `ProcessadorPagamento`; nada existente muda.
* **L** – qualquer `ProcessadorPagamento` substitui outro; qualquer repositório JDBC honra `RepositorioCrud`.
* **I** – portas pequenas e específicas (`CatalogoDominio`, `ProvedorOpcoes`, `ConsultasGerenciais`).
* **D** – serviços dependem de interfaces do domínio; os adaptadores JDBC são injetados pelo Spring.

### Enums substituídos por tabelas
Não há `enum` Java. Valores de negócio estão em **tabelas de domínio** editáveis na tela *Administração → Tabelas de domínio*:
`forma_pagamento`, `tipo_movimento_caixa`, `status_caixa`, `status_titulo`, `tipo_titulo`, `tipo_produto`, `status_bolao`,
`status_pagamento`, `status_venda`, `perfil_usuario`, `tipo_conta_financeira`, `tipo_categoria`, `tipo_movimento_estoque`,
`bandeira_cartao` e `denominacao_cedula`. O código usa apenas as *chaves* (`CodigosDominio`), nunca a lista de valores.

## Modelo de dados (34 tabelas)

* **Domínio (15):** listadas acima.
* **Cadastros:** `empresa`, `usuario`, `operador`, `cliente`, `fornecedor`, `conta_financeira`, `categoria_financeira`, `produto`.
* **Estoque e bolão:** `movimentacao_estoque`, `bolao`.
* **Caixa:** `caixa`, `lancamento_caixa`, `lancamento_cedula` (detalhamento de notas/moedas).
* **Vendas e pagamentos:** `venda`, `venda_item`, `pagamento`.
* **Financeiro:** `titulo_financeiro` (a receber/pagar), `movimentacao_conta_financeira` (saldos das contas).
* **Auditoria:** `log_auditoria`.

## Regras de negócio principais

* **Caixa:** um operador só pode ter um caixa aberto e não pode haver dois caixas abertos com o mesmo número. Todo caixa nasce com um lançamento de *saldo inicial*.
* **Saldo da gaveta** = soma dos lançamentos **em dinheiro** que afetam saldo (entradas − saídas). PIX, cartão e fiado não entram na gaveta.
* **Sangria:** não pode exceder o saldo em dinheiro; pode ser apenas retirada, transferência para outro caixa aberto (gera reforço no destino) ou passar por uma conta financeira (ex.: *Boca de Lobo*). Se as notas forem detalhadas, o valor é a soma do detalhamento.
* **Fechamento:** informa o valor contado (ou detalha as notas); `diferença = contado − esperado` (negativa = **falta**, positiva = **sobra**) e alimenta a métrica *Faltas de Caixa*.
* **Venda (PDV):** valida caixa aberto, estoque e cotas do bolão; processa o pagamento simulado; baixa estoque, atualiza cotas (encerra o bolão ao esgotar), grava pagamento e lança a venda no caixa. Recusa de pagamento desfaz tudo (transação).
* **Bolão:** valor da cota × (1 + tarifa de serviço %); tarifa limitada a 35 %.
* **Fiado:** exige cliente, deixa o pagamento *Pendente* e cria um título a receber (30 dias).
* **Títulos:** só títulos *em aberto* podem ser liquidados/cancelados; a liquidação movimenta um caixa (lançamento *Recebimento/Pagamento de contas*) ou uma conta financeira.
* **Cancelamento de venda:** devolve estoque/cotas, estorna pagamentos, cancela o título fiado em aberto e lança *Estorno de venda* (somente com o caixa aberto).
* **Pagamento simulado:** cartão com final `0000` é recusado; final `9999` simula saldo/limite insuficiente; crédito até 12x com parcela mínima de R$ 5,00; dinheiro calcula troco; PIX gera *txid* e *copia e cola* fictícios.
* **Perfis:** áreas *Empresa, Usuários, Tabelas de domínio e Auditoria* são restritas a Administrador e Gerente.
* **Auditoria:** inclusão, alteração, exclusão, abertura/fechamento de caixa, vendas, liquidações e cancelamentos geram log.

## Estrutura do projeto

```
GestaoCasaLoterica/
├── banco/                 scripts SQL (01 banco, 02 tabelas, 03 dados iniciais, executar_tudo.sh)
├── src/main/java/...      código-fonte
├── src/main/resources/    application.properties, templates Thymeleaf, CSS e JS
├── src/test/java/...      testes unitários do pagamento
├── pom.xml
├── README.md
└── manual.md              manual do usuário com exemplos de cadastro
```

## Limitações conhecidas / próximos passos
* Integrações reais (PIX, TEF, CAIXA) não existem: o pagamento é uma simulação.
* Perfis restringem apenas áreas administrativas; permissões finas por operação podem ser acrescentadas no interceptador.
* Sem paginação nas listagens (tabelas com limite de 500 linhas apenas para log e estoque).
