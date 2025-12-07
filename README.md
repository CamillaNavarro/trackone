# TrackOne

**Slogan:** *TrackOne – Sua gestão financeira informal, agora profissional.*

## 📌 Descrição

O **TrackOne** é um aplicativo Flutter desenvolvido para ajudar pessoas a organizarem **empréstimos informais** feitos para amigos, familiares e conhecidos. Ele registra valores, datas, juros opcionais, status de pagamento, lembretes e permite enviar cobranças via WhatsApp.

A proposta é trazer **profissionalismo**, **organização** e **praticidade** para situações cotidianas onde o controle costuma ser feito no papel ou na memória.

O aplicativo utiliza:

* **Firebase** (Firestore, Auth, Messaging, Storage)
* **Notificações locais** (flutter_local_notifications)
* **Integração com WhatsApp** (url_launcher)
* **PDF** (geração de contratos)
* **AdMob** (anúncios)
* **Provider** (state management)

---

## 📁 Estrutura do Repositório

```
/trackone
  /lib
    /models
    /services
    /providers
    /screens
    /widgets
    /utils
  /assets
    /images
  /functions  (opcional: cloud functions para automações)
```

---

## 🛠️ Tecnologias Utilizadas

* Flutter (Android-first)
* Firebase Core
* Firestore
* Firebase Authentication (opcional)
* Firebase Messaging (push)
* Firebase Storage
* flutter_local_notifications
* google_mobile_ads (AdMob)
* url_launcher (WhatsApp)
* pdf / printing (geração de documentos)
* provider (gerenciamento de estado)
* shared_preferences

---

## ▶️ Como Rodar o Projeto Localmente

### **1. Clonar o repositório:**

```bash
git clone https://github.com/SEU-USUARIO/trackone.git
cd trackone
```

### **2. Instalar dependências:**

```bash
flutter pub get
```

### **3. Configurar o Firebase:**

* Instalar **FlutterFire CLI**
* Executar:

```bash
flutterfire configure
```

* Selecionar o projeto Firebase
* O comando criará arquivos de configuração automaticamente
* Adicionar o arquivo `google-services.json` em:

```
/android/app/
```

* Caso necessário, adicionar SHA-1 nas configurações do Firebase (para recursos como Auth)

### **4. Rodar o app:**

```bash
flutter run
```

---

## 📌 Funcionalidades Principais (MVP)

* Cadastro de empréstimos
* Cadastro de devedores
* Notificações locais pré-vencimento
* Envio de cobrança via WhatsApp (abrindo conversa com mensagem pronta)
* Resumo financeiro
* Exportação simples JSON
* Anúncios via AdMob (banners)

---

## 🌱 Próximos Passos (Roadmap)

* Geração de contrato PDF
* Relatórios completos e exportação CSV/PDF
* Backup na nuvem
* Modo Premium sem anúncios
* Integração avançada com WhatsApp via **Twilio** (Cloud Functions)
* Dashboard estatístico

---

## ⚠️ Notas Importantes

* Não utilizar o nome "Utilix" no projeto — apenas **TrackOne**.
* Envio automático de mensagens pelo WhatsApp **não é permitido diretamente pelo app**, apenas via API oficial (Twilio) e Cloud Functions.
* Para publicação no Google Play, será necessária política de privacidade.

---

## 📄 Licença

MIT License
