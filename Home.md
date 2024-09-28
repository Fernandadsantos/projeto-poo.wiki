# Estrutura do Projeto

1. src

Contém todo o código fonte da aplicação.

1.1. Main.java

    Descrição: Classe principal que inicia a aplicação. Contém o método main, onde a execução do programa se inicia.

2. model

Pacote destinado a representar as entidades do sistema.

    Cliente.java
        Classe que representa um cliente, com atributos como nome, endereço e informações de contato.

    Fabricante.java
        Classe que representa um fabricante de equipamentos, contendo informações sobre a empresa e os produtos que oferece.

    Equipamento.java
        Classe base para todos os equipamentos, com atributos comuns a todos eles, como identificação e tipo.

    PlacaSolar.java
        Classe que estende Equipamento, representando especificamente as placas solares.

    Inversor.java
        Classe que estende Equipamento, representando os inversores utilizados nos sistemas solares.

    Projeto.java
        Classe que representa um projeto de instalação, incluindo detalhes como cliente, equipamentos envolvidos e status do projeto.

    Orçamento.java
        Classe que contém informações sobre o orçamento gerado para um projeto, incluindo valores e status.

3. factory

Pacote que implementa o padrão Factory para a criação de objetos.

    EquipamentoFactory.java
        Classe que utiliza o padrão Factory Method para criar instâncias de equipamentos (placas solares, inversores).

    NotificacaoFactory.java
        Classe responsável por criar instâncias de notificações, abstraindo a lógica de criação.

4. service

Pacote que contém a lógica de negócios da aplicação.

    CadastroService.java
        Serviço que gerencia o cadastro de clientes e equipamentos, incluindo validações e persistência.

    ProjetoService.java
        Serviço que manipula a criação e gestão de projetos, incluindo o processamento de orçamentos.

5. observer

Pacote que implementa o padrão Observer para notificações.

    NotificacaoObserver.java
        Interface que define métodos que devem ser implementados pelos observadores interessados em receber notificações.

    NotificacaoService.java
        Classe que notifica os clientes sobre mudanças relevantes, utilizando observadores para gerenciar a comunicação.

6. repository

Pacote responsável pelo gerenciamento de dados e persistência.

    ClienteRepository.java
        Classe que fornece métodos para manipular dados de clientes, como inclusão, exclusão e busca.

    EquipamentoRepository.java
        Classe que fornece métodos para manipular dados de equipamentos.

    ProjetoRepository.java
        Classe que fornece métodos para manipular dados de projetos.

7. util

Pacote que contém classes utilitárias que oferecem funcionalidades auxiliares.

    JsonUtil.java
        Classe com métodos para manipulação de dados em formato JSON.

    XmlUtil.java
        Classe com métodos para geração de arquivos XML, utilizada na exportação de relatórios.

    TemplateUtil.java
        Classe para manipulação de templates, permitindo a criação de documentos formatados.

8. adapter

Pacote que implementa adaptadores para integrar diferentes serviços.

    SmsAdapter.java
        Adaptador que permite enviar notificações por SMS, integrando-se a um serviço de envio de mensagens.

    EmailAdapter.java
        Adaptador que permite enviar notificações por e-mail, integrando-se a um serviço de envio de e-mails.

9. gui

Pacote que contém a interface gráfica da aplicação.

    MainFrame.java
        Classe principal da interface gráfica, responsável pela exibição do layout principal da aplicação.

    ClienteForm.java
        Formulário para o cadastro de novos clientes, contendo campos e validações necessários.

    EquipamentoForm.java
        Formulário para o cadastro de novos equipamentos, permitindo ao usuário inserir detalhes sobre placas solares e inversores.

    ProjetoForm.java
        Formulário que permite aos clientes solicitar novos projetos de instalação de sistemas fotovoltaicos.

    RelatorioFrame.java
        Tela para geração e exibição de relatórios, permitindo a visualização de dados relevantes sobre clientes e projetos.