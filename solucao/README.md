# ✅ Solução — Desafio DevOps #02 — S3 + Lambda com CloudFormation (Nível Intermediário)

Parabéns por chegar até aqui!  
Esta é a solução completa do **Desafio DevOps #02 — CloudFormation Intermediário**, onde o objetivo foi **evoluir o fluxo básico S3 → Lambda** criado no nível iniciante para um cenário mais próximo do uso real.

Nesta solução, além do processamento de arquivos, foram adicionados **parâmetros, mappings, integração com SNS, envio de e‑mail e ajustes de IAM**.

## 🎯 O que foi implementado nesta solução?

Esta solução inclui todas as evoluções propostas no nível intermediário:

### ✔ 1. **S3 Bucket parametrizado**
O bucket S3 agora é definido via **Parameter** (`BucketName`), evitando valores fixos no template.  
Ele continua configurado para disparar eventos `s3:ObjectCreated:*` sempre que um arquivo é enviado.

### ✔ 2. **Função Lambda com lógica de negócio**
A Lambda foi mantida como **inline (`ZipFile`)**, mas agora executa uma lógica mais realista:

- Lê um **arquivo CSV de vendas** enviado ao S3
- Conta o número total de vendas
- Soma o valor total (`amount`)
- Envia um **resumo do processamento por e‑mail** via SNS

Essa evolução simula um fluxo real de processamento serverless.

### ✔ 3. **Uso de Parameters**
Foram introduzidos **Parameters** para tornar o template reutilizável:

- Nome do bucket S3
- Endereço de e‑mail para notificações

Esses valores são informados diretamente no momento do deploy.

### ✔ 4. **Uso de Mappings**
Foram utilizados **Mappings** para criar o nome da Lambda de acordo com a região.

Isso simula decisões de arquitetura comuns em ambientes distribuídos, sem exigir parâmetros adicionais do usuário.

### ✔ 5. **Integração com SNS**
A solução inclui:

- Um **tópico SNS**
- Uma **subscription do tipo email**
- Envio automático de notificações após o processamento do arquivo

O endereço de e‑mail é fornecido via parameter e deve ser **confirmado após o deploy**.

### ✔ 6. **Variáveis de ambiente na Lambda**
O ARN do tópico SNS é passado para a Lambda por meio de **variáveis de ambiente**, mantendo o código desacoplado da infraestrutura:

```yaml
Environment:
  Variables:
    SNS_TOPIC_ARN: !Ref SnsTopic
```

### ✔ 7. **IAM Role com permissões reais**

A IAM Role da Lambda foi refinada para refletir um cenário real:

* Escrita de logs no CloudWatch
* `sns:Publish` para envio de notificações
* `s3:GetObject` para leitura dos arquivos de vendas

As permissões seguem o **princípio do menor privilégio**.

## 📄 Arquivo principal desta solução

O template final está no arquivo:

```
template.yaml
```

Ele contém todos os recursos necessários para o funcionamento do fluxo **S3 → Lambda → SNS → Email**.

## ▶️ Como executar esta solução

### 1. Valide o template

```bash
aws cloudformation validate-template --template-body file://solucao/template.yaml
```

### 2. Faça o deploy do stack

```bash
aws cloudformation deploy \
  --template-file solucao/template.yaml \
  --stack-name desafio-devops-02-intermediario \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides \
    BucketName=desafio-devops-02-<SEU_USUARIO> \
    NotificationEmail=seu-email@exemplo.com
```

### 3. Confirmar o e‑mail do SNS

Após o deploy, a AWS enviará um e‑mail de confirmação do SNS.  
O fluxo só funcionará após essa confirmação.

### 4. Envie o arquivo CSV de exemplo para o bucket.

O repositório já inclui um arquivo de exemplo em:

    exemplos/vendas.csv

Faça o upload usando:

```bash
aws s3 cp exemplos/vendas.csv s3://<BucketName>/
```

### 4. Verifique o resultado:

* Logs da Lambda no **CloudWatch Logs**
* E‑mail recebido com o **resumo das vendas processadas**

## 🧹 Como destruir a infraestrutura

Para apagar completamente a infraestrutura criada:

```bash
aws s3 rm s3://<BucketName> --recursive
aws cloudformation delete-stack --stack-name desafio-devops-02-intermediario
```

## 📌 Observações importantes

- CloudFormation **não remove buckets que contêm objetos**
- O uso de ARNs dinâmicos evita dependências circulares
- O template já reflete vários padrões utilizados em projetos reais
- Erros como `AccessDenied` e dependência circular fazem parte do aprendizado

## 🔜 Próximos Passos

Se você concluiu este desafio e revisou a solução, o próximo passo é avançar para:

➡️ **Desafio DevOps #02 — Nível Avançado** *(em breve)*  

Neste próximo nível, você irá evoluir esta mesma infraestrutura, aplicando práticas mais avançadas de CloudFormation, incluindo:

- Introduzir **Conditions** para ambientes (dev/prod)
- Adicionar **CI/CD** para CloudFormation
- Automatizar validações (`cfn-lint`)
- **Desacoplar o código da Lambda**, criando arquivos separados e empacotando o artefato via S3

Se quiser discutir esta solução ou compartilhar sua própria implementação, participe da comunidade no Discord!  
Link: <https://discord.gg/RgcC7YytVZ>

Bom estudo e continue evoluindo na trilha DevOps! 🚀🔥