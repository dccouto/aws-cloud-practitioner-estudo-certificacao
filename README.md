💙 Gostou deste repositório?

Se este repositório foi útil pra você 🙌, considere apoiar o projeto e ajudar a mantê-lo sempre atualizado!
Basta escanear o QR Code abaixo 💡

<a href="https://user-images.githubusercontent.com/53017748/175069759-6bf2473d-6f3c-4b0d-a694-2d86f46d39c4.png" target="_blank"> <img src="https://img.icons8.com/?size=100&id=gjCwHrMX83X5&format=png&color=000000" alt="QR Code" width="35"/> </a>

# Guia de bolso para certificação AWS Cloud Practitioner

## Introdução a Nuvem AWS

A nuvem é um conjunto de servidores que ficam em outra empresa e você paga somente pelo que utiliza.
Os modelos de implantação de nuvem é Híbrida(on premises e nuvem), 100% Nuvem e Local(nuvem privada - virtualização do servidor local).

* Região = é o conjunto de Zona de disponibilidade (pelo menos 2), são áreas geograficamente isoladas.
* Zona de disponibilidade(AZ) = Uma Zona de Disponibilidade é um único data center ou um grupo de data centers em uma Região. As Zonas de Disponibilidade estão localizadas a dezenas de quilômetros de distância umas das outras. A proximidade é suficiente para haver baixa latência.
* Ponto de Presença - CDN (Edge Locations) = é uma rede inteligente de distribuição de conteúdos para acelerar a comunicação entre as AZs distantes, também faz cache.

### Como escolher uma região?
Avaliar a governança de dados e requisitos legais, Latência, Serviços disponíveis na região(nem todos os serviços estão disponíveis em todas as regiões) e o Preço varia de acordo com a Região(no Brasil costuma ser 50% mais caro do que a Virginia. Devido a impostos, custo de energia, etc). 

### Quais os Tipos de Interação com a AWS?
Linha de comando (console), GUI (Site da AWS) e SDK

### Criação de conta na AWS, informações básicas.
* Pra cada sub-account, é necessário ter uma e-mail único;
* A conta padrão (root account) não deve ser usada como principal.

### Free tier

