
***
# Welcome to the Torcida-express wiki!

## 	Descrição do Negócio do Projeto

NEGÓCIO: é a definição de quais produtos e serviços a organização pretende fornecer, para quais mercados e quais clientes 

Um dos problemas seria a concorrência entre as companhias aéreas e tentar encontrar um melhor custo-benefício entre elas.
A demanda seria os torcedores com destinos nos locais onde seus clubes irão disputar seus jogos.
Uma das vantagens seria o fácil acesso de locomoção de um torcedor para assistir seu clube, promoções para torcedor de ingressos incluso nas viagens, o diferencial seria o foco 100% entre torcedor e clube 

## 	Descrição de Processos de Negócio

PROCESSO DE NEGÓCIO: são as tarefas ou o conjunto de atividades realizadas por uma  empresa para alcançar seus resultados e gerar mais valor ao cliente.

Agendamento: Agendamento de viagens para assistir seu time jogar nas datas especificas conforme o calendário dos campeonatos.

Venda: Comprar a passagens com preços mais acessíveis e conseguir os melhores assentos no estádio e no voo

Check-in: Enviando as passagens para o e-mail e celular facilitando o embarque.
 

Pós-venda: Suporte ao usuário, promoções e parcerias com os clubes 


## 	Modelagem dos Processos de Negócio

