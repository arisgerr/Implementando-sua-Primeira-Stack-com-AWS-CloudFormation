## <img align="center" width="40px" src="https://hermes.digitalinnovation.one/assets/diome/logo-minimized.png"> Este repositório foi criado como parte dos estudos e desafios do **Santander Code Girls** - Implementando sua Primeira Stack com AWS CloudFormation

# 🚀 Desafio DIO: Infraestrutura como Código (IaC) com AWS CloudFormation

Olá! Este repositório documenta a implementação de uma infraestrutura básica na AWS utilizando o **AWS CloudFormation**, conforme proposto no desafio de Cloud Foundation da DIO.

O objetivo foi criar uma "Stack" (conjunto de recursos) a partir de um arquivo de template declarativo, demonstrando a capacidade de provisionar infraestrutura como código (IaC).

---

## 💡 O Conceito Central: Por que IaC?

O CloudFormation é como a "planta baixa" detalhada da sua infraestrutura na AWS. Em vez de provisionar recursos manualmente pelo console (o que é lento e propenso a erros!), nós declaramos **exatamente** o que queremos (EC2, S3, IAM, etc.) em um arquivo de texto (YAML ou JSON).

O grande benefício é a **repetibilidade** e a **segurança**. Sua infraestrutura se torna previsível, auditável e pode ser recriada com um clique, em qualquer região.

| Termo Chave | Função no CloudFormation |
| :--- | :--- |
| **Template** | O arquivo YAML/JSON: A planta detalhada do projeto de infraestrutura. |
| **Stack** | O conjunto de recursos (EC2, S3, etc.) que é gerenciado como uma única unidade. |
| **Rollback** | O "Botão Desfazer": Se algo falhar durante a criação, a Stack é revertida para o estado anterior. |

---

## 🏗️ Minha Stack Implementada

O template principal deste desafio (`templates/infrastructure-stack.yaml`) demonstrou a criação de um ambiente fundamental para qualquer aplicação na nuvem:

### 🎯 Recursos Provisionados

1.  **Máquina Virtual (EC2):** Uma instância base (`t2.micro`).
2.  **Segurança de Rede (`SecurityGroup`):** Firewall simples que permite acesso **SSH (Port 22)**.
3.  **Armazenamento de Objetos (S3):** Um bucket simples.
4.  **Identidade e Acesso (IAM):** Criação de um `IAMUser` e `IAMGroup`.

### 🧩 Funcionalidades e Aprendizados do Template

| Seção do YAML | O que aprendi a usar | Por que é Importante? |
| :--- | :--- | :--- |
| **`Parameters`** | Variáveis de entrada (`InstanceType`). | Torna o template flexível, permitindo alterar o tipo de máquina sem mexer no código base. |
| **`Mappings`** | Tabela de busca de valores (ex: `UbuntuMap`). | Garante que o template funcione em diferentes regiões, pois o ID da AMI é buscado corretamente via **`!FindInMap`**. |
| **`!Ref` (Referência)** | Conecta recursos (ex: `!Ref EC2SecurityGroup`). | Garante que os recursos sejam criados na ordem correta, resolvendo dependências automaticamente. |
| **`UserData` + `Fn::Base64`** | Scripts de inicialização. | Permite a automação de comandos (ex: `apt-get install python3-pip`) no primeiro boot da EC2. |

---

### 📄 Exemplo Extra: Servidor Web Rápido

O arquivo `webserver-apache.yaml` ilustra como o CloudFormation orquestra a criação de um servidor web funcional:

1.  Cria o Security Group (firewall).
2.  Cria a Instância EC2, **referenciando** o firewall.
3.  Roda o script de inicialização para **instalar e iniciar o Apache**.

Tudo isso é feito de forma transacional; se uma etapa falhar, o serviço tenta reverter as alterações.

---

## ✅ Conclusão do Desafio

Este desafio me permitiu consolidar a teoria sobre os serviços AWS e transformá-la em prática usando a poderosa ferramenta de IaC, o CloudFormation.

Estou pronto(a) para construir e gerenciar ambientes de nuvem de forma **escalável, repetível e confiável**!

## Fontes   
- [AWS CloudFormation – Documentação Oficial](https://docs.aws.amazon.com/pt_br/AWSCloudFormation/latest/UserGuide/gettingstarted.walkthrough.html)


 ### 🔗 Desafio proposto por [Digital Innovation One - DIO](https://www.dio.me/)
