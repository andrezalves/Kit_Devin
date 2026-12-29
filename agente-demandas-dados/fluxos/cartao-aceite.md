# Mensagem de aceite no Teams

Usada pelo Fluxo 4 para o solicitante responder ao escopo. Para aprovar, ele precisa marcar as 6 confirmações. Para pedir ajuste, precisa escrever o que mudar.

Ainda não testada no Teams da empresa.

## Como usar

1. No Power Automate, adicione **Microsoft Teams > Postar cartão adaptável e aguardar uma resposta**, como **Bot de fluxo**, em **Chat com o bot de fluxo**, para o e-mail do solicitante.
2. Copie o bloco abaixo para o campo do cartão e troque cada `[campo]` pelo conteúdo dinâmico.
3. No lugar de `[Texto_aceite preparado]`, use a expressão a seguir. Ela evita que aspas e quebras de linha quebrem o cartão:

   `replace(replace(replace(outputs('Texto_aceite'), decodeUriComponent('%0D'), ''), '"', '\"'), decodeUriComponent('%0A'), '\n\n')`

4. Ative **Atualizar cartão** com o texto `Resposta registrada. Obrigado!`

O solicitante não tem acesso à pasta do time. Antes de enviar, use **SharePoint > Conceder acesso a um item ou pasta**, só para o PDF, só para o e-mail dele e com permissão de leitura.

## Cartão

```json
{
  "type": "AdaptiveCard",
  "$schema": "http://adaptivecards.io/schemas/adaptive-card.json",
  "version": "1.4",
  "body": [
    {
      "type": "TextBlock",
      "text": "Aceite do escopo: DEM-[ID], versão [versao]",
      "weight": "Bolder",
      "size": "Medium",
      "wrap": true
    },
    {
      "type": "TextBlock",
      "text": "[Título]",
      "wrap": true,
      "spacing": "Small"
    },
    {
      "type": "TextBlock",
      "text": "[Texto_aceite preparado]",
      "wrap": true
    }
  ],
  "actions": [
    {
      "type": "Action.OpenUrl",
      "title": "Abrir o PDF",
      "url": "https://exemplo.com/link-do-pdf"
    },
    {
      "type": "Action.ShowCard",
      "title": "Aprovar",
      "card": {
        "type": "AdaptiveCard",
        "body": [
          {
            "type": "TextBlock",
            "text": "Confirme cada item para aprovar:",
            "weight": "Bolder",
            "wrap": true
          },
          {
            "type": "Input.Toggle",
            "id": "confirmacao_1",
            "title": "A comparação mostra tudo o que eu pedi",
            "valueOn": "true",
            "valueOff": "false",
            "value": "false",
            "wrap": true,
            "isRequired": true,
            "errorMessage": "Confirme este item ou escolha Pedir ajuste"
          },
          {
            "type": "Input.Toggle",
            "id": "confirmacao_2",
            "title": "Vi o desenho do produto final, e é isso que preciso",
            "valueOn": "true",
            "valueOff": "false",
            "value": "false",
            "wrap": true,
            "isRequired": true,
            "errorMessage": "Confirme este item ou escolha Pedir ajuste"
          },
          {
            "type": "Input.Toggle",
            "id": "confirmacao_3",
            "title": "Sei o que não está incluído",
            "valueOn": "true",
            "valueOff": "false",
            "value": "false",
            "wrap": true,
            "isRequired": true,
            "errorMessage": "Confirme este item ou escolha Pedir ajuste"
          },
          {
            "type": "Input.Toggle",
            "id": "confirmacao_4",
            "title": "Concordo com a lista de homologação e com quem vai homologar",
            "valueOn": "true",
            "valueOff": "false",
            "value": "false",
            "wrap": true,
            "isRequired": true,
            "errorMessage": "Confirme este item ou escolha Pedir ajuste"
          },
          {
            "type": "Input.Toggle",
            "id": "confirmacao_5",
            "title": "Concordo com as datas",
            "valueOn": "true",
            "valueOff": "false",
            "value": "false",
            "wrap": true,
            "isRequired": true,
            "errorMessage": "Confirme este item ou escolha Pedir ajuste"
          },
          {
            "type": "Input.Toggle",
            "id": "confirmacao_6",
            "title": "Sei que mudanças depois do aceite são um novo registro",
            "valueOn": "true",
            "valueOff": "false",
            "value": "false",
            "wrap": true,
            "isRequired": true,
            "errorMessage": "Confirme este item ou escolha Pedir ajuste"
          },
          {
            "type": "Input.Text",
            "id": "comentario_aceite",
            "label": "Comentário (opcional)",
            "isMultiline": true
          }
        ],
        "actions": [
          {
            "type": "Action.Submit",
            "title": "Confirmar aprovação",
            "data": {
              "resposta": "aprovar"
            }
          }
        ]
      }
    },
    {
      "type": "Action.ShowCard",
      "title": "Pedir ajuste",
      "card": {
        "type": "AdaptiveCard",
        "body": [
          {
            "type": "Input.Text",
            "id": "comentario_ajuste",
            "label": "O que precisa mudar?",
            "isMultiline": true,
            "isRequired": true,
            "errorMessage": "Escreva o que precisa mudar"
          }
        ],
        "actions": [
          {
            "type": "Action.Submit",
            "title": "Enviar pedido de ajuste",
            "data": {
              "resposta": "ajustar"
            }
          }
        ]
      }
    }
  ]
}
```

## O que o fluxo confere e grava

- `resposta` igual a `aprovar` **e** as 6 confirmações iguais a `true`: aceite registrado. Se faltar alguma, o cartão é enviado de novo.
- `resposta` igual a `ajustar`: o comentário vai para quem conduz.
- Na lista, em **Confirmações do aceite**, grave os 6 itens confirmados, com o nome e a data da resposta.