* Novos clientes da AWS podem começar gratuitamente com o Nível Gratuito da AWS.
**Regra vigente para novas contas (dezembro/2026):** o plano gratuito oferece até **US$ 200 em créditos**: US$ 100 na inscrição e até US$ 100 adicionais conforme o uso de serviços elegíveis. O plano gratuito dura até 6 meses ou até o esgotamento dos créditos, o que ocorrer primeiro. O acesso a serviços é limitado; para continuar usando a conta e acessar todos os serviços, é necessário migrar para o plano pago. Existem também ofertas gratuitas permanentes com limites específicos. Confira as condições atuais antes de criar a conta.
  [Saiba mais no site oficial da AWS](https://aws.amazon.com/pt/free/)
  
### Qual a diferença entre Master Account e Root Account?
**Root user** é a identidade com acesso irrestrito criada quando uma conta AWS é aberta; não é uma conta separada. Em AWS Organizations, a antiga expressão *Master Account* foi substituída por **Management Account (conta de gerenciamento)**: é a conta que cria e administra a organização e consolida a cobrança. As demais são *Member Accounts*.

## Conceitos básicos da nuvem

### O que é o EC2?
O elestic compute cloud oferece capacidade computacional redimensionável na nuvem, normalmente na forma de instâncias de máquinas virtuais. O cliente escolhe tipo de instância, sistema operacional, armazenamento e configurações de rede.

### O que é o EC2 Auto Scaling?
É o serviço que ajusta automaticamente a quantidade de instâncias EC2 de acordo com políticas, métricas ou programação. O objetivo é manter capacidade adequada, melhorar disponibilidade e controlar custos.

### O que é Instâncias spot?
é o leilão de máquinas que estão ociosas na aws, o desconto chega a 90%, mas você pode perder a qualquer instante o uso dessas máquinas.

### O que é o Elastic Load Balance (ELB)?
É o serviço que distribui tráfego de entrada entre destinos, como instâncias EC2, contêineres e endereços IP. Realiza verificações de integridade (*health checks*) e encaminha tráfego para destinos saudáveis. O balanceador pode distribuir tráfego entre múltiplas AZs, conforme sua configuração. ELB e EC2 Auto Scaling são serviços distintos que podem trabalhar juntos para aumentar disponibilidade e elasticidade; o ELB, sozinho, não garante alta disponibilidade se a arquitetura tiver apenas um destino ou uma AZ.

### Quais são os tipos de Load Balance (ELB)?
* **Application Load Balancer (ALB):** camada 7; ideal para HTTP/HTTPS e roteamento por host, caminho ou cabeçalhos.
* **Network Load Balancer (NLB):** camada 4; para TCP, UDP e TLS, com alta performance e suporte a IP estático.
* **Gateway Load Balancer (GWLB):** distribui tráfego para appliances virtuais de rede e segurança.
* **Classic Load Balancer (CLB):** geração anterior, camadas 4 e 7; importante reconhecer o nome, mas prefira os tipos atuais em novos projetos.

### O que é o AMI?
O amazon machine image é a imagem do sistema operacional e seus softwares(se instalado na imagem)

### O que é o Virtual Private Cloud - VPC
Rede virtual isolada logicamente na AWS, na qual você define intervalos IP, sub-redes, tabelas de rotas e controles de rede. Uma VPC pode ter sub-redes públicas e privadas. **VPC não é sinônimo de VPN**.

### O que é o Gateway da Internet?
Um gateway da internet é uma conexão entre uma VPC e a internet.

### O que é o AWS Direct Connect?
É uma conexão física(fibra) exclusiva, dedicada e privada conectada do seu servidor a AWS.

### O que é o grupo de segurança (Security Group)?
É um firewall virtual **stateful** associado a instâncias/recursos. Regras de entrada e saída controlam o tráfego permitido. Security Groups aceitam regras de permissão; não possuem regras explícitas de negação. O comportamento padrão depende de como o grupo foi criado: o grupo padrão permite comunicação entre recursos associados e, em geral, permite saída; um grupo novo não permite entrada até que regras sejam adicionadas.

### O que é o Route53?
É o serviço de dns da aws.

### O que é o SNS?
O Simple Notification Service é o serviço de notificação e mensagens da aws (publicação/assinatura). Parecido com SQS com a diferença que também pode enviar mensagens á usuários finais e dividido em tópicos. (exemplo enviar um e-mail)

### O que é o SQS?
O Simple Queue Service é o serviço de fila da AWS que permite que envia, armazena e recebe mensagem entre componentes de software em qualquer volume sem perder mensagens.

### O que é o SES?
é um provedor de serviços de e-mail na nuvem que pode ser integrado a qualquer aplicação para envio de e-mails em massa. (Pode ser usado para email marketing)

## Serviços de container e Servless

### O que é o AWS Lambda?
É o serviço servless da AWS. Permite fazer o upload do código, configurar o gatilho (trigger) para execução do código e aguardar a execução. Esse ambiente é altamente escalavel e auto dimensionável. Adequado para processamento de até no máximo 15 min.

### O que é o ECS?
O Amazon Elastic Container Service é um sistema de gerenciamento de contêineres (Compatível com Docker) altamente dimensionável e de alto desempenho que permite executar e dimensionar aplicativos em contêineres na AWS.

### O que é o EKS?
O Amazon Elastic Kubernetes Service é um serviço totalmente gerenciado que você pode usar para executar o Kubernetes na AWS.

### O que é o AWS Fargate?
é um mecanismo de computação sem servidor para contêineres. Ele funciona com o Amazon ECS e o Amazon EKS.
Com o AWS Fargate, você não precisa provisionar ou gerenciar servidores. O AWS Fargate gerencia sua infraestrutura de servidor para você.

### O que é o AWS Outposts?
É o serviço da AWS que estender a infraestrutura e os serviços AWS para seu data center local.

### O Amazon Athena?
é um serviço de consultas interativas que facilita a análise de dados no Amazon S3 usando SQL padrão. O Athena não precisa de servidor. Portanto, não há infraestrutura para gerenciar e você paga apenas pelas consultas executadas. O Athena é fácil de usar.

### O que é Kinesis?
é um serviço de streaming de dados em tempo real.

### O que é AWS Glue?
é um serviço que oferece todos os recursos necessários para a integração dos dados, e assim é possível começar a analisar seus dados e usá-los em minutos, em vez de meses. A integração de dados é o processo de preparar e combinar os dados para análise, machine learning e desenvolvimento de aplicações.

## Armazenamento

### O que é o EBS?
É um armazenamento em blocos persistente usado principalmente por instâncias EC2. Um volume EBS fica em uma AZ e, em regra, só pode ser anexado a instâncias na mesma AZ. Os dados podem persistir após a interrupção ou encerramento da instância, conforme a configuração de exclusão do volume. É possível aumentar o tamanho e ajustar certos atributos de volumes, sem precisar necessariamente criar outro disco. Snapshots são backups incrementais armazenados pela AWS.

### O que é o EFS?
É um sistema de arquivos escalável usado com os serviços de nuvem AWS e recursos locais. À medida que você adiciona e remove arquivos, o Amazon EFS expande e retrai automaticamente. Ele pode dimensionar sob demanda para petabytes sem interromper os aplicativos. 

### Comparação entre o Amazon EBS e o Amazon EFS:
Um volume do __Amazon EBS__ armazena dados em uma _única_ Zona de Disponibilidade. Para anexar uma instância do Amazon EC2 a um volume do EBS, tanto a instância do Amazon EC2 quanto o volume do EBS devem residir na mesma Zona de Disponibilidade.
O __Amazon EFS__ é um serviço regional. Ele armazena dados em _várias_ Zonas de Disponibilidade e entre elas. O armazenamento duplicado permite que você acesse dados simultaneamente de todas as Zonas de Disponibilidade na Região em que um sistema de arquivos está localizado. Além disso, os servidores locais podem acessar o Amazon EFS usando o AWS Direct Connect.

### O que é o Elastic File System?
É um sistema de arquivo nativo da nuvem, escalável e elastico para linux. Pode montar o diretórios em várias máquinas.

### O que é o Instance Store?
São "HDs" vinculados diretamente na instancia do EC2 em execução, se a instância for encerrada, os dados são perdidos.

### O que é o S3?
O simple storage service é o armazenamento para objetos (como se fosse um dropbox), tamanho máximo de um unico objeto é de 50TB

### Quais são os tipos de armazenamentos do S3?
* **S3 Standard:** uso frequente; projetado para múltiplas AZs.
* **S3 Intelligent-Tiering:** move automaticamente objetos entre níveis de acesso conforme o padrão observado; indicado quando o padrão é desconhecido ou muda. Há cobrança de monitoramento/automação por objeto; não há taxa de recuperação nos níveis de acesso frequente e infrequente.
* **S3 Standard-IA:** acesso infrequente, com cobrança por recuperação; múltiplas AZs; permanência mínima de 30 dias.
* **S3 One Zone-IA:** acesso infrequente, armazenado em uma única AZ; menor resiliência; permanência mínima de 30 dias.
* **S3 Glacier Instant Retrieval:** arquivamento com acesso em milissegundos; permanência mínima de 90 dias.
* **S3 Glacier Flexible Retrieval:** arquivamento; recuperação expressa normalmente em 1–5 minutos, padrão em 3–5 horas e em massa em 5–12 horas; permanência mínima de 90 dias.
* **S3 Glacier Deep Archive:** arquivamento de longo prazo; recuperação padrão em até 12 horas e em massa em até 48 horas; permanência mínima de 180 dias.

Atenção: os tempos são típicos, não garantias universais. Classes Glacier que exigem restauração não oferecem acesso imediato ao objeto.

## Banco de Dados

### O que é o RDS?
O Relacionation Database Service é o serviço de banco de dados relacional (SQL) da aws. É como se fosse o EC2 com o banco de dados já configurado. O usuário não acessa a máquina toda, apenas o banco de dados. O Amazon RDS é um serviço gerenciado que automatiza tarefas como provisionamento de hardware, configuração de banco de dados, patch e backups.

### O que é o Amazon Aurora?
É um banco relacional de nivel empresarial, compatível com o MySQL ou o PostgreSQL, até 5x mais rápido que o MySQL padrão e 3x que o Postgre, faz backup contínuo para o S3. O preço é 1/10 do custo de bases de dados comerciais

### O que é o DynamoDB?
É o banco NoSQL da aws, serveless, autogerenciável, autoescalável e tem de resposta muito rápido.

### O que é o Amazon Redshift?
O Amazon Redshift é serviço de data warehouse que você pode usar para análise de big data. Ele oferece a capacidade de coletar dados de muitas fontes além de ajudar a entender relações e tendências em todos os seus dados.

### O que é Amazon Neptune?
é um serviço de banco de dados de grafos rápido, confiável e totalmente gerenciado que facilita a criação e a execução de aplicativos.

### O que é o AWS DMS?
O AWS Database Migration Service permite migrar bancos de dados relacionais e não relacionais e outros tipos de armazenamentos de dados para a AWS.
Com o AWS DMS, você __move dados entre bancos de dados de origem e de destino__. Os bancos de dados de origem e de destino podem ser do __mesmo tipo ou de tipos diferentes__. Durante a migração, o banco de dados de origem permanece operacional, reduzindo o tempo de inatividade em qualquer aplicativo que dependa do banco de dados. 

## Conecte e compartilhe seu dados

### O que é o Direct Connect?
É um serviço de link dedicado(link fisico) ligado de um datacenter a outro.(Baixa latência). É importante saber que o direct connect é para velocidade e VPN para segurança.

### O que é o CloudFront?
o AWS CloudFront é um serviço de CDN da web que acelera a distribuição do conteúdo estático e dinâmico da web, como arquivos .html, .css, .js e arquivos de imagem, para os usuários.
Ela usa pontos de presença (Edge locations) espalhados pelo mundo pra ajudar a acelerar a comunicação. Elas estão fora das regions. Elas também realizam o serviço de DNS(Route 53).

### O Amazon CloudSearch 
é um serviço gerenciado na nuvem AWS com o qual é possível configurar, gerenciar e dimensionar uma solução de pesquisa para o seu site ou aplicativo de forma simples e econômica.

## Automatize a implantação

### O que é o CloudFormation?
Ferramenta que provisiona recurso automaticamente a partir de um template yaml ou json(parecido com o terraform). Ele trata infraestrutura como código.

### O que é o Elastic Beanstalk?
A gerencia da infra é toda da aws, é possível subir o código da aplicação (exe: java, php...) e ele cria todos os recursos que é necessário. exemplo: banco de dados, s3 e tudo que precisar, porém o usuário não tem muito controle. O Serviço do Beanstalk não é cobrado $, o que é cobrado é os recursos de infraestrutura que ele provisonar. 

### Diferença entre o CloudFormation e o Elastic Beanstalk?
O CloudFormation provisiona infraestrutura para qualquer serviço dentro da AWS.
O Elastic Beanstalk é feito para provisionar infraestrutura para aplicações WEB.

## Segurança

### Quais os conceitos de resposabilidade compartilhada?
A AWS é responsável pela **segurança da nuvem** (infraestrutura física, hardware, software e rede que executam os serviços). 
O cliente é responsável pela **segurança na nuvem**, conforme o serviço utilizado: dados, identidades, permissões, configurações e, em serviços como EC2, sistema operacional e aplicações.
![image](https://user-images.githubusercontent.com/53017748/171906239-338c4e21-a287-44a8-993c-577f7bfb5db9.png)


### Quais as boas práticas de segurança?
* Não use a conta root para subir serviços;
* Habilite o MFA (Multiplo fator de autenticação) para o root account;
* Crie contas individuais para usuários (IAM);
* Preencha  os dados de contato para "Cobranças", "Operações" e "Segurança";

### O que é o IAM?
O AWS Identity and Access Management (IAM) controla autenticação e autorização: define quem pode acessar quais recursos e quais ações pode executar. Permite gerenciar usuários, grupos, roles e policies. Para acesso centralizado de pessoas em múltiplas contas, a AWS recomenda também o IAM Identity Center.

### Qual a diferença entre role e policy?
* **Role (função):** identidade que pode ser assumida por usuários, aplicações ou serviços. Ao assumir uma role, a entidade recebe credenciais temporárias e as permissões associadas à role. Não é exclusiva para comunicação entre serviços.
* **Policy (política):** documento JSON que define permissões (ações, recursos e, opcionalmente, condições). Pode ser associada a usuários, grupos e roles (políticas baseadas em identidade) ou diretamente a recursos (políticas baseadas em recursos).
* **IAM Group:** agrupa usuários para facilitar a atribuição de permissões; não é uma identidade que pode ser assumida. 

### Quais são as boas práticas de segurança?
Excluir chaves de acesso do usuário root, criar um usuário do IAM, conceder acesso de administrador e usar as credenciais do IAM para interagir com a AWS, habilitar o MFA(Autenticador de 2 fatores).

### O que é o Amazon Inspector?
Realiza a avaliação das aplicações buscando vulnerabilidades.

### O que é o Amazon GuardDuty?
O Amazon GuardDuty é um serviço que fornece detecção inteligente de ameaças para sua infraestrutura e seus recursos AWS. Ele identifica ameaças monitorando continuamente a atividade da rede e o comportamento da conta no seu ambiente AWS.

### O que é o AWS Shield?
É um serviço de proteção contra ataque de DDOS. A versão Stardard(free), a versão Advanced(+-$3000/mês mas se vc sofrer perdas financeiras devido o ataque, vc é ressarcido).

### O que é o AWS WAF?
Firewall de aplicação web para filtar o tráfego de entrada detectando rastros de agentes mal intencionados.

### O que é o AWS KMS?
O AWS Key Management Service (AWS KMS) permite que você execute operações de criptografia pelo uso de chaves de criptografia.
Você pode usar o AWS KMS para criar, gerenciar e usar chaves de criptografia. 

### O que é o AWS Artifect?
Ele fornece os relatórios de conformidade com os orgãos que a aws atende as leis e regulamentação.

### O que é o AWS Organizations?
É um local central para gerenciar várias contas da AWS, consolidar faturamento e agrupar hieraquicarmente as contas.

## Monitoramento e Análise

### O que é o CloudWatch?
É o serviço de monitoramento de recursos da aws (uso de cpu, quantidade de vezes aque a pagina foi acessada, criar alarmes...), gerenciar várias métricas e configurar ações de alarme de acordo com os dados dessas métricas.

### O que é o AWS CloudTrail?
O AWS CloudTrail registra as chamadas de API realizadas na sua conta. As informações gravadas são identidade do chamador da API, hora da chamada da API, endereço IP de origem do chamador da API e muito mais. Você pode pensar no CloudTrail como uma “trilha” de migalhas de pão (ou um log de ações) que alguém deixou para trás.

Lembre-se de que você pode usar chamadas de API para provisionar, gerenciar e configurar seus recursos AWS. Com o CloudTrail, você pode visualizar um histórico completo de atividades do usuário e chamadas de API de seus aplicativos e recursos. 
* O que é CloudTrail Insights? Esse recurso opcional permite que o CloudTrail detecte automaticamente atividades de API incomuns em sua conta AWS.

### O que é o Trusted Advisor?
O AWS Trusted Advisor é um serviço que fornece orientação para ajudá-lo a reduzir custos, aumentar a performance, melhorar a segurança, verifica a tolerância a falhas e os limites de serviço. Alguns recursos dele é gratuíta e outros vem agregado ao plano de suporte(a partir do Business), então se não tiver a assinatura mensal de suporte, não terá esse serviço.

## Suporte e Definição de Preços

### Quais são os Planos de Suporte?
Os nomes, benefícios e preços dos planos mudam. Em dezembro de 2026, a página oficial apresenta:

* **Basic Support:** incluído para todos os clientes; acesso a recursos de autoatendimento, documentação, fóruns e verificações básicas de integridade.
* **Business Support+:** plano premium para workloads de produção, com suporte técnico e tempos de resposta aprimorados. Preço mínimo divulgado: US$ 29 por mês por conta ou percentual das cobranças mensais, o que for maior.
* **Enterprise Support:** suporte empresarial com orientação proativa e tempos de resposta mais rápidos. Preço mínimo divulgado: US$ 5.000 por mês ou percentual das cobranças, o que for maior.
* **Unified Operations:** nível premium avançado, com preço mínimo divulgado de US$ 50.000 por mês.

A antiga tabela com planos Developer, Business e Enterprise (e valores fixos antigos) está desatualizada. Consulte a página oficial antes da prova, pois preços, nomes e condições podem mudar

### O que é um Suporte Case?
É uma chamado ao time de suporte. Todos os chamado são denominados Case.

### Quais os tipos de Cases que podem ser aberto no Support Center?
* Service limit increase -> Solicitações para aumentar limites de recursos. Exemplo: aumentar o limite default de 10 EC2 para 50 EC2, sempres seleciona o Region e serviço.
* Account and billing support -> Cases referente a conta e cobranças.
* Technical support (Somente pra quem paga um plano de suporte) -> Suporte técnico.

### Como você paga a AWS?
#### Computação
##### Pague conforme o uso
EC2 Cobrado por hora ou segundo*(*somente linux).
##### Savings Plans
Preço mais baixo pro EC2, AWS lambda e AWS Fargate, diante de um compromisso de uso de 1 ou 3 anos. Nesse modelo, pode chegar numa economia de até 72% do custo de computação da AWS.
##### Instâncias Reservadas
Indicadas para utilização de recursos previsíveis, com desconto de até 75%. Deve se comprometer com um prazo de 1 a 3 anos, e há 3 opções de pagamento, tudo adiantado, adiantado parcialmente, ou sem adiantamento.
##### Instâncias Spot
Elas permite solicitar EC2 com desconto de até 90%, mas a AWS pode solicitar a qualquer momento a instância de volta, dando um tempo de 2 minutos.
##### Host Dedicados
São hosts físicos dedicados sem compartilhamento com outros usuários.

*Economize ao reservar; Pague menos usando mais.
* Armazenamento: Cobrado normamente por GB
* Transferência de dados: A saída é cobrada(download), upload não é cobrado, cobrado por GB.

### O que é a AWS Budgets?
No AWS Budgets, você pode criar orçamentos para planejar o uso do serviço, os custos de serviço e as reservas de instâncias.
As informações do AWS Budgets são atualizadas três vezes por dia. Isso ajuda você a definir com precisão a proximidade entre seu uso e os valores orçados ou limites de nível gratuito da AWS.
No AWS Budgets, você também pode definir alertas personalizados para quando seu uso exceder (ou estiver prestes a exceder) o valor orçado.

### O que é o AWS Cost Explorer?
O AWS Cost Explorer é uma ferramenta que permite visualizar, interpretar e gerenciar seus custos e uso da AWS ao longo do tempo.
O AWS Cost Explorer inclui um relatório básico dos custos e do uso dos cinco principais serviços da AWS de acúmulo de custos. Você pode aplicar filtros e grupos personalizados para analisar seus dados. Por exemplo, você pode exibir o uso de recursos no nível por hora.

## Arquitetura

### O que é o Well-Architected Framework?
É um conjunto de boas práticas que me guiam no projeto de infraestrutura.
É um questionário que contém perguntas sobre o seu ambiente da aws e que no final será emitido um relatório com os níveis de risco que você tem dentro da aws.
São dicas separado e pilares (*Excelencia operacional, Segurança, Confiabilidade, Performance, Otimização de custo*) para melhorar seu ambiente da aws.
Pode-se fazer uma Tag (Milestone) para marcar e medir pontos a partir que for evoluindo e melhorando a arquitetura. O Milestone é importante para acompanhar as evoluções da arquitetura a medida que vai respondendo o "formulário" do well-architected. É possível também gerar um relatório bem detalhado do momento atual.

### Quais são os seis pilares da estrutura?
* Excelência Operacional
* Segurança
* Confiabilidade
* Eficiência de performance
* Otimização de custo
* Sustentabilidade

## Migração e Inovação

###  O que é o AWS CAF?
O AWS Cloud Adoption Framework (AWS CAF) organiza orientações em seis áreas de foco chamadas __perspectivas__. Cada perspectiva aborda responsabilidades distintas. O processo de planejamento ajuda as pessoas certas em toda a organização a se prepararem para as mudanças futuras.

Em geral, as perspectivas de __negócio, pessoas e governança__ se concentram nas capacidades comerciais, enquanto as perspectivas de __plataforma, segurança e operações__ se concentram em capacidades técnicas.

### O que é o AWS Snow Family?
A AWS Snow Family é uma coleção de dispositivos físicos para transporte físico de até exabytes de dados para dentro e para fora da AWS. 
A AWS Snow Family consiste nos serviços __AWS Snowcone__(Capacidade de 8TB), __AWS Snowball__(Capacidade de 80TB) e __AWS Snowmobile__(100 petabytes).

# O que é o Amazon QuickSight?
É um serviço de business intelligence (BI) em escala de nuvem que você pode usar para fornecer easy-to-understandinsights para as pessoas com quem você trabalha, onde quer que estejam. Tipo um power BI

# Preparação para a prova
### Formato e distribuição oficial do exame CLF-C02

* 65 questões no total: 50 pontuadas e 15 não pontuadas (não identificadas).
* Tipos: múltipla escolha e múltipla resposta.
* Nota de aprovação: 700 em uma escala de 100 a 1.000.
* Os pesos oficiais são: Conceitos da nuvem (24%); Segurança e conformidade (30%); Tecnologia e serviços da nuvem (34%); Cobrança, preços e suporte (12%).

Atenção: a imagem de distribuição abaixo pode refletir uma versão antiga do exame. Use os percentuais acima, conforme o guia oficial CLF-C02.

### Outros ajustes importantes para estudar

* **EC2 e cobrança:** On-Demand não exige compromisso; Savings Plans oferecem desconto mediante compromisso de gasto/uso por 1 ou 3 anos; Reserved Instances são compromissos de 1 ou 3 anos para configurações/uso elegíveis; Spot usa capacidade ociosa e pode ser interrompida.
* **EBS x EFS x S3:** EBS = bloco para volumes/instâncias; EFS = sistema de arquivos compartilhado gerenciado, principalmente para Linux; S3 = armazenamento de objetos.
* **SNS x SQS:** SNS é publicação/assinatura e distribuição de mensagens para vários assinantes; SQS é fila para desacoplar componentes e permitir que consumidores processem mensagens.
* **CloudWatch x CloudTrail:** CloudWatch monitora métricas, logs, eventos e alarmes; CloudTrail registra atividades e chamadas de API na conta.
* **Security Group x Network ACL:** Security Group é stateful e associado a interfaces/recursos; Network ACL é stateless e atua no nível da sub-rede, com regras de permitir e negar.
* **Direct Connect x VPN:** Direct Connect fornece conectividade dedicada; VPN Site-to-Site usa túneis IPsec. Direct Connect, por si só, não garante criptografia.
* **CloudFront x Route 53:** CloudFront é CDN; Route 53 é DNS e registro/roteamento de domínios.
* **AWS Artifact:** portal para acessar relatórios e documentos de conformidade da AWS e determinados contratos.
* **AWS Budgets x Cost Explorer:** Budgets define orçamentos e alertas; Cost Explorer analisa custos e uso históricos e permite previsões.
* **CloudFormation x Elastic Beanstalk:** CloudFormation provisiona infraestrutura como código; Elastic Beanstalk facilita implantação e gerenciamento de aplicações, provisionando recursos subjacentes.

### Fontes oficiais para conferir antes da prova

* Guia do exame CLF-C02: https://docs.aws.amazon.com/pt_br/aws-certification/latest/cloud-practitioner-02/cloud-practitioner-02.html
* AWS Free Tier: https://aws.amazon.com/pt/free/
* Planos e preços do AWS Support: https://aws.amazon.com/pt/premiumsupport/pricing/
* Classes de armazenamento S3: https://docs.aws.amazon.com/pt_br/AmazonS3/latest/userguide/storage-class-intro.html
* AWS Well-Architected Framework: https://docs.aws.amazon.com/wellarchitected/latest/userguide/waf.html

### Divisão de perguntas
![image](https://user-images.githubusercontent.com/53017748/179562013-35c6d771-cb11-4d3d-89c0-f15dba44878b.png)

