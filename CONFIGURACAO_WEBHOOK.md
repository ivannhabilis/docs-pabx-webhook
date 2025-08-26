# Configurando Webhooks para Eventos de Chamada no Asterisk com FreePBX/IncrediblePBX

Este guia detalha um método robusto e testado para configurar webhooks em um PABX baseado em Asterisk (com GUI FreePBX/IncrediblePBX). O objetivo é notificar um serviço externo sobre três eventos principais:

1.  **Chamada Entrando**: Um webhook é disparado no momento em que a chamada é recebida (tocando).
2.  **Chamada de Entrada Finalizada**: Um webhook é disparado quando uma chamada de entrada é encerrada, contendo os dados finais (duração, status, etc.).
3.  **Chamada de Saída Finalizada**: Um webhook é disparado quando uma chamada de saída é encerrada, também com os dados finais.

## Estratégia Utilizada

A abordagem consiste em "marcar" as chamadas usando o **CDR (Call Detail Record)**. Variáveis de canal convencionais podem perder seu escopo e valor ao final da chamada, enquanto os dados gravados no CDR persistem de forma confiável.

O fluxo de trabalho é o seguinte:
1.  **Marcação (Tagging)**: Usamos hooks de discagem para adicionar uma "flag" (`INBOUND` ou `OUTBOUND`) no campo `userfield` do CDR de cada chamada.
2.  **Captura Final**: Sobrescrevemos a macro de desligamento padrão (`macro-hangupcall`) para que, ao final de *qualquer* chamada, ela leia essa flag do CDR e dispare o webhook correspondente com os dados finais.

**Arquivos que serão modificados:**
- `/etc/asterisk/extensions_custom.conf`: Para adicionar nossa lógica customizada de forma segura.
- `/etc/asterisk/extensions_override_freepbx.conf`: Para sobrescrever o comportamento padrão de finalização de chamada.

## Pré-requisitos
- Acesso SSH ao servidor PABX com permissões de root/sudo.
- Um editor de texto de linha de comando (ex: `nano`).
- A URL do seu endpoint de webhook. Neste guia, usamos `https://webhook.site/...` como exemplo.
- Caso não tenha acesso SSH, para editar/criar os arquivos `.conf` vá em `Admin` -> `Config Edit` -> `+ Add New File`

---

## Passo 1: O Macro Principal do Webhook

Este macro centraliza a lógica de envio dos dados. Ele será chamado por outros contextos.

1.  Abra o arquivo de configurações customizadas:
    ```bash
    nano /etc/asterisk/extensions_custom.conf
    ```
2.  Adicione o seguinte código:

    ```ini
    [macro-webhook]
    exten => s,1,NoOp(Iniciando Webhook para o evento: ${ARG1})
    exten => s,n,Set(WEBHOOK_URL=[https://webhook.site/26de11b3-de97-4084-8a1e-c4e2078a59bc](https://webhook.site/26de11b3-de97-4084-8a1e-c4e2078a59bc)) ; !!! SUBSTITUA PELA SUA URL !!!
    exten => s,n,Set(JSON_PAYLOAD={"evento":"${ARG1}","direcao":"${ARG2}","status_final":"${DIALSTATUS}","origem":"${CDR(src)}","destino_final":"${IF($["${CDR(dst)}"="s"]?${CDR(dnid)}:${CDR(dst)})}","uniqueid":"${UNIQUEID}","disposicao_final":"${CDR(disposition)}", "TIMESTAMP":"${STRFTIME(${EPOCH},,%Y-%m-%d %H:%M:%S)}", "duracao_total":"${CDR(duration)}","duracao_faturavel":"${CDR(billsec)}"})
    exten => s,n,Set(CURLOPT(header)=Content-Type: application/json)
    exten => s,n,Set(CURL_RESULT=${CURL(${WEBHOOK_URL},${JSON_PAYLOAD})})
    exten => s,n,NoOp(Resultado do Webhook: ${CURL_RESULT})
    exten => s,n,MacroExit()
    ```

## Passo 2: Configurando Chamadas de Entrada (Notificação e Marcação)

Esta etapa tem duas funções: disparar o webhook de "tocando" e marcar a chamada como `INBOUND`.

1.  No mesmo arquivo (`/etc/asterisk/extensions_custom.conf`), adicione o contexto abaixo:

    ```ini
    [custom-inbound-webhook]
    exten => s,1,NoOp(Chamada de entrada recebida, acionando webhook e marcando CDR.)
    exten => s,n,Set(CDR(userfield)=INBOUND)
    exten => s,n,Macro(webhook,ENTRADA)
    ;exten => s,n,Goto(from-internal,${EXTEN},1) ; Altere "from-internal" e "${EXTEN}" para o destino real da sua rota (ex: um ramal, URA, etc.)
    exten => s,n,Goto(ivr-2,s,1) ; !!! SUBSTITUA PELO SEU DESTINO REAL (URA, Ramal, Fila, etc.) !!!
    ```

2.  **Configure a Rota de Entrada na Interface Gráfica:**
    - Vá em **Admin -> Custom Destinations**.
    - Crie um novo destino:
        - **Target:** `custom-inbound-webhook,s,1`
        - **Description:** `Webhook de Entrada`
    - Salve e aplique as configurações.
    - Vá em **Connectivity -> Inbound Routes** e edite sua rota de entrada.
    - Em **Set Destination**, escolha `Custom Destinations` e selecione `Webhook de Entrada`.
    - Salve e aplique as configurações.

## Passo 3: Marcando Chamadas de Saída

Agora, vamos criar o hook que marca as chamadas de saída como `OUTBOUND`.

1.  No arquivo `/etc/asterisk/extensions_custom.conf`, adicione também este contexto:

    ```ini
    [macro-dialout-trunk-predial-hook]
    exten => s,1,NoOp(Marcando chamada de saida no CDR userfield.)
    exten => s,n,Set(CDR(userfield)=OUTBOUND)
    exten => s,n,MacroExit()
    ```

## Passo 4: Capturando e Processando Todas as Chamadas Finalizadas

Esta é a parte central, que lê a "bandeira" do CDR no final de cada chamada.

1.  Abra o arquivo de sobrescrita (ele será criado se não existir):
    ```bash
    nano /etc/asterisk/extensions_override_freepbx.conf
    ```
2.  Adicione o seguinte código. Ele irá substituir a macro de desligamento padrão.

    ```ini
    [macro-hangupcall]
    exten => s,1,NoOp(SOBRESCRITO: Lendo bandeira CDR para webhook.)
    exten => s,n,NoOp(Valor do CDR Userfield e: ${CDR(userfield)})
    exten => s,n,ExecIf($["${CDR(userfield)}" = "INBOUND"]?Macro(webhook,FINALIZADA,ENTRADA))
    exten => s,n,ExecIf($["${CDR(userfield)}" = "OUTBOUND"]?Macro(webhook,FINALIZADA,SAIDA))
    exten => s,n,Hangup()
    ```

## Passo 5: Aplicar as Configurações

Após salvar todas as alterações nos arquivos, aplique-as no Asterisk com um reload completo.

```bash
asterisk -rx "core reload"
