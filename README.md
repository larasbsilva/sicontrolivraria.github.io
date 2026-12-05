# 📚 Sistema Inteligente de Gestão e Controlo de Stock de Livros

## 📌 Sobre o Projeto

Este projeto consiste no desenvolvimento conceptual de um **Sistema Inteligente de Gestão e Controlo de Stock de Livros**, cujo principal objetivo é automatizar a monitorização e a gestão do stock de uma livraria, recorrendo à utilização de tecnologia RFID e sensores de pesagem instalados nas prateleiras.

O sistema pretende tornar o controlo de inventário mais eficiente, permitindo identificar automaticamente entradas e saídas de livros, detetar possíveis movimentos não autorizados, manter as quantidades de stock atualizadas e facilitar os processos de reposição de mercadoria.

A solução procura reduzir a necessidade de intervenção manual na gestão do inventário, melhorar a precisão da informação e facilitar o acompanhamento dos movimentos dos livros.

## 🎯 Objetivos do Projeto

Os principais objetivos deste projeto são:

- Automatizar a monitorização do stock de livros.
- Identificar entradas e saídas de livros através de antenas RFID.
- Utilizar sensores de pesagem para detetar alterações nas prateleiras.
- Identificar possíveis movimentos não autorizados.
- Validar as saídas de livros através da confirmação das vendas e dos respetivos pagamentos.
- Atualizar automaticamente as quantidades disponíveis em stock.
- Manter um histórico dos movimentos realizados.
- Identificar livros com quantidades inferiores ou iguais ao stock mínimo definido.
- Gerar propostas de reposição de mercadoria.
- Permitir a aprovação ou rejeição de propostas de encomenda por um responsável.
- Registar encomendas aos fornecedores e acompanhar a receção da mercadoria.

## ⚙️ Funcionamento do Sistema

O sistema foi concebido para funcionar de forma automatizada, iniciando a monitorização do stock em simultâneo com o sistema operativo.

A monitorização é realizada através de dois mecanismos principais:

### 1. Tecnologia RFID

As antenas RFID permitem detetar as etiquetas associadas aos livros quando estes passam pelas zonas de deteção.

Através desta tecnologia, o sistema consegue:
- Identificar os livros movimentados.
- Reconhecer possíveis entradas e saídas.
- Associar os movimentos aos respetivos livros.
- Ajudar a determinar a localização dos livros.

### 2. Sensores de Pesagem

Os sensores de pesagem encontram-se instalados nas prateleiras e permitem identificar alterações de peso.

O seu funcionamento baseia-se em:
- Recolher os valores de peso registados nas prateleiras.
- Comparar os valores atuais com os anteriores.
- Identificar alterações de peso.
- Cruzar essa informação com as leituras RFID.
- Ajudar a determinar possíveis entradas ou saídas de livros.

A combinação destas duas tecnologias permite melhorar a identificação dos movimentos realizados no stock.

## 🔄 Gestão de Vendas e Movimentos de Stock

Um dos processos fundamentais do sistema consiste na validação das saídas de livros.

Sempre que é identificado um possível movimento de saída, o sistema verifica se existe uma venda associada e confirma o estado do respetivo pagamento.

O processo funciona da seguinte forma:

1. O sistema identifica um possível movimento de saída.
2. Verifica se existe uma venda associada.
3. Consulta o estado do pagamento.
4. Caso o pagamento esteja confirmado, a saída é considerada autorizada.
5. O sistema regista a venda e atualiza o stock.
6. Caso não exista uma venda válida ou o pagamento não esteja confirmado, a saída não é considerada autorizada.

Quando é identificada uma saída não autorizada, o sistema envia uma notificação de alerta ao responsável, permitindo que este analise a situação.

Todos os movimentos identificados são registados no histórico, permitindo acompanhar as alterações realizadas ao inventário.

## 📦 Gestão de Reposição e Encomendas

O sistema também contempla um processo de gestão de reposição de livros, com o objetivo de evitar ruturas de stock.

Este processo é realizado através das seguintes etapas:

1. **Verificação do stock:** o sistema consulta as quantidades disponíveis dos livros.
2. **Identificação de necessidades:** são identificados os livros cuja quantidade atinge ou fica abaixo do stock mínimo definido.
3. **Proposta de reposição:** o sistema calcula uma proposta de reposição de acordo com as necessidades identificadas.
4. **Verificação de disponibilidade:** é verificada a existência dos livros em stock disponível.
5. **Aprovação da proposta:** o responsável analisa a proposta e decide se a aprova ou rejeita.
6. **Registo da encomenda:** caso seja aprovada, a encomenda é registada com o respetivo fornecedor.
7. **Receção da mercadoria:** o responsável verifica se os livros recebidos correspondem à encomenda.
8. **Atualização do stock:** após a validação da mercadoria, o sistema atualiza as quantidades.
9. **Conclusão da encomenda:** a encomenda fica registada como concluída ou fechada.

Caso a proposta seja rejeitada, a encomenda não é emitida.

## 🗄️ Estrutura da Base de Dados

A estrutura da base de dados foi concebida para armazenar e organizar a informação necessária ao funcionamento do sistema.

De acordo com o diagrama elaborado, são consideradas as seguintes entidades:

