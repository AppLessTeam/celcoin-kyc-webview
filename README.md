# Implementação da Jornada de Onboarding via WebView – AppLess

Esta especificação fornece orientações práticas para integrar a jornada de **KYC** (Know Your Customer) do AppLess via WebView a sistemas e aplicativos de terceiros.  
O fluxo pode ser implementado em duas modalidades: **Faseado** ou **Contínuo**.

---

## Diferença entre os Fluxos

- **Fluxo Faseado (Flow 1)**  
  O **background check** é realizado primeiro. Apenas se o cliente for aprovado nesta etapa o link do **WebView** é disponibilizado para captura de selfie e documentos.  
  - ✅ Vantagem: evita custos de análise de documentos para clientes que seriam reprovados já no background.  
  - ⚠️ Desvantagem: experiência menos fluida, pois o usuário precisa aguardar liberação antes de continuar.

- **Fluxo Contínuo (Flow 2)**  
  O link do **WebView** é disponibilizado imediatamente após a criação da proposta. O cliente realiza selfie e envio de documentos em paralelo ao **background check**.  
  - ✅ Vantagem: jornada contínua e mais fluida para o cliente.  
  - ⚠️ Desvantagem: pode gerar custos desnecessários em análises de documentos de clientes que seriam reprovados no background.

---

## 🔹 Especificação – Fluxo Faseado (Flow 1)

1. **Criar proposta**  
   - Enviar `POST /pay/{{env}}/bank/account` (PF ou PJ) com os dados cadastrais.  
   - AppLess dispara o **background check** imediatamente.

2. **Aguardar resultado do background check**  
   - Se **REPROVED**: webhook com status da proposta: `REPROVED`.  
   - Se **APPROVED**: webhook com status da proposta: `PENDING` + link do WebView.

3. **Exibir WebView**  
   - Usuário acessa o link para capturar Selfie, FaceMatch e documentos.  
   - Ajustes por plataforma:  
     - **Android**: `myWebView.getSettings().setDomStorageEnabled(true);`  
     - **iOS**: `configuration.allowsInlineMediaPlayback = true` e `configuration.mediaTypesRequiringUserActionForPlayback = []`  
     - **React Native/Flutter**: habilitar reprodução de mídia inline.

4. **Resultado final da proposta**  
   - Webhook com status `APPROVED` ou `REPROVED` após análise de documentos.  
   - Conta criada se `APPROVED`.

---

## 🔹 Especificação – Fluxo Contínuo (Flow 2)

1. **Criar proposta**  
   - Enviar `POST /pay/{{env}}/bank/account` (PF ou PJ) com os dados cadastrais.  
   - AppLess retorna um webhook inicial contendo o link do WebView.

2. **Exibir WebView imediatamente**  
   - Usuário acessa o link para capturar Selfie, FaceMatch e Documentos **sem aguardar background check**.  
   - Ajustes por plataforma iguais ao fluxo faseado.

3. **Processos em paralelo**  
   - Enquanto o usuário está na jornada de documentos, o **background check** é executado.  
   - A decisão final depende da aprovação em **ambas** as etapas.

4. **Resultado final**  
   - Webhook com status `APPROVED` (conta criada) ou `REPROVED` (com motivo detalhado).

---

## 🔹 Eventos de Webhook (Faseado/Contínuo)

Durante o processo de Onboarding (KYC), a AppLess dispara webhooks em diferentes etapas.  
Cada evento representa um marco específico no fluxo de validação e criação da conta.

---

## 📌 Lista de eventos

### 1. `onboarding-backgroundcheck`
- **Significado**: Indica o resultado do **background check** do cliente.  
- **Detalhes**: Essa checagem é feita com base nos dados cadastrais informados na proposta.  
- **Resultados possíveis**: `PENDING`, `APPROVED` ou `REPROVED`.  
- **Importância**: Caso reprovado, o processo é encerrado nesta fase.

---

### 2. `onboarding-documentscopy`
- **Significado**: Notifica o status da **documentoscopia**, isto é, a análise dos documentos enviados pelo cliente.  
- **Detalhes**: Inclui selfie, FaceMatch e upload dos documentos.  
- **Resultados possíveis**: `PROCESSING`, `APPROVED` ou `REPROVED`.  
- **Importância**: Etapa crítica de validação de identidade.

---

### 3. `onboarding-proposal`
- **Significado**: Retorna o **resultado final da proposta** de onboarding.  
- **Resultados possíveis**: `PROCESSING_DOCUMENTSCOPY`, `APPROVED` ou `REPROVED`.   
- **Importância**: Define o destino final do processo.

---

### 4. `onboarding-create`
- **Significado**: Indica que a **conta foi criada com sucesso** após aprovação completa.
- **Resultados possíveis**: `CONFIRMED` ou `ERROR`.   
- **Importância**: Marca a conclusão do fluxo de onboarding e a disponibilização da conta no BaaS.

---

## Considerações Comuns

- **Bloqueios de WebView**: evitar emuladores, VPNs ou IPs inconsistentes.  
- **Limite de propostas**: apenas 1 proposta por documento a cada 24h.  
- **Expiração**: propostas abertas por mais de 30 dias sem documentação são reprovadas automaticamente.  
- **Prazos de análise**: até 48h úteis (em produção).  
- **Estados possíveis de uma proposta**: `PENDING`, `APPROVED`, `REPROVED`.

---
