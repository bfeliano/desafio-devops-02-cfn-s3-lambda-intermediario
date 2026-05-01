# 🧩 Desafio DevOps #02 — S3 + Lambda com CloudFormation (Nível Intermediário)

Bem-vindo(a) ao nível intermediário do **Desafio DevOps #02**!  
Aqui você irá evoluir a solução criada no nível iniciante, aprofundando o uso de **AWS CloudFormation** e tornando o template mais flexível, organizado e próximo de cenários reais.

Neste nível, além do fluxo **S3 → Lambda**, você irá integrar **SNS** para envio de notificações por e‑mail sempre que um arquivo for processado.

## 🎯 Objetivo

Dentro desta pasta (`/desafio`), você encontrará como base o **template CloudFormation funcional** do nível iniciante.

A partir dessa base, o objetivo é evoluir a solução para incluir:

1. Uso de **Parameters** para customização do template
2. Uso de **Mappings** para tornar o template mais flexível
3. Integração com **SNS**
4. Envio de notificações por **e‑mail**
5. Ajustes na **IAM Role** da Lambda
6. Outputs adicionais para facilitar testes e validação

O foco aqui não é criar novos recursos isoladamente, mas **evoluir o template existente**, tornando-o mais reutilizável e alinhado a fluxos serverless reais.

# 💬 Dicas importantes para te ajudar

## 💡 1. Utilize Parameters para evitar valores fixos

Identifique valores que podem virar parâmetros, como:

* Nome do bucket
* Nome do tópico SNS
* Endereço de e‑mail para notificação
* Timeout ou memória da Lambda

Documentação: https://docs.aws.amazon.com/pt_br/AWSCloudFormation/latest/UserGuide/parameters-section-structure.html

### ✅ Exemplo básico de `Parameters`

```yaml
Parameters:
  BucketName:
    Type: String
    Description: Nome do bucket S3 utilizado no desafio
[...]
Resources:
  S3Bucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Ref BucketName
```

## 💡 2. Use Mappings para tornar o template mais flexível

Mappings permitem definir **valores estáticos organizados**, que podem variar por critério como **região** ou **ambiente**, sem a necessidade de parâmetros externos.

Eles são úteis para cenários como:

* Memória da Lambda por região
* Timeout por ambiente
* Outras configurações que não precisam ser alteradas a cada deploy

Documentação oficial: https://docs.aws.amazon.com/pt_br/AWSCloudFormation/latest/UserGuide/mappings-section-structure.html

### ✅ Exemplo básico de `Mappings`

```yaml
Mappings:
  Naming:
    us-east-1:
      Prefix: us
    eu-west-1:
      Prefix: eu
[...]
Resources:
  Lambda:
    Type: AWS::Lambda::Function
    Properties:
      FunctionName: !Sub
        - "desafio-devops-02-lambda-${Prefix}"
        - Prefix: !FindInMap
            - Naming
            - !Ref AWS::Region
            - Prefix
```

Nesse exemplo, a configuração da Lambda muda automaticamente de acordo com a **região onde o stack é criado**, sem alterar o template.

## 💡 3. Criação e Configuração do SNS

Você deverá:

* Criar um recurso `AWS::SNS::Topic`
* Criar um `AWS::SNS::Subscription` do tipo **email**
* Informar seu próprio e‑mail via **Parameter**
* Confirmar o subscription recebido por e‑mail após o deploy
* Conceder permissão `sns:Publish` à Lambda

⚠️ **Importante:** o fluxo só funciona após **confirmar o e‑mail de subscription** enviado pela AWS.

Documentação:

* https://docs.aws.amazon.com/pt_br/AWSCloudFormation/latest/TemplateReference/aws-resource-sns-topic.html
* https://docs.aws.amazon.com/pt_br/AWSCloudFormation/latest/TemplateReference/aws-resource-sns-subscription.html

## 💡 4. Conecte o SNS à Lambda via variáveis de ambiente

Para que a Lambda consiga publicar mensagens no SNS, o ARN do tópico deve ser passado através de **variáveis de ambiente**.

