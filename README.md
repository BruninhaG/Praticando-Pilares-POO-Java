# 🚀 Praticando Pilares POO em Java

<p align="center">
  <img src="https://img.shields.io/badge/Status-Concluído-brightgreen" alt="Status do Projeto">
  <img src="https://img.shields.io/badge/Linguagem-Java-ED8B00?style=flat&logo=java&logoColor=white" alt="Linguagem Java">
  <img src="https://img.shields.io/badge/Parceria-DIO-000?style=flat&logo=digital-ocean&logoColor=white" alt="Parceria DIO">
  <img src="https://img.shields.io/badge/Paradigma-POO-blue" alt="Paradigma POO">
</p>

## 🌟 Sobre o Projeto

Este repositório é um **projeto didático e prático** desenvolvido para consolidar o conhecimento em **Programação Orientada a Objetos (POO)**. Ele foi criado em parceria com a **[DIGITAL INNOVATION ONE (DIO)](link-para-a-plataforma-da-dio)** e utiliza a linguagem Java para simular o domínio de um **Sistema de Gerenciamento de Bootcamp**.

O objetivo principal é oferecer uma **experiência mão na massa** para demonstrar como os 4 pilares de POO são aplicados no código, garantindo a legibilidade, manutenção e escalabilidade do sistema.

## 🎯 Pilares da POO em Ação

O projeto foi estruturado para exemplificar cada um dos conceitos centrais de Orientação a Objetos:

| Pilar | Conceito | Representação no Projeto (Domínio Bootcamp) |
| :--- | :--- | :--- |
| **Abstração** | Foco nos aspectos essenciais do domínio. | Modelagem das entidades centrais (`Bootcamp`, `Conteudo`, `Dev`) com seus atributos e métodos essenciais. |
| **Encapsulamento** | Proteção dos dados e controle de acesso. | Uso de atributos `private` e métodos `public` (getters e setters) para controlar a manipulação das informações de classes como `Curso` e `Mentoria`. |
| **Herança** | Reutilização e extensão de código através de hierarquia. | Criação da classe base (`Conteudo`) da qual as classes filhas (`Curso` e `Mentoria`) herdam atributos comuns e reutilizam a estrutura. |
| **Polimorfismo** | Capacidade de um mesmo método se comportar de maneiras distintas. | Implementação do método `calcularXp()` na classe base e sua sobrescrita nas classes derivadas (`Curso` e `Mentoria`), cada uma com sua regra de cálculo. |

## 🛠️ Tecnologias e Pré-requisitos

Para executar e explorar o projeto, você precisará ter instalado:

* **Linguagem:** Java
* **Versão JDK:** 18+
* **Ferramenta:** Git
* **IDE Recomendada:** IntelliJ IDEA (ou qualquer IDE para desenvolvimento Java)

## 👣 Guia de Execução (Passo a Passo)

Siga estas etapas para clonar o repositório e rodar o projeto em sua máquina:

1.  **Clone o Repositório:**
    ```bash
    git clone [https://github.com/seu-usuario/Praticando-Pilares-POO-Java.git](https://github.com/seu-usuario/Praticando-Pilares-POO-Java.git)
    cd Praticando-Pilares-POO-Java
    ```
2.  **Abra o Projeto na IDE:**
    * Importe a pasta clonada como um projeto Java em sua IDE de preferência.
3.  **Explore a Estrutura:**
    * Navegue pelas classes (`Bootcamp.java`, `Dev.java`, etc.) para entender a modelagem e a aplicação dos pilares de POO.
4.  **Execute a Aplicação:**
    * Rode a classe principal que contém o método `main` para ver a simulação do sistema de Bootcamp em ação e a interação entre os objetos.

## 📚 Glossário de POO (Referência Rápida)

Para complementar o aprendizado, confira os conceitos fundamentais utilizados no projeto:

* **Domínio:** A camada de negócio da aplicação. No projeto, o domínio é o *Sistema de Gerenciamento de Bootcamp*.
* **Classe:** O "molde" que define as características (atributos) e comportamentos (métodos) de um tipo de objeto (ex: a classe `Dev`).
* **Objeto (Instância):** A materialização (criação) de uma classe em memória, com valores específicos (ex: `Dev joao = new Dev()`).
* **Método:** As ações e comportamentos que um objeto pode realizar (ex: `calcularXp()`).
* **Atributo:** As variáveis de uma classe que representam as características de um objeto (ex: `nome` da classe `Dev`).

## 🤝 Contribuição e Feedback

Este projeto foi criado com o intuito de estudo e compartilhamento de conhecimento. Sinta-se à vontade para:

1.  Deixar uma **estrela** ⭐ no repositório se o conteúdo foi útil.
2.  Abrir uma **Issue** para relatar bugs ou sugerir melhorias didáticas.
3.  Enviar um **Pull Request** com refatorações de código ou novas funcionalidades para expandir o projeto!

---

## 👩‍💻 Autora
Feito com 💛 por Bruna Guimarães

---

## 🌟 Apoie o projeto
Se você gostou, não esqueça de deixar uma ⭐ no repositório!
Isso ajuda muito o projeto a crescer e me incentiva a continuar criando. 🙌
