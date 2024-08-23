Welcome to the POO---Programa-o-Orientada-Objetos wiki!

 # 1. Introdução
O código apresentado implementa um sistema CRUD (Create, Read, Update, Delete) para uma academia fictícia, onde é possível gerenciar informações sobre os alunos, bem como gerar planos de treino e dieta personalizados de acordo com o objetivo de cada um. O sistema foi desenvolvido utilizando a linguagem Java e tem como objetivo servir como uma ferramenta de auxílio na organização e personalização dos serviços oferecidos pela academia.



## 1.1 Estrutura Geral do Código 
O sistema é composto por duas classes principais: "Aluno" e "AcademiaCRUD".
 
**1. Classe "Aluno":** Esta classe representa os alunos da academia e contém os atributos básicos necessários para seu cadastro, além de métodos para cálculo do IMC (Índice de Massa Corporal) e para manipulação de dados.   
**2. Classe "AcademiaCRUD":** Esta classe contém os métodos necessários para a implementação do CRUD e funções adicionais para geração de planos de treino e dieta. Além disso, esta classe possui um menu interativo para que o usuário possa realizar as operações desejadas.
 
## 1.2 Desenvolvimento do Código
### 1. Classe "Aluno"
> A classe "Aluno" é responsável por modelar os dados básicos de um aluno da academia. Os principais atributos incluem "id", "nome", "objetivo", "altura", "peso", "sexo" e "imc".
 
1. **Construtor:** O construtor da classe é responsável por inicializar os atributos de um aluno ao ser criado. O cálculo do IMC é feito automaticamente ao criar o aluno, chamando o método "calcularIMC()". 
2. **Métodos Getters e Setters:** Esses métodos permitem o acesso e a modificação dos atributos privados da classe. Sempre que a altura ou o peso são atualizados, o IMC é recalculado para manter a consistência dos dados. 
3. **Método "calcularIMC()":** Este método calcula o IMC do aluno com base na altura e peso informados, seguindo a fórmula padrão (peso dividido pela altura ao quadrado). 



### 2. Classe "AcademiaCRUD" 
A classe "AcademiaCRUD" é responsável pela implementação do sistema CRUD e pelas funcionalidades de geração de planos de treino e dieta. O desenvolvimento desta classe pode ser dividido nas seguintes etapas:
   
1. **Estruturação do Menu:** O menu interativo é criado utilizando um loop _"while"_, que permite ao usuário selecionar diferentes opções até que ele decida sair do programa. 
1. **Método "adicionarAluno()":** Este método permite ao usuário cadastrar um novo aluno no sistema. Ele solicita os dados necessários e cria uma instância da classe "Aluno", que é adicionada à lista _"alunos". _
1. **Método "listarAlunos()":** Este método percorre a lista de alunos cadastrados e exibe as informações de cada um, incluindo o IMC calculado. 
1. **Método "atualizarAluno()":** Este método permite ao usuário atualizar os dados de um aluno já cadastrado. O aluno é identificado pelo seu _"id"_ e, se encontrado, seus dados são atualizados conforme as novas informações fornecidas. 
1. **Método "excluirAluno()":** Este método permite ao usuário excluir um aluno do sistema, também identificado pelo seu _"id"._ Após a exclusão, o aluno é removido da lista. 
1. **Métodos "gerarPlanoExercicio()"** e **"gerarPlanoDieta()":** Esses métodos geram planos de treino e dieta personalizados com base no objetivo do aluno. Cada objetivo possui um conjunto de exercícios e uma dieta específica, que são exibidos ao usuário.



# 2. Funcionamento 
O código opera em um loop contínuo no método **main()**, que apresenta um menu de opções ao usuário e executa as funções correspondentes com base na escolha do usuário.
## 2.1 Execução do Loop Principal
Quando o programa é iniciado, ele exibe um menu com seis opções:
* **1. Adicionar Aluno**
* **2. Listar Alunos**
* **3. Atualizar Aluno**
* **4. Excluir Aluno**
* **5. Gerar Plano de Treino e Dieta**
* **6. Sair**
O usuário escolhe uma opção e o programa executa a função associada.

1. **Adicionar Aluno:** Ao selecionar esta opção, o programa coleta todos os dados do aluno (ID, nome, objetivo, altura, peso e sexo) e cria uma nova instância da classe _“Aluno”._ O IMC é calculado automaticamente com base na altura e peso fornecidos.
1. **Listar Alunos:** Esta opção imprime todos os dados de cada aluno cadastrado. É útil para o usuário ter uma visão geral de todos os alunos e suas informações.
1. **Atualizar Aluno:** Ao escolher esta opção, o usuário pode alterar qualquer informação de um aluno específico, identificado pelo ID. O sistema atualiza automaticamente o IMC após mudanças no peso ou altura.
1. **Excluir Aluno:** Remove um aluno do sistema, também identificado pelo ID. Isso é útil para manter a lista de alunos atualizada, removendo registros obsoletos.
1. **Gerar Plano de Treino e Dieta:** Esta opção permite ao usuário gerar automaticamente um plano de treino e dieta personalizado para um aluno específico, com base em seu objetivo. O sistema identifica o aluno através do ID e gera os planos correspondentes, que são exibidos imediatamente.
1. **Sair:** Finaliza o programa, encerrando o loop principal.



## 2.2 Manipulação de Dados
1. **Cadastro e Armazenamento:** Os dados dos alunos são armazenados em uma ArrayList de objetos Aluno. Essa lista serve como uma base de dados simplificada, onde cada posição da lista é um registro de aluno. A manipulação desses dados ocorre dentro dos métodos CRUD.
1. **Atualização de Dados:** Qualquer modificação nos dados de um aluno, especialmente na altura ou peso, dispara o recalculamento do IMC, garantindo que todas as informações estejam sempre corretas e atualizadas.
1. **Planos Personalizados:** A geração de planos de treino e dieta é baseada no objetivo do aluno, que é coletado no momento do cadastro. Cada objetivo tem um conjunto específico de exercícios e refeições associados, garantindo que o plano seja adequado às necessidades do aluno.



## 2.3 Interação com o Usuário
O sistema utiliza o Scanner para coletar entradas do usuário e responder com saídas adequadas. Ele é simples, interativo e segue uma lógica sequencial, onde o usuário sempre tem a opção de retornar ao menu principal após concluir uma operação.



# 3. Considerações Finais
A implementação de um **sistema CRUD (Create, Read, Update, Delete)** para a gestão de alunos em uma academia é uma excelente maneira de aplicar os princípios da Programação Orientada a Objetos (POO) em Java. Este tipo de sistema permite não apenas o gerenciamento eficiente das informações dos alunos, mas também a automação de processos como o cálculo do Índice de Massa Corporal (IMC) e a criação de planos de treino e dieta personalizados.
 
A modularidade do código é uma característica importante, pois facilita a manutenção e a expansão do sistema, permitindo a inclusão de novas funcionalidades conforme as necessidades da academia evoluem. Por exemplo, a integração com bancos de dados externos pode melhorar a persistência e a segurança dos dados, enquanto uma interface gráfica amigável pode melhorar significativamente a experiência do usuário final. Essas características tornam o sistema não apenas uma ferramenta prática para o dia a dia da academia, mas também uma base sólida para futuras melhorias e inovações tecnológicas no gerenciamento de instalações esportivas.

