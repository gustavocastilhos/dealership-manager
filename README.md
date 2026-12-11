# AutoGestor (Dealership Manager)

Aplicação voltada para o gerenciamento de estoque automotivo e controle financeiro de revendas de veículos seminovos e multimarcas de pequeno e médio porte. O projeto nasceu para substituir anotações em papel e planilhas complexas por uma interface rápida, de alto contraste e pensada para a rotina dinâmica do pátio — onde tudo precisa estar acessível em até dois cliques.

🔗 **Deploy Web (MVP):** [dealership-manager-nu.vercel.app](https://dealership-manager-nu.vercel.app/)  
🎨 **Protótipo no Figma:** [Acessar design no Figma](https://www.figma.com/design/bQGSxmkrfhsn2VzJwg7gf7/Untitled?node-id=36-4)

---

## Sobre o Projeto

No cotidiano das lojas de veículos, informações de entrada, custos de preparação (mecânica, estética, documentação) e status da frota acabam se perdendo na correria do atendimento. O **AutoGestor** centraliza o controle operacional e financeiro em uma única ferramenta, permitindo acompanhar o capital investido, calcular o lucro líquido real por veículo e agilizar o fechamento de vendas.

---

## Funcionalidades

### Implementadas no MVP Web
* **Dashboard com ações rápidas:** acesso direto para *Adicionar Veículo*, *Gerenciar estoque*, *Histórico de vendas* e *Financeiro*.
* **Cadastro de veículos:** registro com *Marca*, *Modelo*, *Ano* (com validação), *Cor*, *Placa* e *Foto*.
* **Gerenciamento de estoque:** listagem de veículos cadastrados com busca por marca, modelo ou placa, além de edição e exclusão de registros.
* **Persistência local:** armazenamento automático dos dados no navegador via `localStorage`.

### Escopo Projetado (Relatório & Protótipo)
* **Rascunho rápido no pátio:** registro imediato apenas com a placa na chegada do veículo para preenchimento posterior.
* **Cálculo automático de lucro real:** abatimento automático de gastos extras (manutenção, lavagem, documentação) sobre a margem de lucro na baixa da venda.
* **Status da frota e alertas de giro:** categorização entre *Pátio*, *Oficina/Revisão* e *Vendido*, com alerta visual para veículos estocados há mais de 30 dias.
* **Painel financeiro e relatórios:** visualização de capital investido, lucro esperado, importação de planilhas Excel antigas e exportação de relatórios mensais em PDF em um clique.
* **Governança e perfis de acesso:** autenticação com 2FA, histórico de alterações de status por usuário e controle de permissões entre administrador e vendedores (ocultação do preço de custo).
* **Atendimento ágil:** envio de resumo do veículo direto para o cliente, cadastro de compradores e atalhos para prestadores de serviço.

---

## Tecnologias Utilizadas

* **React** + **Vite**
* **JavaScript (ES6+)**
* **CSS3**
* **ESLint**
* **Figma** (wireframes e prototipação de alta fidelidade)
* **Vercel** (deploy contínuo)

---

## Estrutura do Repositório

```text
dealership-manager/
├── public/
├── src/
│   ├── componentes/
│   ├── paginas/
│   ├── utils/
│   ├── App.css
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── Roteador.jsx
├── eslint.config.js
├── index.html
├── package.json
└── vite.config.js