| Entidade | Descrição |
|---|---|
| **Livros** | Armazena os dados dos livros, incluindo ISBN, título, autor, categoria, preço, quantidade atual, stock mínimo e localização. |
| **Movimentos_Stock** | Regista as entradas e saídas de livros, incluindo o tipo de movimento, quantidade, data e hora e autorização. |
| **Vendas** | Guarda os dados das vendas, a data, o valor total e a informação relativa ao pagamento. |
| **Encomendas** | Regista as encomendas realizadas aos fornecedores, incluindo a data e o estado da encomenda. |
| **Fornecedores** | Armazena os dados dos fornecedores, nome, contacto e endereço de e-mail. |
| **Leitor_Sensores** | Guarda as leituras recolhidas pelas antenas RFID e pelos sensores de pesagem, incluindo o livro, localização, data, peso e identificação do movimento. |

A estrutura contempla identificadores próprios para as entidades e informação que permite relacionar os livros, os movimentos, as vendas, as encomendas e as leituras dos sensores.

## 📋 Requisitos Funcionais

O projeto contempla um conjunto de 24 requisitos funcionais, organizados através de User Stories e Critérios de Aceitação.

As principais áreas funcionais são:

- **Inicialização do sistema:** ativação automática do controlo de stock e dos sensores.
- **Deteção de movimentos:** identificação de livros através das antenas RFID e dos sensores de pesagem.
- **Validação de vendas:** confirmação da existência de uma venda e validação do pagamento.
- **Segurança do inventário:** identificação de saídas não autorizadas e envio de alertas.
- **Atualização do stock:** registo das entradas e saídas e manutenção do histórico.
- **Reposição de mercadoria:** identificação de necessidades e cálculo de propostas de reposição.
- **Gestão de encomendas:** aprovação, rejeição, registo e acompanhamento das encomendas.
- **Receção de mercadoria:** validação dos produtos recebidos e atualização final do inventário.

## 📊 Modelação do Sistema

Durante a conceção do projeto foram desenvolvidos vários diagramas para representar os diferentes processos e componentes do sistema.

### Fluxograma

O fluxograma representa a lógica de funcionamento do sistema, desde a verificação de vendas e pagamentos até à identificação de saídas não autorizadas, atualização do stock e eventual necessidade de reposição.

### Diagrama de Sequência

O diagrama de sequência representa a interação entre os diferentes intervenientes e componentes do sistema, nomeadamente:

- Sistema Operativo;
- Controlo de Stock;
- Antenas RFID;
- Sensores de Pesagem das Prateleiras;
- Sistema de Vendas;
- Sistema de Pagamento;
- Responsável;
- Fornecedor.

Este diagrama permite compreender a ordem das operações e a comunicação entre os diferentes elementos.

### Diagrama da Base de Dados

O diagrama da base de dados apresenta as entidades principais, os respetivos atributos e a organização da informação necessária à gestão do inventário.

## 👤 Intervenientes no Sistema

O funcionamento do projeto envolve diferentes intervenientes:

- **Sistema de Stock:** responsável pela monitorização, identificação dos movimentos, atualização das quantidades e gestão da reposição.
- **Responsável:** analisa os alertas, verifica possíveis anomalias, aprova ou rejeita propostas de encomenda e confirma a mercadoria recebida.
- **Sistema de Vendas:** disponibiliza a informação relativa às vendas realizadas.
- **Sistema de Pagamento:** permite verificar se os pagamentos foram confirmados.
- **Fornecedor:** participa no processo de fornecimento e reposição dos livros.
- **Sensores e Antenas RFID:** recolhem os dados necessários à identificação dos movimentos nas prateleiras.

## 💡 Benefícios Esperados

A implementação desta solução pretende proporcionar vários benefícios:

- Maior automatização do controlo de inventário.
- Redução de erros associados à atualização manual do stock.
- Melhor identificação dos movimentos dos livros.
- Deteção de possíveis saídas não autorizadas.
- Maior controlo sobre as vendas e os pagamentos.
- Melhor acompanhamento das quantidades disponíveis.
- Identificação antecipada de necessidades de reposição.
- Maior organização dos processos de encomenda.
- Disponibilidade de um histórico dos movimentos realizados.

## 📁 Documentação do Projeto

O projeto inclui documentação de suporte à sua conceção e modelação:

- **Storytelling:** documento com as User Stories e os respetivos Critérios de Aceitação.
- **Fluxograma:** representação gráfica da lógica de funcionamento do sistema.
- **Diagrama de Sequência:** representação das interações e da comunicação entre os componentes.
- **Diagrama da Base de Dados:** representação das entidades e dos atributos que compõem a estrutura de dados.

## 🚀 Conclusão

O Sistema Inteligente de Gestão e Controlo de Stock de Livros apresenta uma proposta de automatização da gestão de inventário através da integração de tecnologia RFID e sensores de pesagem.

A solução permite estruturar um processo de monitorização contínua, validar as saídas de livros através da informação das vendas e dos pagamentos, identificar possíveis anomalias e apoiar a reposição de mercadoria.

Com a combinação da monitorização automática, do registo histórico e da gestão de encomendas, pretende-se criar um sistema que torne a gestão de stock mais organizada, eficiente e fiável.

## 🌐 Acesso ao Projeto

Pode consultar a página principal do projeto através do seguinte link:

🔗 **[Aceder ao Sistema](https://larasbsilva.github.io/livrariaotimizada.github.io/)**

---

**Sistema Inteligente de Gestão e Controlo de Stock de Livros.**
