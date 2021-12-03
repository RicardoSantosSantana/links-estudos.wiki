# :rocket: TOP 10 Perguntas Frequentes Planos de Suporte
> [Resumo do plano de suporte AWS em PDF](https://github.com/RicardoSantosSantana/links-estudos/blob/2.0.0/aws/Resumo%2BPlanos%2Bde%2BSuporte%2BAWS.pdf)

__1: Quais são os planos de suporte disponíveis na AWS?__

* A AWS possui quatro (04) planos de suporte: Básico, Desenvolvedor, Negócios e Empresarial. Em sua prova de certificação eles estarão como Basic, Developer, Business e Enterprise.

__2: Qual o nível de suporte de arquitetura é fornecido pelo AWS Support?__

* O nível de suporte de arquitetura fornecido varia conforme o nível de suporte. Níveis de serviço mais elevados oferecem suporte progressivo para o caso de uso e especificações do aplicativo do cliente.

__Básico:__ free tier
* Acesso gratuito à central de recursos, ao painel de status dos serviços, às perguntas frequentes sobre produtos, aos fóruns de discussão e ao suporte a verificações de integridade.

__Desenvolvedor:__ componentes básicos
* Orientação sobre como usar todos os produtos, recursos e serviços da AWS juntos. Inclui orientação sobre as melhores práticas e instrução arquitetônica generalizada.

__Business:__ orientação de casos de uso
* Orientação sobre quais produtos, recursos e serviços da AWS usar para melhor oferecer suporte aos casos de uso específicos. Inclui orientação quanto à otimização de produtos da AWS e à configuração para atender a suas necessidades específicas.

__Enterprise:__ arquitetura do aplicativo
* Parceria consultiva oferecendo suporte a casos de uso e aplicativos específicos. Inclui análises de projeto e orientações de arquitetura. A equipe de suporte ao cliente do nível Empresarial inclui um gerente técnico da conta (TAM) designado e acesso a um arquiteto de soluções da AWS.

__3: Quantos usuários podem abrir casos de suporte técnico?__

* __Básico:__ Não podem abrir casos de suporte técnico.

* __Desenvolvedor:__ Permite que um (01) usuário abra casos de suporte técnico.

* __Business e Enterprise:__ Permitem que um número ilimitado de usuários abra casos de suporte técnico (com o suporte do AWS Identity and Access Management (IAM)).

__4: Qual é o tempo de resposta (SLA) do suporte?__

* O tempo de resposta varia conforme o plano de suporte escolhido:

![Tempo Resposta SLA](https://github.com/RicardoSantosSantana/links-estudos/blob/master/assets/images/plano_suporte1.png)
 
__5: Como faço para entrar em contato?__

* Se você tiver um plano de suporte pago, pode abrir um caso de suporte on-line na [Central de suporte.](https://console.aws.amazon.com/support/home#/) Se você tiver o suporte no nível Business ou Empresarial, poderá solicitar que a AWS entre em contato com você em qualquer telefone ou iniciar uma conversa via chat com um dos nossos engenheiros.

* E dependendo do seu nível de suporte, o chat também fica disponível, além do telefone e e-mail.

__6: Quais os idiomas do AWS Support?__

* O AWS Support por enquanto está disponível nos idiomas Inglês e em Japonês.

__7: Quais softwares de terceiros têm suporte?__

* Os níveis Business e Enterprise do AWS Support incluem suporte limitado para sistemas operacionais e componentes de pilhas de aplicativos comuns. Os engenheiros do AWS Support podem auxiliar na instalação, configuração e resolução de problemas dos softwares de terceiros incluídos na lista de compatibilidade.

__8: O que é o suporte para verificações de saúde?__

* O suporte a verificações de integridade monitora algumas verificações de status exibidas no console do Amazon EC2. Quando uma dessas verificações falha, todos os clientes têm a opção de abrir um caso de suporte técnico de alta severidade.

* O suporte a verificações de integridade abrange determinadas verificações do Amazon Elastic Compute Cloud (Amazon EC2) e do Amazon Elastic Block Store (Amazon EBS).

__9: Como posso obter suporte, caso uma instância do EC2 falhe na verificação de status do sistema?__

* Se uma verificação de status do sistema do EC2 falhar por mais de 20 minutos, será exibido um botão que permite que qualquer cliente da AWS abra um caso. A maioria dos detalhes sobre o seu caso é preenchida automaticamente, como o nome da instância, a região e as informações do cliente, mas você pode incluir contexto adicional redigindo uma descrição de texto livre.

![Suporte e Instancia](https://github.com/RicardoSantosSantana/links-estudos/blob/master/assets/images/plano_suporte2.png)
> Observação: o suporte para verificações de integridade abrange apenas verificações de status do sistema do EC2 e não a verificação de status da instância do EC2.


__10: Como faço para fechar minha conta da AWS?__

* Antes de fechar a conta, lembre-se de fazer backup de todos os aplicativos e dados que você precisa guardar. A AWS poderá não conseguir recuperar os dados da sua conta depois que ela for fechada. Após concluir seu backup, visite a página [Configurações da conta](https://console.aws.amazon.com/billing/home?#/account) e selecione “Encerrar conta”. Isso fechará sua conta da AWS e cancelará todos os seus serviços da AWS. Você não poderá acessar os serviços da AWS, nem executar novos recursos quando sua conta estiver fechada.

[Quer se aprofundar?](https://aws.amazon.com/pt/faqs/)

***
# Teste 1

__A sua empresa deseja assinar um plano de suporte em que o acordo de nível de serviço (SLA) - caso o sistema de produção fique inativo - seja respondido em até 01 hora.__

Qual é o plano de suporte mais barato e que atende essa solicitação?

__Enterprise - Business - Basic - Developer ?__

>Os planos Business e Enterprise possuem o acordo de nível de serviço (SLA), de até 01 hora, para responder contra incidentes de sistema de produção inativo. Porém o enunciado informa que sua empresa deseja o plano mais em barato e que atenda essa solicitação. __Por isso a resposta correta é o plano Business.__


__Um grupo de desenvolvedores de uma startup está procurando o melhor plano de suporte da AWS. Eles atuam em horário comercial e um dos desenvolvedores ficou responsável na abertura dos tickets.__

Qual é o melhor plano de suporte para eles?

__Enterprise - Business - Basic - Developer ?__

> O plano __Developer__ atende todos os requisitos.

__Você atua em uma multinacional que está na fase de escolher um plano de suporte na AWS. Como o seu sistema é de missão crítica, ele não pode ficar sem serviço (fora do ar) por mais de 15 minutos. Também é um desejo do board (conselho que toma as decisões estratégicas) da empresa, que um arquiteto da AWS venha a revisar o seu ambiente na Nuvem.__

Qual o melhor plano de suporte que você sugere?

>O plano __Enterprise__ atende todos os requisitos. Dica: No anunciado foi informado missão crítica, SLA de até 15 minutos e arquiteto AWS.