![image](https://github.com/user-attachments/assets/d3135cef-f759-4087-859f-0aeda2af413a)

## Detalhamento das tarefas do processo 

![image](https://github.com/user-attachments/assets/cf05bd92-2000-4ddc-996b-6dfe6be23c1c)

![image](https://github.com/user-attachments/assets/da275f17-728a-48f8-95b2-fc7dde18b5f9)

![image](https://github.com/user-attachments/assets/40e7fbb7-ad88-4263-8f23-0edd41eea3cc)

![image](https://github.com/user-attachments/assets/f3ea665c-0df6-466e-aecc-66b7cbcf9f9d)



## Modelo de Processo de Software
**Modelo escolhido**: Modelo incremental

**Justificativa**: O modelo incremental é ideal para o desenvolvimento do Torcida Express, pois permite entregar partes funcionais do sistema de forma gradual, começando por funcionalidades básicas como agendamento de viagens e venda de passagens. À medida que os requisitos evoluem, é possível incorporar novos incrementos, como promoções personalizadas, integração com clubes e check-in automático. Isso garante flexibilidade, rápida entrega de valor e maior adaptabilidade às mudanças de mercado e feedback dos usuários.

## Stakeholders do Software 

![image](https://github.com/user-attachments/assets/6ebbd653-709d-43ff-865a-bd0cb156bffb)

## Técnica de Coleta de Requisitos 

**Técnica utilizada**: Formulários online para usuários e entrevistas com stakeholders estratégicos.

**Justificativa**: A utilização de formulários estruturados é apropriada para coletar informações detalhadas de um grande número de usuários, como torcedores e viajantes, de forma prática e eficiente. Essa técnica permite obter dados quantitativos sobre as preferências, expectativas e necessidades do público-alvo, otimizando o tempo e os recursos do projeto. Além disso, serão realizadas entrevistas com stakeholders estratégicos, como representantes dos clubes e empresas parceiras, para esclarecer pontos específicos e garantir que os requisitos do sistema estejam alinhados aos objetivos do negócio.

## Requisitos do Software 
Nesta seção serão detalhados os requisitos funcionais e não funcionais.
### Requisitos Funcionais

•	RF1: O sistema deve permitir ao usuário buscar pacotes de viagem com base no time e data da partida.

•	RF2: O sistema deve exibir os detalhes do pacote (voo, ingresso, preço).

•	RF3: O sistema deve permitir que o usuário efetue o login e realize o cadastro.

•	RF4: O sistema deve permitir a compra do pacote de viagem.

•	RF5: O sistema deve enviar as passagens e ingressos por e-mail e SMS.

•	RF6: O sistema deve exibir promoções e ofertas personalizadas.

•	RF7: O sistema deve permitir ao administrador cadastrar novos pacotes e editar existentes.


### Requisitos não funcionais

•	RNF1: O sistema deve estar disponível 99% do tempo (alta disponibilidade).

•	RNF2: O sistema deve garantir a segurança dos dados pessoais e de pagamento dos usuários utilizando de protocolos de criptografia e autenticação de dois fatores.

•	RNF3: A interface deve ser intuitiva e responsiva para dispositivos móveis.

•	RNF4: O tempo de resposta para buscas deve ser inferior a 3 segundos.

•	RNF5: O sistema deve ser interoperável com APIs de companhias aéreas e sistemas de venda de ingressos.



## Regras de Negócio

•	RN01: Cada pacote de viagem deve conter voo de ida e volta, ingresso do jogo e preço final fechado.

•	RN02: O sistema só exibirá pacotes com disponibilidade de assentos e ingressos.

•	RN03: A compra só pode ser realizada por usuários cadastrados.

•	RN04: Cancelamentos são permitidos até 72 horas antes da partida.

•	RN05: O sistema deve aplicar automaticamente promoções quando disponíveis.


## Protótipos

![image](https://github.com/user-attachments/assets/c7f2c38d-dfdc-4e21-848c-78d0d5d60a47)
### Tela inicial, usuário seleciona seu time preferido.



![image](https://github.com/user-attachments/assets/73e52449-3e8a-4901-9393-d7e7accb7e17)
### Tela de seleção de partida/ voo.



![image](https://github.com/user-attachments/assets/2c6fbe70-02d7-4b9e-af94-9af879aee44a)
### Tela para seleção de assento.



![image](https://github.com/user-attachments/assets/32a05f9e-bfb8-4dc0-98c2-40e85385c91a)
### Tela com detalhes do voo.



![image](https://github.com/user-attachments/assets/c30d9609-150b-41d5-8567-04c203cceead)
### Tela de cadastro



![image](https://github.com/user-attachments/assets/fe27da60-9b9d-47c3-a375-37e50ee9b64c)
### Tela de login.



![image](https://github.com/user-attachments/assets/5dddbe80-4228-45b1-9b64-6ad38a3bc398)
### Calendário de partidas



![image](https://github.com/user-attachments/assets/0599a3ae-463b-4985-a482-2b04274bcd2b)
### Tela de confirmação de pagamento

![image](https://github.com/user-attachments/assets/40379368-a8c3-43ef-b52f-946053246681)
### Tela de check-in

![image](https://github.com/user-attachments/assets/2b6f095b-808f-4742-a413-2a70a9c052d5)
### Tela de configuração

## Histórias de Usuário 

•  **H1**: Como torcedor, eu quero buscar pacotes de viagem com base no time e na data do jogo, para que eu possa acompanhar meu time com facilidade.
**Critério de aceitação**: O sistema deve permitir que o usuário selecione um time e uma data, exibindo apenas os pacotes correspondentes.

•  **H2**: Como usuário, eu quero visualizar os detalhes do pacote de viagem, para saber exatamente o que está incluso antes de comprar.
**Critério de aceitação**: O sistema deve exibir informações do voo, ingresso do jogo e preço do pacote ao acessar os detalhes.

•  **H3**: Como usuário, eu quero realizar login ou cadastro na plataforma, para poder comprar pacotes e gerenciar minhas reservas.
**Critério de aceitação**: O sistema deve permitir que o usuário se autentique via e-mail e senha, ou realize um novo cadastro com dados obrigatórios.

•  **H4**: Como usuário, eu quero comprar um pacote de viagem, para garantir minha presença no jogo.
**Critério de aceitação**: O sistema deve permitir a seleção do pacote e a finalização da compra, gerando um comprovante.

•  **H5**: Como usuário, eu quero receber minhas passagens e ingressos por e-mail ou SMS, para ter acesso rápido aos documentos.
**Critério de aceitação**: Após a confirmação da compra, o sistema deve enviar automaticamente as passagens e ingressos para o e-mail ou número de celular do usuário.

•  **H6**: Como usuário, eu quero visualizar promoções e ofertas personalizadas, para aproveitar descontos nos pacotes de viagem.
**Critério de aceitação**: O sistema deve exibir na tela inicial as promoções ativas e ofertas relacionadas ao histórico do usuário.

•  **H7**: Como administrador, eu quero cadastrar e editar pacotes de viagem, para manter a plataforma sempre atualizada com novos jogos e ofertas.
**Critério de aceitação**: O sistema deve permitir ao administrador criar novos pacotes e alterar informações dos pacotes já cadastrados

## Diagrama de contexto

![image](https://github.com/user-attachments/assets/56de6d49-371e-4d77-a598-b2d491aa883b)

## Diagrama de casos de uso 

![Novo mural](https://github.com/user-attachments/assets/5d1de0d1-340f-49cc-8569-ccbb4efe5291)

## Especificação de Casos de Uso

![image](https://github.com/user-attachments/assets/a52c72ea-9ec6-4f88-a854-08a519a1e07f)

## Modelo de Domínio

![Modelo Conceitual](https://github.com/user-attachments/assets/f898e9ff-feff-45dd-91c6-3cc43002b7c1)

## Descrição das Classes de Domínio

![image](https://github.com/user-attachments/assets/8f844ad0-c171-487d-ab90-a28207c8777d)






***
