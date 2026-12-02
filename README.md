[README (1).md](https://github.com/user-attachments/files/35743825/README.1.md)
# FinanTrack

Sistema web de **controle financeiro pessoal** para registrar receitas e despesas, gerenciar contas, acompanhar metas e visualizar relatórios em gráficos.

> Projeto acadêmico desenvolvido para a disciplina de \*\*Desenvolvimento de Interfaces\*\* (Ciência da Computação).

## Sumário

* [Funcionalidades](#funcionalidades)
* [Tecnologias utilizadas](#tecnologias-utilizadas)
* [Como executar](#como-executar)
* [Acesso ao sistema](#acesso-ao-sistema)
* [Estrutura do projeto](#estrutura-do-projeto)
* [Como os dados são armazenados](#como-os-dados-são-armazenados)
* [Acessibilidade e responsividade](#acessibilidade-e-responsividade)
* [Limitações conhecidas](#limitações-conhecidas)
* [Melhorias futuras](#melhorias-futuras)
* [Autor](#autor)

## Funcionalidades

|Página|O que faz|
|-|-|
|**Login**|Autenticação de demonstração com proteção das demais páginas|
|**Dashboard**|Saldo, total de receitas e despesas, gráfico de rosca e cadastro rápido de transações|
|**Transações**|Histórico completo com busca por texto e filtros por tipo, data e conta|
|**Relatórios**|Filtro por período (30 dias, 3 meses, 6 meses, 1 ano ou todo o período), gráfico de evolução, gráfico de despesas por categoria e resumo geral|
|**Contas**|Cadastro de contas (corrente, poupança, digital, carteira, investimento) com saldo inicial|
|**Metas financeiras**|Criação de metas, registro de contribuições, barra de progresso e histórico|
|**Feed de Dicas**|Carrossel com dicas de educação financeira|
|**Configurações**|Alternância entre **modo claro e escuro** e formulário de contato (simulado)|

### Regras de negócio implementadas

* Receitas somam e despesas subtraem do saldo da **conta selecionada**.
* Ao excluir uma transação, o efeito no saldo da conta é **desfeito**.
* Uma conta **não pode ser excluída** se houver transações ou contribuições de metas vinculadas a ela.
* Valores são validados (obrigatórios e maiores que zero) antes de salvar.
* A preferência de tema é salva e aplicada em todas as páginas.

## Tecnologias utilizadas

* **HTML5** com tags semânticas (`header`, `nav`, `main`, `section`, `article`, `aside`, `footer`)
* **CSS3** puro: Flexbox, Grid, media queries e tema claro/escuro via atributo `data-theme`
* **JavaScript** (ES6+) puro, sem frameworks
* [**Chart.js**](https://www.chartjs.org/), carregado por CDN, para os gráficos
* **Google Fonts**: Inter e Manrope
* **localStorage** para persistência dos dados no navegador

## Como executar

Não é necessário instalar nada.

1. Baixe ou clone o projeto.
2. Abra o arquivo `login.html` em um navegador (Chrome, Edge, Firefox etc.).
3. Entre com as credenciais abaixo.

> É preciso ter \*\*conexão com a internet\*\* para carregar o Chart.js, as fontes do Google e as imagens do Feed de Dicas.

Opcionalmente, rode com um servidor local (por exemplo, a extensão *Live Server* do VS Code).

## Acesso ao sistema

As credenciais são fixas e servem apenas para demonstração:

|Campo|Valor|
|-|-|
|Usuário|`admin`|
|Senha|`123456`|



## Estrutura do projeto

```
Finantrack/
├── login.html               # Tela de entrada
├── index.html               # Dashboard
├── transacoes.html          # Histórico e filtros
├── relatorios.html          # Gráficos e indicadores
├── contas.html              # Gerenciamento de contas
├── metas.html               # Metas financeiras
├── feed-dicas.html          # Carrossel de dicas
├── configuracoes.html       # Tema e contato
├── style.css                # Estilos de todas as páginas
├── script.js                # Lógica do Dashboard
├── script-transacoes.js     # Lógica da página de transações
├── script-relatorios.js     # Gráficos e período dos relatórios
├── script-contas.js         # Lógica das contas
├── script-metas.js          # Lógica das metas e contribuições
├── script-feed.js           # Carrossel de dicas
├── script-login.js          # Validação do login
├── script-protecao.js       # Bloqueia acesso sem sessão e trata o botão Sair
└── script-configuracoes.js  # Tema claro/escuro e formulário de contato
```

Cada página possui seu próprio arquivo JavaScript. Os scripts `script-protecao.js` e `script-configuracoes.js` são reutilizados em várias páginas.

## Como os dados são armazenados

Os dados ficam no **localStorage** do navegador, em formato JSON:

|Chave|Conteúdo|
|-|-|
|`finantrack-transacoes`|Lista de transações|
|`finantrack-contas`|Lista de contas e saldos|
|`finantrack-metas`|Metas e suas contribuições|
|`finantrack-tema`|Tema escolhido (`claro` ou `escuro`)|
|`finantrack-sessao`|Indica se há login ativo|
|`finantrack-usuario`|Nome do usuário logado|

Exemplo de transação:

```json
{
  "descricao": "Salário",
  "valor": 3000,
  "tipo": "receita",
  "data": "2026-11-25",
  "categoria": "Outros",
  "contaId": "uuid-da-conta"
}
```

Para visualizar ou limpar os dados: DevTools (F12) → **Application** → **Local Storage**.

## Acessibilidade e responsividade

* Rótulos (`label`) associados a todos os campos, incluindo filtros com a classe `sr-only`
* `aria-live`, `role="alert"` e `aria-pressed` em mensagens e botões de estado
* Textos alternativos (`alt`) nas imagens e `aria-label` nos gráficos
* Foco visível por teclado (`:focus-visible`)
* Layout adaptável a diferentes telas com media queries (1050px, 750px e 550px)
* Idioma da página declarado (`lang="pt-BR"`)

## Limitações conhecidas

Por ser um projeto acadêmico sem back-end, existem limitações assumidas:

* **Autenticação simulada:** usuário e senha ficam no código-fonte; não há segurança real.
* **Dados locais:** ficam apenas no navegador usado e não sincronizam entre dispositivos.
* **Contribuições de metas** não debitam o saldo da conta de origem.
* O **saldo do Dashboard** considera apenas receitas menos despesas, sem o saldo inicial das contas.
* Alguns textos digitados são inseridos com `innerHTML` (Dashboard e Metas), o que seria um risco de XSS em produção.
* O **formulário de contato** apenas exibe uma confirmação na tela, sem enviar e-mail.
* Funções repetidas (como `formatarMoeda`) existem em mais de um arquivo.

## Melhorias futuras

* \[ ] Back-end com API e banco de dados (Node.js + MySQL/PostgreSQL)
* \[ ] Autenticação real com cadastro de usuários e senhas criptografadas
* \[ ] Debitar o valor da conta ao registrar contribuição em meta
* \[ ] Unificar funções comuns em um arquivo `utils.js`
* \[ ] Usar variáveis CSS para simplificar os temas claro e escuro
* \[ ] Edição de transações, contas e metas
* \[ ] Exportação de relatórios em PDF/CSV
* \[ ] Prazos e alertas nas metas

## Autor

**Davi Vidal Marques Pedrosa**
Curso de Ciência da Computação — CEUB
Disciplina: Desenvolvimento de Interfaces
Contato: davi.pedrosa@sempreceub.com

