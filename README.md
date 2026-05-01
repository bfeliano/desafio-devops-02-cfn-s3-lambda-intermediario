# 🧩 Desafio DevOps #02 — S3 + Lambda com CloudFormation (Nível Intermediário)

Este é o nível intermediário do **Desafio DevOps #02**, criado para aprofundar o uso de **AWS CloudFormation** e evoluir a solução construída no nível iniciante.

Neste estágio, o foco deixa de ser apenas criar recursos funcionando e passa a ser **organizar e parametrizar o template**, tornando-o mais flexível e próximo de cenários reais de uso em arquiteturas serverless.

Neste desafio, você irá evoluir o fluxo existente implementando melhorias como:

* Uso de **Parameters** para customização do template
* Uso de **Mappings** para adaptar comportamentos por ambiente ou região
* Integração com **SNS** para envio de notificações a partir da Lambda
* Organização mais clara do template CloudFormation
* IAM melhor definido para suportar os novos recursos

A proposta continua sendo oferecer um ambiente prático para estudo, agora com um nível maior de controle e reutilização.  
👉 a pasta **desafio/** contém a base para você evoluir  
👉 a pasta **solucao/** contém a implementação final do nível intermediário

## 🤝 Participe da Comunidade

Tem dúvidas sobre o desafio ou quer compartilhar sua solução?  
Entre no nosso Discord oficial:

[![Discord](https://img.shields.io/badge/Discord-Desafios%20DevOps-5865F2?style=flat&logo=discord&logoColor=white)](https://discord.gg/RgcC7YytVZ)

Lá você encontrará fóruns por desafio, ajuda da comunidade e novidades sobre próximos desafios DevOps.

Divirta-se aprendendo DevOps com CloudFormation! ☁️💻🔥

## 📁 Estrutura do Repositório

```
desafio-devops-02-cfn-s3-lambda-intermediario/
│
├── desafio/       → Onde você deve evoluir o template do nível iniciante
├── solucao/       → Solução completa e funcional
└── README.md      → Este arquivo
```

## 📌 Como completar o seu desafio?

Todo o desenvolvimento do seu código deve ser feito dentro da pasta:

```
/desafio
```
Nela você encontrará como base o template funcional do nível iniciante.  
A partir dessa base, sua tarefa é evoluir a solução adicionando parametrização, integração com SNS e melhorias de organização conforme descrito no README dessa pasta.

Quando terminar ou quiser comparar sua abordagem, a solução final está disponível em:

```
/solucao
```

## 🛠️ Pré-requisitos

Antes de começar, certifique-se de ter:

- **AWS CLI** configurado (`aws configure`)  
  Instalação: https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html  
  Configuração: https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-quickstart.html

- **Conta AWS** com permissões básicas de:
  * CloudFormation
  * S3
  * Lambda
  * IAM
  * CloudWatch Logs

## 🔜 Próximos Passos

Este desafio faz parte de uma trilha contínua de aprendizado DevOps.

Depois de concluir este nível, você poderá avançar para:

➡️ **Desafio DevOps #02 — Nível Avançado** *(em breve)*  
Nesse próximo nível, o foco será aprofundar ainda mais o uso de CloudFormation, explorando **Conditions**, templates mais dinâmicos, validações, automação e práticas próximas do uso real em ambientes produtivos.

## 🤝 Contribuições

Pull requests com melhorias em documentação, estrutura ou sugestões para novos desafios são bem-vindos!

## 📄 Licença

Este projeto está sob a licença MIT. Consulte o arquivo `LICENSE` para mais detalhes.