Isso evita valores fixos no código e mantém a lógica desacoplada da infraestrutura.

No recurso da Lambda, adicione algo como:

```yaml
Environment:
  Variables:
    SNS_TOPIC_ARN: !Ref SnsTopic
```

Além disso, certifique-se de que a IAM Role da Lambda possua permissão para executar:

* `sns:Publish`

A partir desse ponto, o código da Lambda pode acessar o ARN do tópico usando:

```python
os.environ["SNS_TOPIC_ARN"]
```

Documentação: https://docs.aws.amazon.com/pt_br/AWSCloudFormation/latest/TemplateReference/aws-properties-lambda-function-environment.html

## 💡 5. Código completo da Lambda (copie e cole)

Abaixo está o **código completo da Lambda** que deve ser utilizado neste nível.  
Ele simula um cenário real de processamento de dados de vendas e:

* Lê um arquivo **CSV de vendas** enviado ao S3
* Conta o **número total de vendas**
* Soma o **valor total vendido**
* Publica um **resumo no SNS**, que será enviado por e‑mail

Use este código inline no campo `Code → ZipFile`:

```python
import json
import urllib.parse
import boto3
import csv
import os

s3 = boto3.client("s3")
sns = boto3.client("sns")

def lambda_handler(event, context):
    record = event["Records"][0]
    bucket = record["s3"]["bucket"]["name"]
    key = urllib.parse.unquote_plus(record["s3"]["object"]["key"])

    print(f"Arquivo recebido: {key} no bucket {bucket}")

    # Baixar o arquivo do S3
    response = s3.get_object(Bucket=bucket, Key=key)
    content = response["Body"].read().decode("utf-8").splitlines()

    reader = csv.DictReader(content)

    total_sales = 0
    total_amount = 0.0

    for row in reader:
        total_sales += 1
        total_amount += float(row["amount"])

    message = f"""
      ✅ Arquivo de vendas processado com sucesso

      Bucket: {bucket}
      Arquivo: {key}

      Total de vendas: {total_sales}
      Valor total vendido: R$ {total_amount:.2f}
      """

    sns.publish(
        TopicArn=os.environ["SNS_TOPIC_ARN"],
        Subject="Resumo de vendas processadas",
        Message=message
    )

    print("Resumo de vendas enviado para o SNS")

    return {
        "statusCode": 200,
        "body": json.dumps("Processamento concluído")
    }
```

# ▶️ Como testar seu template

1.  Valide:

```bash
aws cloudformation validate-template --template-body file://desafio/template.yaml
```

2.  Faça o deploy da stack informando os parâmetros obrigatórios:

```bash
aws cloudformation deploy \
  --template-file desafio/template.yaml \
  --stack-name desafio-devops-02-intermediario \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides \
    BucketName=desafio-devops-02-<SEU_USUARIO> \
    NotificationEmail=seu-email@exemplo.com
```

> Ajuste os valores dos parâmetros conforme necessário.  
> O e‑mail informado será usado para receber as notificações do SNS.

3.  Confirme o e‑mail de subscription enviado pelo SNS.

⚠️ **Importante:** o fluxo só funcionará após confirmar o e‑mail recebido.

4.  Envie o arquivo CSV de exemplo para o bucket.

O repositório já inclui um arquivo de exemplo em:

    exemplos/vendas.csv

Faça o upload usando:

```bash
aws s3 cp exemplos/vendas.csv s3://<BucketName>/
```

5.  Verifique o resultado:

* Logs da Lambda no **CloudWatch Logs**
* E‑mail recebido com o **resumo das vendas processadas**

# 🧹 Como destruir a infraestrutura

```bash
aws s3 rm s3://<BucketName> --recursive
aws cloudformation delete-stack --stack-name desafio-devops-02-intermediario
```

# ❗ Quando consultar a solução?

Apenas depois que você tentar resolver sozinho(a).  
A solução completa está na pasta solucao.


Boa sorte e divirta-se aprendendo DevOps na prática! 🚀🔥