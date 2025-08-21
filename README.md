# Implementação da Jornada de Onboarding via WebView – AppLess

Esta especificação fornece orientações práticas para integrar a jornada de **KYC** (Know Your Customer) do AppLess via WebView a sistemas e aplicativos de terceiros. O fluxo baseia‑se no processo de criação de propostas e na posterior abertura de contas no BaaS da empresa. Para utilizar os serviços descritos é necessário ter contratado a solução de Onboarding do AppLess juntamente ao BaaS.

## Pré‑requisitos para a integração

- Possuir as credenciais de API do AppLess.  
- Ter familiaridade com chamadas HTTP, autenticação via *OAuth 2.0* e uso de Webhooks.  
- Entender as diferenças entre os fluxos (faseado vs. contínuo) para selecionar o modelo adequado de background check e documentoscopia.  

## Fluxo básico de integração

1. **Criar a proposta** – envie um `POST` para o endpoint `/pay/{{env}}/bank/account` (PF) ou (PJ) com os dados do cliente. A proposta é cadastrada e submetida a uma verificação de **background check**.

2. **Receber webhooks de aprovação** – se a proposta for aprovada no background check, o AppLess enviará um **webhook** adicional contendo o **link do WebView** para a jornada de captura de selfie, FaceMatch e envio de documentos. Essa URL deve ser aberta pelo cliente final no seu app ou site.

3. **Integrar o WebView no seu aplicativo** – utilize o link recebido para iniciar a jornada. Ajuste o WebView conforme a plataforma:

   | Plataforma | Ajuste do WebView | Trecho de referência |
   |-----------|------------------|----------------------|
   | **Android** | Habilite o armazenamento local definindo `setDomStorageEnabled(true)`. | `myWebView.getSettings().setDomStorageEnabled(true);` |
   | **iOS** | Configure um `WKWebView` permitindo reprodução de mídia inline e sem solicitação de ação do usuário. | Ajuste `configuration.mediaTypesRequiringUserActionForPlayback` para `[]` e `allowsInlineMediaPlayback` para `true`. |
   | **Outras plataformas (React Native/Flutter)** | Procure as configurações do WebView equivalentes para permitir reprodução de mídia inline sem exigir gestos do usuário. | – |

4. **Regras e considerações adicionais**

   - **Bloqueios de WebView** – evite emuladores, VPNs ou IPs de países diferentes da localização do usuário; esses cenários podem bloquear o acesso ao WebView.  
   - **Limite de criação de propostas** – apenas uma proposta por documento é permitida a cada 24 horas. Propostas em aberto por mais de 30 dias sem envio de documentação são automaticamente reprovadas.  
   - **Prazos de análise** – em produção, o resultado das análises (PF ou PJ) pode levar até 48h úteis.  
   - **Estados das propostas** – durante o processo, a proposta passa por estados como `PENDING`, `APPROVED` ou `REPROVED`.
