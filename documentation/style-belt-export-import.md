# Exportar e importar Style__c e Belt__c

`Style__c` guarda os estilos ensinados na academia. `Belt__c` guarda as graduações de cada estilo: um registro por faixa e grau. `Belt__c` é master-detail de `Style__c`, pelo relacionamento `Belts__r`. Os dois objetos são dados de referência, e por isso costumam ser levados de uma org para outra (por exemplo, para popular uma scratch org).

As queries abaixo também estão em [scripts/soql/style-belt.soql](../scripts/soql/style-belt.soql). Esse arquivo usa comentários `//`, então ele serve para o VS Code (selecione uma query e rode **SFDX: Execute SOQL Query with Currently Selected Text**). Na CLI, passe a query como texto, como nos comandos deste documento.

Nos comandos, troque `<org>` pelo alias da org (por exemplo, `kungfu-dev`).

## Campos

| Objeto | Campo | Tipo | Obrigatório |
|---|---|---|---|
| Style__c | Name | Texto | Sim |
| Style__c | Active__c | Checkbox (padrão `true`) | Não |
| Belt__c | Name | Texto | Sim |
| Belt__c | Style__c | Master-detail para Style__c | Sim |
| Belt__c | Sort_Order__c | Número (3,0) | Sim |
| Belt__c | Color__c | Texto (30) | Não |
| Belt__c | Degree__c | Número (2,0, padrão `0`) | Não |

## Queries

**Pai e filhos juntos.** Use esta para exportar e importar em outra org.

```sql
SELECT Id, Name, Active__c,
    (SELECT Id, Name, Color__c, Degree__c, Sort_Order__c
     FROM Belts__r
     ORDER BY Sort_Order__c)
FROM Style__c
ORDER BY Name
```

O campo `Style__c` não entra na subquery. A estrutura aninhada já liga cada Belt ao seu Style, e é isso que permite importar em outra org, onde os Ids são diferentes.

**Só Style__c**

```sql
SELECT Id, Name, Active__c
FROM Style__c
ORDER BY Name
```

**Só Belt__c, com o nome do Style**

```sql
SELECT Id, Name, Color__c, Degree__c, Sort_Order__c, Style__c, Style__r.Name
FROM Belt__c
ORDER BY Style__r.Name, Sort_Order__c
```

## Exportar

### JSON, para importar em outra org

```bash
sf data export tree --plan --output-dir data --target-org <org> \
  --query "SELECT Id, Name, Active__c, (SELECT Id, Name, Color__c, Degree__c, Sort_Order__c FROM Belts__r ORDER BY Sort_Order__c) FROM Style__c ORDER BY Name"
```

O comando grava em `data/` um arquivo JSON por objeto e um arquivo de plano terminado em `-plan.json`. O plano diz em que ordem importar (Style antes de Belt) e como ligar os registros.

### CSV, para consultar ou abrir numa planilha

```bash
sf data query --result-format csv --target-org <org> \
  --query "SELECT Id, Name, Active__c FROM Style__c ORDER BY Name" > data/styles.csv

sf data query --result-format csv --target-org <org> \
  --query "SELECT Id, Name, Color__c, Degree__c, Sort_Order__c, Style__c, Style__r.Name FROM Belt__c ORDER BY Style__r.Name, Sort_Order__c" > data/belts.csv
```

Os CSVs trazem os Ids da org de origem. Para levar os dados para outra org, use o JSON.

## Importar

```bash
sf data import tree --plan data/<arquivo>-plan.json --target-org <org>
```

Use o nome do arquivo `-plan.json` que o export criou em `data/`.

Antes de importar:

- **A org de destino precisa ter os objetos e campos.** Faça o deploy de `force-app` antes.
- **A importação sempre cria registros novos.** Ela não atualiza nem compara com o que já existe. Se rodar duas vezes na mesma org, os Styles e Belts ficam duplicados.

## Erro "No such column 'Active__c' on entity 'Style__c'"

```
ERROR at Row:1:Column:18
No such column 'Active__c' on entity 'Style__c'.
```

O campo existe no projeto, mas a org não o mostra para o seu usuário. Há duas causas possíveis.

**1. O usuário não tem acesso ao campo (field-level security).** Esta é a causa mais provável. O projeto não tem nenhum permission set nem profile. Quando um campo é criado por deploy sem essa configuração, nenhum perfil recebe acesso a ele, nem o System Administrator. Para a API, um campo sem acesso é tratado como se não existisse.

O mesmo erro deve aparecer com `Color__c` e `Degree__c`, que também não são obrigatórios. `Name`, `Sort_Order__c` e o master-detail `Style__c` não têm esse problema, porque campos obrigatórios estão sempre visíveis.

**2. O campo não foi enviado para a org.**

Para saber qual é a causa, liste os campos que existem na org:

```bash
sf org list metadata --metadata-type CustomField --target-org <org> | grep -E "Style__c\.|Belt__c\."
```

- Se `Style__c.Active__c` aparece na lista, a causa é a 1. Em **Setup > Object Manager > Style > Fields & Relationships > Active > Set Field-Level Security**, marque **Visible** no seu perfil. Faça o mesmo com `Color__c` e `Degree__c` em **Belt**. Outra opção é dar acesso por um permission set atribuído ao seu usuário.
- Se não aparece, a causa é a 2. Faça o deploy do objeto:

  ```bash
  sf project deploy start --source-dir force-app/main/default/objects/Style__c --target-org <org>
  ```

  Depois confira o acesso ao campo, como na causa 1.

Para não repetir esse problema em toda org nova, vale incluir no projeto um permission set que dê acesso a esses campos.
